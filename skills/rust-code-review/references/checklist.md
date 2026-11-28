# Rust Review Checklist

按优先级从高到低排列. 每条都是可执行的检查问题, 不是口号. 规则编号来自:

- `C-*`: Rust API Guidelines, https://rust-lang.github.io/api-guidelines/
- `M-*`: Microsoft Pragmatic Rust Guidelines, https://microsoft.github.io/rust-guidelines/
- `clippy::*`: Clippy lint 名, 可在 https://rust-lang.github.io/rust-clippy/master/ 查询

## A. 正确性与健全性 (最高优先级)

- [ ] 每个 `unsafe` 块都有 `// SAFETY:` 注释, 说明满足了哪些前置条件 (M-UNSAFE)
- [ ] `unsafe` 块尽可能小; 没有用 unsafe 绕过借用检查器
- [ ] `transmute` 是否真的必要? 优先 `as` / `From` / `try_into`; 必须用时核对大小, 对齐, 布局 (M-UNSAFE-IMPLIES-UB)
- [ ] `unsafe impl Send` / `unsafe impl Sync` 有完整论证, 检查了内部裸指针和内部可变性
- [ ] `from_raw_parts` / `from_raw_parts_mut`: 指针来自合法分配, 长度不超过容量, 对齐正确, 已初始化, 生命周期不超出
- [ ] `ptr::read` / `ptr::write` 不会造成 double-drop 或 use-after-free
- [ ] `MaybeUninit` 在 `assume_init` 前确实完成初始化; `mem::zeroed` / `mem::uninitialized` 没有用于非 POD 类型
- [ ] `Pin` 的使用满足 pin 契约, 没有把 `!Unpin` 数据移出
- [ ] FFI 边界: `#[repr(C)]`, 空指针检查, 所有权转移清楚, panic 不跨 FFI 边界
- [ ] `Drop` 不 panic (C-DTOR-FAIL), 不在 `Drop` 里阻塞 (C-DTOR-BLOCK)
- [ ] 公共 `safe` API 不会导致 UB. 这是最严重的一类: safe 函数内部的 unsafe 没守住不变量, 调用方却毫不知情 (M-UNSOUND)
- [ ] 整数运算: 溢出行为 (debug panic, release wrap), `as` 截断, 下标越界
- [ ] `Ord` / `Eq` / `Hash` 契约一致; 手写实现没有违反传递性, 反对称性
- [ ] 有 unsafe 的 crate 至少在相关模块跑过 `miri`
- [ ] 不需要 unsafe 的 crate 考虑 `#![forbid(unsafe_code)]`

## B. Panic 与错误处理

- [ ] I/O, 网络, 解析, 反序列化路径上没有 `unwrap()` / `expect()` (`clippy::unwrap_used`, `clippy::expect_used`)
- [ ] library 不把预期内的失败变成 panic; application 只在检测到 bug 时 panic (M-PANIC-ON-BUG, M-PANIC-IS-STOP)
- [ ] 错误没有被 `if let Ok(v) = ...` 静默吞掉; 要么 `?`, 要么记录日志
- [ ] 错误上下文保留: `anyhow::Context`, `map_err`, 错误链 `source()`
- [ ] library 错误类型: 实现 `Display + Debug + std::error::Error + Send + Sync + 'static`, 有 `source()` (C-GOOD-ERR, M-ERRORS-CANONICAL-STRUCTS)
- [ ] library 内部错误转换用 `From`, 不重复 `map_err` (M-FROM-ERROR)
- [ ] `anyhow` 只用于 application, 不用于 library 的公共 API (M-APP-ERROR)
- [ ] 不用 `catch_unwind` 做正常控制流 (M-PANIC-CONTINUATION)
- [ ] 自定义 panic 消息包含上下文 (M-PANIC-MESSAGE)
- [ ] 构造函数和公共入口校验输入 (C-VALIDATE)
- [ ] `Drop` 里不返回错误, 失败只记录

## C. API 设计

