---
name: tiangong-pre-deploy
description: 用天工 (Tiangong Ops Platform) 把 KCEX spot 做市应用发布到 pre 预发环境, 触发构建 + 批量发布所有单元。默认用 develop 分支最新 commit, 如果该 commit 在远端打了 tag 就用最新的 tag 构建。默认只发 spot-main / spot-far; **USDC 那两组默认不发**, 必须显式 --include-usdc 且先与用户确认。也记了同平台上"单实例应用"(没有应用单元的)该走哪条发布接口、pod 日志与逐阶段详情这些只读接口在哪、以及这个账号的权限边界。
---

# 天工 pre 发布

把 spot 做市应用发到**预发 (pre)** 环境: 从天工的 git 分支/tag 构建镜像, 然后批量发布到该应用的
所有部署单元 (pod)。

## 核心业务规则

**发布什么版本, 取决于远端 develop 的 commit 有没有 tag:**

| 情况 | 构建用的 ref | 产出的镜像名 |
|---|---|---|
| develop 最新 commit 有 `v*` tag | **用那个 tag** | `v2.0.43-43fb7df-xxxxx` |
| develop 最新 commit 没有 tag | 用 `develop` 分支 | `develop-43fb7df-xxxxx` |

两个要点:

1. **只看远端, 不看本地。** 用 `git ls-remote` 直接问 gitlab, 与本地 clone 无关,
   本地未推送的 commit 不会影响判断。
2. **必须 flush 平台缓存。** 平台把 tag 列表缓存在自己的 sql 里, 刚推的 tag 不 flush 是
   看不见的 (接口返回 `cached: true, source: sql`)。脚本在发布前会自动调
   `GET /jobs/<id>/git-refs?refresh=true` 强制它回源 (返回 `cached: false, source: remote`)。

tag 的形状由平台约束: `validation.tagPattern = ^v[0-9]+(?:\.[0-9]+){1,3}$`。
不合这个形状的 tag (比如 `vito/dev`) 不会当选, 会退回用 branch。
排序按**数字**比大小, 不是字符串 —— 字符串排序会把 `v2.0.9` 排在 `v2.0.43` 前面。

## 环境速查

| 项 | 值 |
|---|---|
| 平台 | `https://tiangong.infra-tool.com` |
| 接口前缀 | `/api/v1`, cookie 认证 (`/auth/login` -> `/auth/mfa/verify`) |
| 出网方式 | 本容器到 `172.20.x` **没有路由**, 只能走 Docker 宿主代理 `192.168.65.1:3128` |
| gitlab | 直连 (ssh), 不需要代理 |
| 账号 | `vito.lo`, 权限 `writableEnvironmentScopes = [pre, test]` |
| **能碰的环境** | **只有 pre 和 test。prd 权限是空的, 发不了生产。** |

目标应用:

| 应用 | job | pre deploy | 单元数 | 默认发? |
|---|---|---|---|---|
| `kcex-market-maker-spot-main` | 15 | 29 | 5 | ✅ |
| `kcex-market-maker-spot-far` | 14 | 27 | 5 | ✅ |
| `kcex-market-maker-spot-usdc-main` | 17 | 33 | 3 | ❌ 必须 `--include-usdc` |
| `kcex-market-maker-spot-usdc-far` | 16 | 31 | 3 | ❌ 必须 `--include-usdc` |

### 🔒 不发 USDC（硬规则, 2026-10-06 用户拍板）

**`deploy` 默认只发 main + far。要发 USDC 必须显式加 `--include-usdc`，
而且在动手前先跟用户确认一次。**

两条约束由脚本强制, 不靠自觉:

- 不带 `--include-usdc` 时,**目标里只要出现 USDC 就直接报错退出, 一个批次都不提交** ——
  光在命令行点名不算"额外说明", 点名只说明"要这几个", 不说明"我知道里面有 USDC";
- 不带参数时目标是 `DEPLOY_DEFAULT_APPS`(main+far), 不是整个舰队。

