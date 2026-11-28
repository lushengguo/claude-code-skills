# Rust 特有深坑

这四类问题是通用 review 最容易漏掉的, 也是 Rust 审查区别于其他语言的地方.

## 1. Unsafe 代码审查

### 核心原则

`unsafe` 块是向编译器许下的承诺, 不是"这段代码很厉害"的标记. 审查者要验证承诺是否成立:

- 这个块依赖哪些前置条件?
- 前置条件由谁保证: 本函数自己, 还是调用方?
- 如果这是 `pub` 的 safe API, 调用方没有任何义务, 前置条件必须由本函数自己守住.

### 常见失控模式

| 模式 | 风险 | 审查要点 |
|---|---|---|
| `transmute` | 布局, 大小, 对齐, 有效值不匹配 | 优先 `as` / `From` / `TryFrom`; 必须用时断言 `size_of` / `align_of`, 并论证有效值 |
| `from_raw_parts` | 长度, 对齐, 生命周期错误 | 指针来自同一合法分配; `len <= capacity`; 元素已初始化; 生命周期不超出分配 |
| `unsafe impl Send/Sync` | 数据竞争 | 每个字段都满足; 特别注意裸指针, `Cell`, 非线程安全的 C 库 |
| `get_unchecked` | 越界 UB | 前置下标检查确实存在, 且检查与使用之间无 TOCTOU |
| `MaybeUninit::assume_init` | 读取未初始化内存 | 所有路径 (包括 panic 路径) 都完成初始化 |
| `Pin::new_unchecked` | 数据被移动后 UB | 类型确实 `!Unpin`, 且不存在移动路径 |
| `ptr::read` 后原值又 drop | double free | 配合 `ManuallyDrop` 或 `mem::take` |
| FFI 回调里 panic | 跨语言 UB | 用 `catch_unwind` 包住, 不跨越边界 |
| `mem::zeroed` 用于 enum/reference | 无效值 UB | 只用于所有位模式都合法的 POD |
| 用 unsafe 绕过借用检查 | 别名规则 UB | 重新设计, 而不是压住编译器 |

### 例子: safe API 导致 UB (最严重)

```rust
// BAD: pub safe function, caller has no obligation to pass a non-empty slice
pub fn first(v: &[u8]) -> &u8 {
    unsafe { v.get_unchecked(0) }
}

// GOOD: safe API must be sound for all inputs
pub fn first(v: &[u8]) -> Option<&u8> {
    v.first()
}
```

### 例子: 全局状态与 Send

```rust
// BAD: raw pointer shared across threads without synchronization
struct Shared {
    ptr: *mut Data,
}
unsafe impl Send for Shared {} // UB: no synchronization

// GOOD: either make the interior thread-safe and document why,
// or remove the unsafe impl and use a proper synchronization primitive
struct Shared {
    inner: std::sync::Mutex<*mut Data>,
}
// Still needs a SAFETY argument for raw pointer lifetime and aliasing.
```

### Unsafe 审查问题清单

- 这个块的最小前置条件是什么? 谁保证?
- 调用方传空 slice, 长度 0, 重叠指针, 错误生命周期时会发生什么?
- 块内 panic 时, 已经部分修改的状态是否仍然合法?
- 多线程下别名规则还成立吗?
- crate 内其他 safe API 能否构造出违反前置条件的状态?
- 测试是否覆盖了 unsafe 分支? 是否跑过 `miri`?
- `// SAFETY:` 注释是在解释"为什么安全", 还是在复述"这里用了 unsafe"?

## 2. 取消安全 (Cancellation Safety)

### 定义

Rust 的 future 可能在任意 `.await` 点被 drop. 如果 drop 之后留下不一致状态 (部分写入, 半提交事务, 锁未释放, 消息丢失), 这个 future 就不是取消安全的.

### 取消发生的场景

- `tokio::select!`: 未胜出的分支被 drop
- `tokio::time::timeout`: 超时后内部 future 被 drop
- `JoinHandle::abort`
- 上层 future 被 drop 时, 所有嵌套 future 一起被 drop

### 常见的取消安全与非取消安全操作

以 Tokio 为例. 下面的分类以官方文档为准, 使用前查对应版本的文档; 列表本身不是穷尽的:

| 操作 | 取消安全 | 依据 |
|---|---|---|
| `mpsc::Receiver::recv` | 是 | `select!` 文档明确列出 |
| `AsyncReadExt::read` | 是 | `select!` 文档明确列出 |
| `AsyncWriteExt::write` | 是 | `select!` 文档明确列出, 报告已写字节数 |
| `AsyncWriteExt::write_all` | 否 | `select!` 文档明确列为可能丢数据 |
| `AsyncReadExt::read_exact` | 否 | `select!` 文档明确列为可能丢数据 |
| `AsyncBufReadExt::read_until` / `read_line` | 否 | 方法文档说明: 在 `select!` 中被取消时可能已经部分读取 |
| `tokio::time::sleep` | 是 | 取消就是 drop, 文档说明不需要额外清理 |

### 例子: 半帧写入

```rust
// BAD: if cancelled between the two writes, peer sees a partial frame
async fn send_frame(conn: &mut TcpStream, payload: &[u8]) -> io::Result<()> {
    conn.write_all(&(payload.len() as u32).to_be_bytes()).await?;
    conn.write_all(payload).await?; // cancellation here corrupts the stream
    Ok(())
}

// GOOD option 1: pin the future and keep it across select branches
let mut send = Box::pin(send_frame(&mut conn, payload));
tokio::select! {
    result = &mut send => result?,
    _ = shutdown => {
        // the future is still alive here; finish it or abort the connection explicitly
        send.await?;
    }
}
```