- [ ] 参数用 `&str` / `&[T]` / `&Path`, 不是 `&String` / `&Vec<T>` / `&PathBuf` (C-CALLER-CONTROL)
- [ ] 能借就不拿所有权; 确实需要 owned 时在文档说明
- [ ] 能接受 `impl AsRef<Path>` / `impl AsRef<str>` 的地方不写死具体类型 (M-IMPL-ASREF)
- [ ] 范围参数用 `impl RangeBounds<T>` (M-IMPL-RANGEBOUNDS)
- [ ] 用类型表达语义: newtype, enum; 不用 `bool` 或 `Option` 当参数开关 (C-NEWTYPE, C-CUSTOM-TYPE)
- [ ] 公开结构体字段私有; 构造走构造函数或 builder (C-STRUCT-PRIVATE, C-BUILDER, M-INIT-BUILDER)
- [ ] 公开 `enum` / `struct` 考虑 `#[non_exhaustive]`, 除非明确不允许扩展
- [ ] 可扩展但不希望外部实现的 trait 用 sealed pattern (C-SEALED)
- [ ] 公共类型实现 `Debug`; 面向用户的类型实现 `Display` (C-DEBUG, M-PUBLIC-DEBUG, M-PUBLIC-DISPLAY)
- [ ] 常见 trait 按需实现: `Copy`, `Clone`, `Eq`, `PartialEq`, `Ord`, `PartialOrd`, `Hash`, `Default` (C-COMMON-TRAITS)
- [ ] 转换用 `From` / `TryFrom` / `AsRef`; 命名用 `as_` (廉价借用), `to_` (复制或转换), `into_` (消耗) (C-CONV, C-CONV-TRAITS)
- [ ] getter 不带 `get_` 前缀 (C-GETTER)
- [ ] 非 `Result` 但有意义的返回值加 `#[must_use]`
- [ ] 不在公共 API 泄漏第三方 crate 类型 (M-DONT-LEAK-TYPES)
- [ ] 不发布 prelude, 不用 glob re-export (M-NO-PRELUDE, M-NO-GLOB-REEXPORTS)
- [ ] 复杂构造提供 builder, 且 `build()` 校验状态 (M-BUILD-RESULT)
- [ ] 参数顺序一致: context 在前, 主要输入在后 (M-PARAMETER-CONSISTENCY)
- [ ] 名称具体, 避免 `Manager` / `Service` / `Util` / `Data` 这类含糊词 (M-WEASEL-WORDS)
- [ ] 公共 API 变更检查 semver: 加 enum variant, 加 trait 方法, 收紧泛型约束都是破坏性变更
- [ ] 不把 `Rc` / `Arc` / `RefCell` 直接暴露在公共签名里 (M-AVOID-WRAPPERS)
- [ ] 集合类型实现 `FromIterator` / `Extend` (C-COLLECT)
- [ ] 迭代方法命名 `iter` / `iter_mut` / `into_iter` (C-ITER)

## D. 异步, 并发, 取消安全

- [ ] async 里没有阻塞调用: `std::fs`, `std::net`, `thread::sleep`, CPU 密集循环 -> `spawn_blocking` 或主动 yield (M-YIELD-POINTS)
- [ ] `std::sync::MutexGuard` 不跨 `.await`; 必须跨时用 `tokio::sync::Mutex` (`clippy::await_holding_lock`)
- [ ] 锁作用域最小; 不持锁做 I/O 或调用用户回调
- [ ] `tokio::spawn` 的任务满足 `'static + Send`; 捕获的数据确实是 owned
- [ ] `JoinHandle` 的 panic 和错误被处理, 没有静默丢弃
- [ ] `select!` 的每个分支都是取消安全的; 否则用 `&mut future` 或 `spawn`
- [ ] `timeout` 包裹的 future 被取消后不会留下半截状态 (数据库事务, 部分写入)
- [ ] `AsyncWriteExt::write_all` 不是取消安全的; 中断会留下部分写入
- [ ] 长任务有 yield point, 不独占 executor (M-YIELD-POINTS, M-ASYNC-STACK-SIZE)
- [ ] channel 有界, 有背压; `try_send` 的丢弃行为是业务允许的
- [ ] 原子操作的 ordering 有理由: `Relaxed` 不用于同步, `Acquire` / `Release` 成对
- [ ] 锁顺序一致, 不存在 ABBA 死锁; 不把 guard 返回给调用方
- [ ] 跨线程类型满足 `Send + Sync`; 不滥用 `unsafe impl`
- [ ] 公开异步 API 的文档写明取消安全性 (M-ASYNC-FN)
- [ ] 没有无人管理的 detached 任务; 或用 task tracker 管生命周期
- [ ] 并发数据结构 (缓存, 队列) 有上限, 防止 OOM

## E. 所有权, 借用, 克隆

- [ ] `clone()` 是必要的吗? 能否借用, 移动, `mem::take`, `Cow`
- [ ] 热路径和循环里的 clone 有明确理由
- [ ] `Arc<Mutex<T>>` 不是默认选择; 先考虑单一所有权, 消息传递, 分片
- [ ] `Rc<RefCell<T>>` 只在单线程且确需共享可变时使用
- [ ] 生命周期没有过度约束; 能省略就省略, 不强行 `'static`
- [ ] 没有为了通过借用检查而泄漏 (`Box::leak`, `mem::forget`)
- [ ] 返回 `impl Trait` 还是 `dyn Trait` 的选择符合用途; 公共 API 尽量不暴露具体类型
- [ ] `Cow` 用于"通常借用, 偶尔拥有"的场景
- [ ] 自引用结构体用成熟方案 (`pin`, `ouroboros`), 不手写 unsafe

## F. 性能

只有能指出具体代价时才报, 否则标 consider.

