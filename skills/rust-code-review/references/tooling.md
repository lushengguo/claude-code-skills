# Tooling

工具能查的问题不要人肉查. 先跑工具, 再人工审查工具查不到的部分.

## 基线命令 (每次 review 都跑)

```bash
# 格式: CI 里必须是 no-op
cargo fmt --all -- --check

# lint: -D warnings 让 CI 直接失败
cargo clippy --workspace --all-targets --all-features -- -D warnings

# 测试: 全 feature
cargo test --workspace --all-features

# 文档: 文档链接和代码示例也要过
RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps
```

`--all-targets` 很重要, 否则 tests, examples, benches 里的代码不检查.

## 按需追加

| 场景 | 命令 | 说明 |
|---|---|---|
| 有 `unsafe` | `cargo +nightly miri test` | 检测 UB; 需要 nightly 和 `rust-src` 组件; 跑得慢, 至少覆盖 unsafe 模块 |
| 改公共 API | `cargo semver-checks` | 检测破坏性变更; `cargo install cargo-semver-checks` |
| 依赖变更 | `cargo deny check` | 检查 advisory, license, 重复版本; `cargo install cargo-deny` |
| 依赖漏洞 | `cargo audit` | 只看 advisory; `cargo install cargo-audit` |
| feature 矩阵 | `cargo hack --feature-powerset test` | 防止某个 feature 组合编译失败; `cargo install cargo-hack` |
| 覆盖率 | `cargo llvm-cov --workspace` | `cargo install cargo-llvm-cov` |
| 未使用依赖 | `cargo udeps` | 需要 nightly; `cargo install cargo-udeps` |
| 并发正确性 | `loom` 测试 | 针对手写同步原语, 不是所有并发代码 |
| 模糊测试 | `cargo fuzz` | 解析器, 协议, 反序列化输入 |
| 基准 | `cargo bench` / `criterion` | 性能结论要有数据 |

## 推荐 lint 配置

放在 workspace `Cargo.toml`. `[lints]` 表需要 Rust 1.74+.

```toml
[workspace.lints.rust]
unsafe_op_in_unsafe_fn = "deny"
unused_must_use = "deny"

[workspace.lints.clippy]
pedantic = { level = "warn", priority = -1 }
unwrap_used = "warn"
expect_used = "warn"
undocumented_unsafe_blocks = "warn"
await_holding_lock = "warn"
```

各 crate 加一行继承:

```toml
[lints]
workspace = true
```

`clippy.toml` 补充:

```toml
msrv = "1.80"                  # 与 Cargo.toml 的 rust-version 保持一致
allow-unwrap-in-tests = true   # production code still warns
allow-expect-in-tests = true
```

注意:

- `pedantic` 噪音大, 不要一次全开再全 allow; 按项目实际情况挑.
- restriction 类 lint (`unwrap_used`, `expect_used`, `undocumented_unsafe_blocks`) 默认不启用, 必须显式列出.
- `#[allow]` 必须写理由; 新代码优先 `#[expect]` (M-LINT-OVERRIDE-EXPECT).
- 不要用 `#![deny(warnings)]`, 升级编译器会误伤.

## CI 模板

按平台翻译, 核心步骤不变:

```yaml
jobs:
  check:
    steps:
      - run: cargo fmt --all -- --check
      - run: cargo clippy --workspace --all-targets --all-features -- -D warnings
      - run: cargo test --workspace --all-features
      - run: RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps
      - run: cargo deny check
      # optional, only when the crate has unsafe:
      - run: cargo +nightly miri test
```

如果 CI 跑不了 `miri`, 至少在 PR 模板里要求作者说明: 改了哪些 unsafe, 为什么安全, 本地是否跑过 miri.

## 工具查不到的东西

这些必须人工审查, 也是本 skill 的主要价值:

- 业务逻辑是否正确: 状态机, 边界, 单位, 精度, 一致性
- safe API 是否健全: 编译器不检查你的不变量
- 取消安全: 编译器不关心 drop 时状态是否一致
- 死锁, 活锁, 锁顺序: safe Rust 照样死锁
- 错误语义是否正确: 吞错, 错分类, 上下文丢失
- API 语义是否清晰, 命名是否误导
- 性能代价: 编译器不会告诉你这个 clone 在热路径上
- 测试是否真的测了行为, 而不是同义反复
- 依赖和 feature 组合是否合理
- 变更的影响范围: 谁在调用, 哪些测试会被破坏

## 常用排查命令

```bash
# 看公开 API 形状
cargo public-api

# 看依赖树里重复的版本
cargo tree --duplicates

# 看某个 feature 打开了什么
cargo tree -e features -i some-crate

# 看测试耗时, 找慢测试 (nightly)
cargo test -- -Z unstable-options --report-time

# 展开宏 (排查宏生成的代码)
cargo expand
```

这些是辅助手段, 不属于每次必跑.