为什么: 这组在预发是**空跑**的(`stat_tick_latency samples=0`, 一笔不接), 发它没有任何
收益, 只是白重启一批 pod。这条规则的起因就是"默认全发"这个行为导致过一次误发。

只读命令(`status` / `apps` / `ref`)不受限, 仍然列**全部四个** —— 看不到不等于不存在。

job / deploy 的 id **不写死在脚本里**: 脚本按应用名去查, 再挑
`deployForm.environment == "pre"` 的那个 deploy。这样即使以后重建了部署配置,
也不会发错集群 (test 和 pre 在同一个 EKS 集群上, 靠 namespace 区分, 光看集群名分不出来)。

## 一次性准备: 存凭据

脚本里**不含任何密钥**。它从环境变量或 `~/.tiangong/credentials.env` (权限 600) 读。

这台机器上**已经配好了**, 正常情况下不用再动。换机器或换账号时:

```bash
mkdir -p ~/.tiangong && chmod 700 ~/.tiangong && printf '%s\n' 'TG_USER=vito.lo' 'TG_PASS=<密码>' 'TG_TOTP_SECRET=<base32 密钥>' > ~/.tiangong/credentials.env && chmod 600 ~/.tiangong/credentials.env
```

**别用 `cat > ... <<'EOF'` 的 heredoc 写法**: 结束标记必须顶格, 一旦粘贴时被缩进 (哪怕是 2 个空格),
shell 就会一直停在 `heredoc>` 等你输入, 整段命令**一行都不会执行**, 而且不报错 —— 很容易以为已经建好了。
上面的 `printf` 单行写法粘贴安全。

`TG_TOTP_SECRET` 等同于第二因素本身, 不要进 git, 不要外发。
想临时用别的账号, 直接 `TG_USER=xxx TG_PASS=yyy TG_TOTP_SECRET=zzz python3 ...` 覆盖即可。

## 命令

```bash
T=/root/.claude/skills/tiangong-pre-deploy/scripts/tiangong_pre_deploy.py

python3 $T login                 # 登录并缓存会话 (cookie 存在 scripts/.session.json)
python3 $T ref                   # 只算不发: 看这次会用哪个 ref 构建
python3 $T apps                  # 列出目标应用和各自的 pre deploy (四个都列)
python3 $T status                # 看当前每个单元跑的是什么镜像 + 最近批次
python3 $T status kcex-market-maker-spot-main

python3 $T deploy --dry-run      # 全流程走一遍但不提交 (默认只有 main + far)
python3 $T deploy --watch        # 正式发布 main + far 并盯到结束
python3 $T deploy kcex-market-maker-spot-main kcex-market-maker-spot-far --watch
python3 $T deploy --include-usdc --dry-run   # 只有显式开口才会带上 USDC
```

`deploy` 的可选项:

| 选项 | 说明 |
|---|---|
| `--dry-run` | 解析目标 + ref, 打印计划, 不提交 |
| `--watch` | 每 20s 轮询, 直到所有批次到终态 |
| `--timeout N` | `--watch` 的总超时, 默认 3600s |
| `--concurrency N` | 每批同时发几个单元, 默认 4 |
| `--serial` | 串行发 (concurrency=1) |
| `--skip-matched` | 跳过已经在跑目标镜像的单元 (默认不跳) |
| `--no-stop-on-failure` | 某个单元失败也继续发剩下的 |

## 发布前会做的检查

`deploy` 在提交前会:

1. 查每个 deploy 的 `occupiedUnits`, 如果目标单元正被别的批次占着 -> 直接报错退出, 不提交。
2. flush 一次 git refs (见上)。
3. 每个应用各发一个 batch, 一次构建共享镜像, 再铺到该应用的所有单元。

提交成功返回的是 **HTTP 202** (已受理), 不是 200, 批次状态是 `排队中`。
单次构建实测约 8 分钟 (5 个单元)。完成后 `imageTag` 才有值。

## 计时与失败排查

- 批次状态: `排队中` -> `构建中` -> (`成功` / `失败`)。`status` 命令看最近 3 个批次。
- 想看单个单元的构建日志: 走网页 `应用详情 -> 任务详情`, 或
  `GET /jobs/<jobId>/deploys/<deployId>/runs/<runId>`。脚本目前不拉日志。