- [ ] 不 `collect::<Vec<_>>()` 后立刻再迭代; 单遍或链式
- [ ] 循环内避免 `format!`, `to_string`, 临时 `Vec`, 不必要的 clone
- [ ] 预分配: `Vec::with_capacity`, `String::with_capacity` (M-INITIAL-CAPACITY)
- [ ] 热路径 HashMap 用快速 hasher (`FxHashMap` / `ahash`), 但外部输入要评估 HashDoS (M-FAST-HASHER)
- [ ] 大对象传递用引用或 `Arc`; 不可变 owned 数据用 `Box<[T]>` / `Box<str>` (M-BOX-DST)
- [ ] 热路径避免不必要的 `Box<dyn Trait>` 间接调用 (M-AVOID-INDIRECTION)
- [ ] 不把 async 用在纯 CPU 的微小函数上
- [ ] 锁竞争和通道容量有容量规划
- [ ] 长任务定期 yield (M-YIELD-POINTS)
- [ ] 性能结论有 benchmark 或 profile 支撑

## G. 惯用法与可读性

- [ ] 用 `?` 而不是嵌套 match; 用 `let else` 处理提前返回
- [ ] `if let` 只用于单分支; 多分支用 `match`
- [ ] 不用 `as` 做可能失败的转换; 用 `try_into` (`clippy::cast_possible_truncation`)
- [ ] `#[allow]` 有理由; 新代码优先 `#[expect]` (M-LINT-OVERRIDE-EXPECT)
- [ ] 没有无理由的 `#[deny(warnings)]`, 它会随编译器升级误伤
- [ ] 不 glob import; 框架 prelude 例外, 需注释说明
- [ ] 注释解释"为什么", 不复述"做了什么"
- [ ] unsafe 块尽量小, 块内变量命名清晰
- [ ] 不滥用宏; 能用函数就用函数 (M-MACRO-LAST-RESORT)
- [ ] 魔法常量有解释 (M-DOCUMENTED-MAGIC)
- [ ] 命名只用一个词表达一个概念 (M-WEASEL-WORDS)

## H. 测试与文档

- [ ] 新逻辑有测试; 错误路径, 边界, 并发路径都覆盖
- [ ] 测试不是同义反复: 不拿实现里的常量去断言实现本身 (M-TAUTOLOGICAL-TESTS)
- [ ] 解析器, 序列化, 协议实现有 property test 或 fuzz
- [ ] 并发代码有 loom 或压力测试 (必要时)
- [ ] 公共 API 文档有 `# Errors` / `# Panics` / `# Safety` (C-FAILURE, M-CANONICAL-DOCS)
- [ ] 文档示例能编译, 不用 `unwrap` 演示错误处理 (C-QUESTION-MARK)
- [ ] 文档第一句是一行, 约 15 词, 说清用途 (M-FIRST-DOC-SENTENCE)
- [ ] 不在 library 代码里 `println!`; 用结构化日志 (M-LOG-NOT-PRINT, M-LOG-STRUCTURED)
- [ ] 测试 helper 放在 feature flag 后面 (M-TEST-UTIL); 集成测试在 `tests/`
- [ ] 测试没有依赖执行顺序或共享可变状态
- [ ] 失败的测试能定位到具体行为, 不是只报一个笼统错误

## I. 依赖与发布

- [ ] 新依赖必要吗? 看维护状态, license, MSRV, unsafe 使用
- [ ] feature 可叠加, 任意组合都能编译 (M-FEATURES-ADDITIVE); 评估 `default-features = false`
- [ ] `cargo deny check` 或 `cargo audit` 无高危
- [ ] 公共 API 变更跑过 `cargo semver-checks`
- [ ] MSRV 声明与实际一致 (M-MSRV)
- [ ] 工作区共享配置集中在 workspace `Cargo.toml` (M-CARGO-WORKSPACE)
- [ ] `build.rs` 没有执行不可信输入或联网下载
- [ ] license 与项目要求兼容 (C-PERMISSIVE)

## 快速必查清单 (时间有限时先看这 15 条)

1. 每个 `unsafe` 有 `// SAFETY:` 且论证成立
2. 公共 safe API 不会导致 UB
3. I/O 和解析路径没有 `unwrap` / `expect`
4. library 错误类型完整, 上下文不丢
5. 没有静默吞错误
6. 锁不跨 `.await`, 锁作用域最小
7. `select!` 和 `timeout` 分支取消安全
8. `spawn` 的任务有生命周期管理和错误处理
9. 参数用 `&str` / `&[T]`, 不用 `&String` / `&Vec<T>`
10. 公开类型实现 `Debug`
11. 公开枚举和结构体考虑 `#[non_exhaustive]`
12. 热路径没有不必要的 clone 和分配
13. 错误路径和边界有测试
14. 公共 API 变更过了 semver 检查
15. clippy 和 fmt 干净
