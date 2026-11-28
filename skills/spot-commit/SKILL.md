---
name: spot-commit
description: Commit changes to the spot repository, running clang-format and flagging anything unsuitable.
---

# Spot Commit

提交 spot 仓库的改动。流程: 审查脏文件 → clang-format → 提交。

## 背景

`cpp-infra/` 曾经是 git submodule,2026-09-23 并入 spot 成为普通目录
(见 `spot/docs/adr/0004-infra-merged-into-spot.md`)。所以**不再有"先提交子模块"这一步** ——
改 `cpp-infra/` 就跟改 `strategy/` 一样。

仓库里只剩一个子模块 `dev/trade_py`(很少变动)。它若有改动,仍按子模块流程先提交它。

## 流程

### 1. 检查改动

```bash
cd /kcex/cpp/spot
git status --short && git diff --stat HEAD
```

顺带看一眼唯一的子模块:

```bash
git submodule status        # 行首是 '-' 或 '+' 或 'U' 才需要处理
```

### 2. 审查脏文件

逐个检查所有 modified / untracked 文件。对于每个文件判断：

- **适合提交**: 源代码改动、测试、CMakeLists、文档
- **不适合提交**: build 产物、临时文件、本地配置、IDE 文件

如果有文件不适合提交：
- 停下来，告诉用户哪些文件有问题，为什么
- 让用户决定：加到 `.gitignore` 还是删掉
- 用户确认后再继续

**注意**: 仓库里可能同时有别的会话正在写的文件。不确定来源的文件
(尤其是 untracked 的)先问用户,不要默默捎带。

### 3. clang-format

格式化 C++ 文件（排除第三方代码和构建产物）：

```bash
cd /kcex/cpp/spot
find . \( -name "*.cpp" -o -name "*.hpp" \) \
  -not -path "*/_deps/*" -not -path "*/build*" \
  | xargs clang-format -i
```

格式化后重新检查 `git diff` —— 如果有纯格式变动，无需和用户确认, 直接继续。

### 4. 提交

```bash
git add <改动文件>
git commit -m "<描述>"
```

commit message 规范：
- 格式: `type(scope): summary`
- type: `feat` / `fix` / `refactor` / `test` / `chore` / `docs`
- scope: 目录或模块名，如 `infra` / `adapters` / `strategy` / `config` / `tests` / `build`
- summary: 中文，简要描述改了什么

例如:
```
fix(infra): 修复 ssl::stream reactor 泄漏导致 io_context::run() 挂死
```

**正文要写"为什么"**, 不只是"改了什么" —— 本仓库的既有提交都是这个风格, 值得对齐。
如果改动涉及多个独立主题，拆成多个 commit。

### 5. 最终检查

```bash
git status
git log --oneline -3
git status -sb | head -1     # 确认领先远端的提交数
```

确认没有遗漏的 dirty 文件。

**验证由 `.git/hooks/pre-push` 负责**(推送时自动跑 `--run-unit-test`, 那是
`-O2 + ASan/UBSan` 的完整档)。本地迭代用 `./build.sh debug --fast-test`,
不要为了提交单独跑全量验证 —— 很慢且不给出额外信息。

## 异常处理

| 情况 | 处理方式 |
|------|---------|
| 有不该提交的文件 | 停下来让用户决定 |
| untracked 文件来源不明(可能是别的会话的) | 停下来问用户, 不要自己判断 |
| clang-format 产生了纯格式 diff | 直接继续, 无需确认 |
| 子模块 `dev/trade_py` 有 merge conflict 标记 | 停下来让用户先解决 |
| commit message 不确定怎么写 | 把改动的文件列表和 diff 摘要给用户，让用户写 message |

## 规则

- **不管改动来源**——之前对话改的、用户自己改的、其他会话改的, 只要确认该提交就提交
- **不确定就问**——有异议的文件停下来，不要自己做决定
- **不要 force push**——永远不用 `--force`
- **不要顺手改无关的东西**——每一行改动都要能追溯到本次任务