```rust
// GOOD option 2: move the whole operation into a task, do not cancel it halfway
let handle = tokio::spawn(async move { send_frame_owned(conn, payload).await });
tokio::select! {
    result = handle => result??,
    _ = shutdown => { /* let the task finish or close the connection */ }
}
```

### 审查问题

- 如果这个 `.await` 永远不返回, 被 drop 时会发生什么?
- `.await` 之后的副作用能重放吗? 重试幂等吗?
- 超时取消后, 连接, 事务, 锁, 临时文件处于什么状态?
- 公开的异步 API 是否文档说明了取消行为?

## 3. 锁, await, spawn

### 3.1 锁 guard 跨 await

```rust
// BAD: guard lives across .await; future is not Send and the lock is held during I/O
let mut guard = state.lock().unwrap();
guard.count += 1;
do_io().await;

// GOOD: shrink the critical section
{
    let mut guard = state.lock().unwrap();
    guard.count += 1;
}
do_io().await;

// ONLY IF TRULY NEEDED: tokio::sync::Mutex, with a comment explaining why
let mut guard = async_state.lock().await;
// ... await while holding the async lock ...
```

`clippy::await_holding_lock` 能抓一部分, 抓不到的 (比如 guard 通过函数返回值逃逸) 要人工看.

### 3.2 持锁调用回调

```rust
// BAD: user callback runs under the lock; it may try to take the same lock
fn notify(&self) {
    let guard = self.subscribers.lock().unwrap();
    for cb in guard.iter() {
        cb(); // deadlock or reentrancy
    }
}

// GOOD: copy what you need, drop the guard, then call
fn notify(&self) {
    let callbacks: Vec<_> = {
        let guard = self.subscribers.lock().unwrap();
        guard.clone()
    };
    for cb in callbacks {
        cb();
    }
}
```

### 3.3 spawn 的任务必须有人负责

```rust
// BAD: errors and panics are silently lost; task may outlive its owner
tokio::spawn(async move { process(job).await; });

// GOOD: collect the result
let handle = tokio::spawn(async move { process(job).await });
match handle.await {
    Ok(Ok(())) => {}
    Ok(Err(e)) => tracing::error!(error = %e, "job failed"),
    Err(e) => tracing::error!(error = %e, "job panicked"),
}

// GOOD for many tasks: JoinSet or TaskTracker keeps lifecycle visible
let mut set = tokio::task::JoinSet::new();
set.spawn(async move { process(job).await });
while let Some(result) = set.join_next().await {
    // handle result
}
```

### 3.4 spawn 还是 await

- `await`: 结构化并发, 调用方取消会向下传播, 生命周期清楚. 默认选这个.
- `spawn`: 需要独立生命周期或真正并行. 要求 `'static + Send`, 错误必须显式收集, 取消不会发生.
- 不要为了"看起来异步"而 spawn; 没有并行收益就是增加复杂度.

### 3.5 阻塞调用

```rust
// BAD in async context: blocks the executor thread
std::thread::sleep(Duration::from_secs(1));
std::fs::read_to_string(path)?;
expensive_cpu_work();

// GOOD
tokio::time::sleep(Duration::from_secs(1)).await;
tokio::task::spawn_blocking(move || std::fs::read_to_string(path)).await??;
tokio::task::yield_now().await; // or chunk the CPU work and yield periodically
```

## 4. Clone 决策树

```
需要独立所有权吗?
├─ 否 -> 借用 &T / &mut T
└─ 是
   ├─ 只在当前线程, 生命周期可控 -> 移动 / mem::take / mem::replace
   ├─ 通常借用, 偶尔拥有 -> Cow<'_, T>
   ├─ 多所有者, 不可变共享 -> Arc<T> (单线程用 Rc<T>)
   ├─ 多所有者, 可变共享 -> 先重新设计; 必须时 Arc<Mutex<T>> 或分片
   └─ 确实需要复制数据 -> clone(), 注释说明原因
```

审查时对每个 `clone()` 问三个问题:

1. 这个 clone 是为了解决借用检查器错误, 还是业务确实需要独立副本?
2. 被 clone 的类型有多大? 在热路径上吗?
3. 能否用 `&T`, `Cow`, `Arc`, `mem::take` 替代?

不要走到另一个极端: 为了消除 clone 写出难以理解的生命周期体操, 也是问题.

## 5. 可触达 panic 清单

对每个 panic 点问: 触发它的输入能否来自用户, 网络, 配置或外部服务?

- `unwrap()` / `expect()`
- 索引 `v[i]`, 切片 `&v[a..b]`
- 整数溢出 (debug), 除法或取模为 0
- `unreachable!`, `todo!`, `unimplemented!`
- `assert!` / `debug_assert!` 用于外部输入
- `RefCell` 重复借用
- 锁中毒后的 `unwrap`
- 状态机错误路径上的 `Option::unwrap`

判定标准:

- library: 外部输入能触发的 panic 一律 must fix. 内部 bug 触发的 panic 可以接受, 但要在文档写 `# Panics`.
- application: 启动阶段的配置错误可以 panic (fail fast); 请求处理路径不行.