- 登录失败且确认密码没错 -> `TG_TOTP_SECRET` 过期了, 重新从 2FA 二维码解一次。
- `git ls-remote failed` -> 到 gitlab 的 ssh 不通, 这条和平台代理是两条独立链路。

## 另一类应用: 单实例的走的是另一条接口

> 这一节跟 spot 舰队无关, 是给同平台上**没有应用单元**的应用用的
> (例如 `kcex-market-future-alpha-hedge`, job 227)。记在这里是因为接口是同一个
> 平台的, 而上面那个 `deploy` 命令对这类应用**会被 400 拒掉**。

`publish-batches` **只给"多单元应用"** —— `job.deploymentUnitEnabled = true`
且有 `deploymentUnits` 的那些(整个 spot 舰队都是)。没有单元的调它是:

```
400 只有启用托管工作负载的多单元应用支持批量发布
```

单实例走这条, body 只有三个字段。**这是平台前端自己发的形状** —— 从
`assets/ApplicationDetail-*.js` 里读出来的, 不是猜的(猜的路由全是 404):

```
POST /jobs/{jobId}/deploys/{deployId}/publish
{"gitRefType": "branch", "gitRef": "develop", "buildTemplateVersion": "标准发布-rust"}
```

只构建不部署: 同一路径把 `publish` 换成 `build-image`
(deploy 的 `buildOnlyEnabled` 为 false 时回 `当前环境未启用仅构建镜像`)。

### 几个只读接口, 排查时省得再去翻前端

| 用途 | 接口 |
|---|---|
| pod 列表 | `GET /jobs/{id}/deploys/{id}/pods` |
| **pod 日志** | `GET /jobs/{id}/deploys/{id}/pods/{name}/logs` |
| **逐阶段状态 + 每阶段的日志** | `GET /jobs/{id}/deploys/{id}/runs/{runId}/detail` |
| 运行列表 | `GET /jobs/{id}/deploys/{id}/runs` |
| 工作负载状态(副本/就绪) | `GET /jobs/{id}/deploys/{id}/workload` |

`runs/{runId}/detail` 是排查构建失败最有用的一条: `stages[]` 里每个阶段都带
`status` / `reason` / `logs`, 失败那一段的日志直接可读。

### 权限边界(实测)

`vito.lo` 有 `applications.publish` / `build` / `cancel` / `rollback` / `terminal`,
**没有** `applications.update` 和 `applications.deploy-config.update`:

- `PUT /jobs/{id}`(改应用定义, 例如 `dockerfilePath`)-> `403 无此操作权限`
- 改部署配置(环境变量 / 探针 / 资源 / 副本)-> 同样改不了

这两类只能找有权限的人(业务负责人 / 运维)。

**还有一处平台限制值得记**: **没有"覆盖容器命令"的地方** —— 发布表单里没有
command/args 字段。容器跑什么**完全由镜像的 `CMD` 决定**, 所以要让一个应用在
pre 跑某条链路, 只能改镜像的 CMD。

## 这套东西的边界

- **只做 pre。** 生产有自己的发布流程, 这个账号也没有 prd 的写权限。
- **不推代码。** 平台是从 gitlab 构建的, 本地没推的 commit 不会被构建。
  要先让某段代码上 pre, 得先 push 到 gitlab。
- **不是幂等的重试工具。** 连点两次会发两个批次 (第二次会因 `occupiedUnits` 被拦下,
  但第一次如果已经跑完就不会拦)。
- **USDC 默认不发** —— 守门在脚本里 (`check_usdc_allowed`), 不靠自觉。
  只点名不带 `--include-usdc` 会被直接拒绝, 一个批次都不提交。
- 单测只覆盖纯逻辑 (`test_tiangong_pre_deploy.py`, 64 个用例, 含 9 条 USDC 守门)。HTTP 层
  没有被 mock —— 靠实跑验收, mock 出来的"通过"只是自欺欺人。
