---
name: rust-code-review
description: Rust 代码审查规范与可执行流程. Use when reviewing Rust code, a Cargo crate, a .rs diff, or a Rust pull request; when asked to audit, critique, or gate Rust changes; or when establishing a Rust review standard. 先跑 fmt/clippy/test/miri, 再按 正确性与健全性 > panic 与错误处理 > API 设计 > 异步并发与取消安全 > 所有权 > 性能 > 惯用法 > 测试文档 的顺序人工审查, 输出 must fix / should fix / consider 三级报告, 每条带 file:line, 官方规则编号和最小修复.
---

# Rust Code Review

## 目标

Rust 编译器已经挡住了内存安全和大部分类型错误. 人工审查的时间应该花在编译器查不出的地方:

- 健全性: 一段 `safe` API 是否可能让调用方触发 UB
- 业务正确性: 逻辑, 边界, 状态机, 错误路径
- 可运维性: 取消安全, panic, 资源泄漏, 阻塞, 背压
- API 契约: 语义是否清晰, 未来改动是否破坏兼容
- 性能: 热路径上的额外分配, 克隆, 锁竞争

不要把审查时间花在 `fmt` 和 `clippy` 能报的问题上.

## 审查流程

### Step 0: 确定范围和类型

1. 明确审查对象: 单个文件 / crate / diff / PR. 只审被点名的范围; 对 diff 还要看它破坏的调用方.
2. 判断 crate 类型:
   - library: API 设计从严, 错误类型要规范, 预期内的失败不许 panic, 公共 API 变更要过 semver.
   - application: 允许 anyhow 风格, 优先简单具体, 不写"以后可能复用"的空抽象.
3. 读 `Cargo.toml`: edition, MSRV, features, 依赖. feature 必须可叠加 (M-FEATURES-ADDITIVE).
4. 项目已有 `[lints]`, `clippy.toml`, CI 配置时以项目配置为准; 没有才用本 skill 的默认值.

### Step 1: 机械检查

能跑工具就先跑, 不要人肉代替:

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-features
```

按需追加, 详见 `references/tooling.md`:

- 有 `unsafe`: `cargo +nightly miri test`
- 改公共 API: `cargo semver-checks`
- 依赖变更: `cargo deny check` 或 `cargo audit`
- feature 矩阵: `cargo hack --feature-powerset test`

工具跑不了就明说, 不要假装跑过.

### Step 2: 人工审查

严格按优先级, 前面的问题没解决之前不要纠结后面的:

1. 正确性与健全性 -> `references/checklist.md` A 节, `references/rust-specifics.md` 第 1 节
2. panic 与错误处理 -> checklist B 节
3. API 设计 -> checklist C 节
4. 异步, 并发, 取消安全 -> checklist D 节, rust-specifics 第 2-4 节
5. 所有权, 借用, 克隆 -> checklist E 节, rust-specifics 第 5 节
6. 性能 -> checklist F 节 (只有能指出具体代价时才报)
7. 惯用法与可读性 -> checklist G 节
8. 测试与文档 -> checklist H 节
9. 依赖与发布 -> checklist I 节

### Step 3: 输出报告

每条 finding 必须包含:

- 位置: `file:line` 或整个文件
- 规则: 官方编号 (`C-*` / `M-*`) 或本 skill 的条目; 不要凭空发明规则
- 后果: 什么情况下会出问题, 不是"这样不优雅"
- 修复: 最小可行修改, 最好给代码

重复出现的问题合并成一条, 列出所有位置. 同一个 PR 不要逐行刷同一条规则.

### Step 4: 结论

- 有 must fix: "不能合并", 列出阻塞项.
- 只有 should fix: "修改后合并", 写清合并前提.
- 只有 consider: "可以合并", 建议作为后续跟进.

## 严重度

| 级别 | 定义 | 例子 |
|---|---|---|
| must fix | bug, 健全性漏洞, 可触达 panic, 线上事故风险, 已发布 API 的破坏性变更 | safe API 可触发 UB; I/O 路径 `unwrap`; 持锁跨 `.await`; 数据丢失 |
| should fix | 能工作, 但违反规则且有真实代价 | 热路径每次 clone; 错误上下文丢失; 公开字段缺 `#[non_exhaustive]` |
| consider | 风格, 命名, 打磨 | 命名不符合 `as_`/`to_`/`into_`; 注释重复代码 |
| suggestion | 可选改进, 不构成问题 | 可以用 `let else` 简化 |

## 报告模板

```markdown
## Rust Review: <scope>

**结论**: 不能合并 / 修改后合并 / 可以合并
**类型**: library / application
**工具**: fmt ✅ clippy ✅ test ✅ miri ⏭️ (未运行原因)

### must fix
1. `src/foo.rs:42` - [M-UNSAFE] `unsafe impl Send for Foo` 没有论证内部 `*mut T` 的独占性, 多线程下可触发数据竞争. 修复: 给 Foo 加锁或删除该 impl; 若确实安全, 补 `// SAFETY:` 说明和并发测试.

### should fix
1. `src/bar.rs:88` - [M-INITIAL-CAPACITY] 循环内反复 push 导致多次扩容. 修复: `Vec::with_capacity(items.len())`.

### consider
1. `src/baz.rs:12` - [C-GETTER] `get_value` 建议改为 `value`.

### 已有优点
- 错误类型实现完整, 错误路径有测试.
- 热路径没有额外分配.
```

## 审查红线

- 不报 `fmt`/`clippy` 已覆盖的问题, 除非工具没跑.
- 不用"更惯用"当理由; 说清楚代价.
- 不要求作者重构与本次改动无关的代码; 历史问题只记录, 不阻塞.
- 看不懂的 `unsafe` 一律 must fix, 要求作者解释. 看不懂不等于没问题.
- 性能问题要么给数据, 要么标 consider.
- 不接受"编译器能过所以没问题"; safe Rust 也会死锁, 泄漏, 逻辑错误.
- 审 diff 时看它破坏的调用方和测试, 不只盯改动行.

## 规则来源

- Rust API Guidelines: https://rust-lang.github.io/api-guidelines/ (`C-*` 编号)
- Microsoft Pragmatic Rust Guidelines: https://microsoft.github.io/rust-guidelines/ (`M-*` 编号)
- Clippy lint 列表: https://rust-lang.github.io/rust-clippy/master/
- Rust Style Guide: https://doc.rust-lang.org/style-guide/
- Effective Rust: https://www.lurklurk.org/effective-rust/
- The Rustonomicon: https://doc.rust-lang.org/nomicon/

## 参考文件

- `references/checklist.md` - 按优先级排列的完整检查清单, 每条带规则编号
- `references/rust-specifics.md` - Rust 特有的四类深坑: unsafe, 取消安全, 锁与 spawn, 克隆
- `references/tooling.md` - 工具链命令, 推荐 lint 配置, CI 模板
