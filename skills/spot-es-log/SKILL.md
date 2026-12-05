---
name: spot-es-log
description: 拉取并排查 KCEX spot 的预发(pre)和生产(prod)日志。用户给出环境 + 时间区间 + 问题(如"生产昨晚 3:30-8:00 横盘, 看是不是下游出了问题"), 用 curl 直查 Kibana/ES, 结合日志字典定位原因。
---

# Spot ES Log

排查 KCEX spot 的历史日志, **预发和生产都支持**, 随时可拉。
用户提供**环境 + 时间区间 + 问题描述**, 由本 skill 决定查什么、怎么查, 最后给出带证据链的排查结论。

## 环境速查

| 项 | 预发 (pre) | 生产 (prod) |
|---|---|---|
| Kibana | `https://kibana.kcextest.com` | `https://kibana.kcexprd.com` |
| 账号 | `vito.lo` / `vito.lo` | `vito.lo` / `vito.lo123` |
| space | `market` | `market` |
| ES 索引 | `market-kcex-market-maker-spot-*` | 同左 |
| 数据保留 | 约 2 天 | 约 4 天 |
| 部署组 | main / far / **usdc** | main / far (无 usdc) |
| 日志时间 | `@timestamp` 是 **UTC**(带 Z) | 同左 |
| 日志级别 | INFO / WARNING / ERROR | 同左 |
| **跑的版本** | develop 附近(新) | **v2.0.47 (2026-11-28 实测, 落后 develop)** |
| **tick 日志格式** | 新格式(正常项省略) | **新格式** (v2.0.45 起; 旧格式对照表仅对 v2.0.44 及更早有用) |

**两边版本不同 → tick 日志可能长得不一样。** 这是查生产最容易踩的坑,详见
`### tick_done` 开头的「两套 tick 格式」对照表。**2026-11-28 核实时生产已是 v2.0.47,
用新格式** (出现 `price:[min, max]`、没有 `min_price:` 就是新格式); 下面的旧格式对照表
是针对回滚到 v2.0.44 及更早版本的场景。照着一侧的写法去 grep 另一侧, 会一无所获。

**拿不准某环境跑的是哪个版本, 直接问 ES, 别猜**:
```bash
$S --site prod --group main --from now-5m --msg "tick done" --size 1 --raw --no-breakdown \
  | python3 -c "import json,sys; print(json.load(sys.stdin)['hits']['hits'][0]['_source']['kubernetes']['container_image'])"
```
镜像 tag 形如 `...spot-main:v2.0.44-d1aa8c6-v2hb9` —— `v2.0.44` 是 git tag,
`d1aa8c6` 是它指向的 commit。**生产一旦升级, 上面那张格式对照表就过时了, 用这条命令现场核对。**

**site 拿不准时必须先问用户, 不要默认挑一个。**

## 六个必须知道的坑

这六条都会让"查不到"看起来像"没有这条日志", 从而得出错误结论。

1. **容器名里的代际字母会轮换, 绝对不能写死。**
   容器名形如 `kcex-market-maker-spot-{main|far|usdc}-{代际字母}-{1|2}-{1|2}`。
   代际字母每次发布轮换, 且预发/生产**不一致**。实测(2026-09-24):
   预发活跃的是 `-c-1-2`/`-c-2-2`, 生产活跃的是 `-d-1-1`。
   写死 `*-e-1-1` 之类会静默返回 `total=0`。
   **永远用前缀模式** `kcex-market-maker-spot-main-*`, 交给 `--group main`。

2. **同一组里同时存在活跃和僵尸容器。**
   前缀模式会同时匹配到 `main-d-1-1`(活跃, 打 tick done)和 `main-a-1-1`/`-b-1-1`(旧代际, 只打配置拉取日志, `tick done` 恒为 0)。
   脚本默认打印**容器分布**, 一眼就能看出哪个是活的。看到某个容器 0 条, 它就是僵尸, 别当故障。

3. **索引按天分, 但按北京时间分天, 不是 UTC。**
   实测边界在 UTC 16:00: `@timestamp = 2026-09-23T16:00Z` 的日志落在
   `market-kcex-market-maker-spot-2026-09-24` 索引里。脚本默认用通配索引, 一般不用管;
   要手动 `--index` 收窄到某天时, 记住这一天是**北京时间的日子**。

4. **没有 DEBUG 级别。** ES 里只有 INFO / WARNING / ERROR。
   老文档里的 `plan_update_done` / `step_tick` 这类"DEBUG 级别"事件**在 Kibana 里查不到**。

5. **生产索引的 `module` 字段没有 `.keyword` 子字段。**
   生产上 `module.keyword` 聚合返回空, 预发正常。所以**不要按 module 过滤**, 按 `level` / `message` / 容器过滤。

6. **单条 `memory_stats` 是巨大 JSON。**
   `--size` 大 + 不加 `--msg` 会被它刷屏。脚本已把响应走临时文件(不再受 argv 上限限制), 但查询本身还是要收窄。

## 拉日志脚本

脚本: `/root/.claude/skills/spot-es-log/scripts/query_logs.sh`

```bash
S=/root/.claude/skills/spot-es-log/scripts/query_logs.sh

# 生产 主组 最近 15 分钟的 ERROR(倒序)
# 注意: 生产 ERROR 量级随版本和故障变化。2026-09-24 实测 24h 只有 1 条;
# 2026-11-28 实测 24h 1456 条 (主要是下单全被拒守卫 + 下单请求断流)。
# 返回 0 不代表工具坏了, 先核对版本 / 时间窗 / 索引。
$S --site prod --group main --from now-15m --level ERROR --desc

# 平时更常用的是看 WARNING
$S --site prod --group main --from now-15m --level WARNING --desc

# 预发 北京时间凌晨 3:30-8:00 的 WARNING(日期要落在保留期内)
$S --site pre --from "2026-09-23 03:30 +0800" --to "2026-09-23 08:00 +0800" --level WARNING --size 500

# 生产 far 组某具体容器的 tick done
$S --site prod --container 'kcex-market-maker-spot-far-d-1-1' --from now-1h --msg "tick done"

# 只看某个币
$S --site prod --group main --from now-1h --msg "AGLD-USDT"

# 先确认这个环境/时间窗到底在跑哪些币(币名用错会得到 total=0)
$S --site prod --group main --from now-30m --msg "tick done" --size 3000 --no-breakdown \
  | /usr/bin/grep -oE 'tag=[A-Z0-9]+-USDT' | sort -u
```

**两个环境的币不完全一样**: 实测(2026-09-24) `SOL-USDT` 在预发有、在生产没有。
拿一个环境见过的币名去查另一个环境, 会得到 `total=0` —— 那不是故障。

参数:

| 参数 | 说明 |
|---|---|
| `--site pre\|prod` | **必填**, 决定 Kibana 地址与账号 |
| `--group main\|far\|usdc\|all` | 容器范围, 默认 `all` |
| `--container <模式>` | 直接给容器名通配, 覆盖 `--group` |
| `--from` / `--to` | 任意 date 可解析格式(自动转 UTC), 或 ES 相对时间 `now-15m` |
| `--level` | `INFO` / `WARNING` / `ERROR` |
| `--msg` | message 字段短语匹配 |
| `--size` | 返回条数, 默认 50 |
| `--desc` | 时间倒序(默认升序 = 时间线顺序) |
| `--raw` | 输出完整 ES JSON(要 pod_name / trace_id 时用) |
| `--no-breakdown` | 不打印容器分布 |
| `--index` | 覆盖索引(默认通配) |

输出首行是查询自述(`site` / `group` / `container` / 时间窗 / 过滤条件)+ **容器分布**,
然后是 `# total=N shown=M`, 再是日志行:
`@timestamp [LEVEL] 容器名 file:line | message`。

环境变量 `KIBANA_URL` / `KIBANA_USER` / `KIBANA_PASS` 可覆盖账号(密码轮换时用)。

**工作原理**(改脚本时注意): 走 Kibana internal search API `POST /s/<space>/internal/search/es`,
必须带 `x-elastic-internal-origin: Kibana` header, 否则 Kibana 返回 400
"not available with the current configuration"。响应写临时文件, 不走环境变量
(单条 memory_stats 就能撞爆 argv 上限)。

## 时间处理规则

1. **用户给的时间默认是北京时间(UTC+8)**, 脚本里直接传 `+0800` 让脚本转, 如 `--from "2026-09-23 03:30 +0800"`(注意日期要落在保留期内, 见第 3 条)。
2. 用户给"每天 3:30-8:00"这种**周期性**描述时, 先确认具体哪一天, 或默认查"昨天 + 今天"两个时间窗。
3. **先确认数据在不在**: 生产只留约 4 天, 预发约 2 天。查更早的时间窗只会得到 `total=0`, 那不是"没日志", 是"过期了"。
4. 时间窗不要太宽: 生产 main 组约 **310K 条/小时**(≈5K/分钟)。先窄后宽, 或靠 `--level`/`--msg` 收窄。
5. 注意 `--level` 的语义: 本服务里 **ERROR 基本都是告警事件**(走 `LOGE_AND_ALERT`, 同时会发 Lark)。

## 日志字典

### tick_done(每个 tick 一行, 核心汇总)
`spot_service_runner.cpp` `SymbolRuntime::logInfoSummary()`
(行号随版本漂移: 实测 2026-09-29 生产 v2.0.44 是 `:704`, 预发 develop 是 `:714`)

> **两套 tick 格式并存(2026-09-29 实测)。** 当时生产跑 v2.0.44 是**旧格式**,
> 预发跑 develop 是**新格式**。**2026-11-28 核实时生产已是 v2.0.47, 用新格式**
> (看到 `price:[min, max]` 且没有 `min_price:` 就是新格式; 版本以 ES 里的镜像 tag 为准)。
> 下面整节的描述与字段表**都按新格式写**; 下面的旧格式对照表只对回滚到 v2.0.44 及更早
> 的版本有用 —— 同一件事两边字面不同, 查老版本时按这张表换算:
>
> | 项 | 生产 v2.0.44(旧) | 预发 develop(新) |
> |---|---|---|
> | 价格字段 | `min_price:0.2005 max_price:0.2188`（两个独立字段） | `price:[0.2005, 0.2188]`（一个区间字段） |
> | 极小价格 | 定长 13 位小数 `min_price:0.0000000008662` | 科学计数法 `price:[9.258, 9.269]e-10` |
> | 正常项 | **全打** `orders(15/15=100%,max=ok)` `quota(158.0/158.0=100%,band=ok)` | **省略** `orders(8/10)` `quota(158.0/158.0)` |
> | `band` 阈值 | **80 / 100** | 79 / 101 |
> | plan 段 | `to_add(0) to_cancel(0) unchanged(30)` | `unchanged(16)` |
> | 行尾 | **全打** `brush=none fallback=none emergency_update=false ban_update=false rate_limit=0 req_err=0` | **整段不打** |
>
> **生产上 `quota(1000.0/1000.0=100%,band=over)` 不是越界** —— 旧阈值就是 100%,
> 整手取整造成的 100.004% 也会报 over。这正是 develop 上 `21727d6` 要消掉的噪音,
> 生产还没上。生产上真正该追的是 511% / 1249% 这种大幅越界。
> 想按新格式 grep 生产日志: 用 `min_price` 而不是 `price:[`。

```
tag=SOL-USDT trace_id=4496 tick done mode=normal ask1=2.0761 bid1=2.0697 strategies=3
before_tick: buy: step1: orders(2/15) quota(18.9/19.0) price:[2.0697, 2.0704]
             step2: orders(16/20) quota(1002.0/1000.0=100%,band=over) price:[...]
             sell: step1: ...
after_tick:  buy: ... sell: ...
plan: step1: to_add(13|0) to_cancel(2|0) unchanged(2) step2: unchanged(30) brush=buy(2.22@2.0729)
```

行尾那一串**只打非默认项**: 常态(没刷量 / 没兜底 / 网格没换 / 没限流 / 没报错)整段不打,
所以正常 tick 到 `unchanged(...)` 就结束了; 有异常才出现, 例如
`... unchanged(30) fallback=internal rate_limit=3`。

> **旧格式(v2.0.44 及更早)恰好相反(最容易读错的一处)**: 这一串**每 tick 全打**, 默认值写成
> `=none` / `=false` / `=0`:
> `brush=none fallback=none emergency_update=false ban_update=false rate_limit=0 req_err=0`
> 生产上看到 `brush=none` 是**正常**(= 这 tick 没刷量), `emergency_update=false` 也是正常。
> 别拿新格式的"看不到才正常"去读生产 —— 会读出满屏假异常。

| 字段 | 含义 |
|---|---|
| `mode` | `normal` / `ban` / `emergency` / `skip` |
| `ask1`/`bid1` | 本 tick 使用的买卖一价(`0` 或缺失 = 行情问题) |
| `strategies` | 参与规划的策略步数(0 = minWaitTime 跳过了策略执行, 不是故障) |
| `orders(x/y)` **(新格式)** | 该 step 现有订单数(档数)/目标档数。**正常就只打两个数**; 挂超了才补明细 `orders(20/10=200%,max=over)`。生产 v2.0.44 是旧格式: 每档都带 `=p%,max=`, 正常档长这样 `orders(15/15=100%,max=ok)` |
| `quota(used/limit)` **(新格式)** | 额度 = 挂单金额 / 该侧预算。**正常(79%~101%)只打两个数**; 出带才补 `=p%,band=low\|over`。生产 v2.0.44 是旧格式: 阈值 80/100 且**每档都打** —— 见本节开头的对照表。注意 band 是**告警口径**: 业务契约是 80%~100%, 告警线两侧各放 1% 容差(吸收整手取整与浮点噪音) —— `band=ok` 只表示'没到该报警的程度', 79.5% 也会是 ok。要看契约本身是否满足, 直接读这两个数 |
| `price:[min, max]` **(新格式)** | 该 step 本 tick 的挂单价格区间; 无挂单 → `price:n/a`。极小价格(< 1e-6, 如 VINU)写成科学计数法且**指数只写一次**: `price:[9.909, 9.919]e-10`(跨数量级时大的尾数形如 `10.079`)。头部 `ask1=`/`bid1=` 同样规则, 但各带各的指数。**生产 v2.0.44 是旧格式**: 两个字段 `min_price:X max_price:Y`, 极小价格写成定长 13 位小数, 头部同样 |
| `plan: to_add(ok\|fail)` / `to_cancel(ok\|fail)` / `unchanged(n)` | `a\|b` = **成功\|失败**。`fail > 0` 就是提交被交易所拒了, 是要查的信号。**成功与失败都是 0 的子句整段不打印**(没挂/没撤就没有这一段) |
| `plan: to_add(n)`(只有一个数) | 只算了计划、没走到执行阶段, 没有成败数据 |
| `brush=...` | 刷量成功才有: `brush=buy(2.22@2.0729)`。没刷就不打(**far 组永远不打**) |
| `fallback=...` | Emergency 行情降级链的非默认层: `internal` / `quote_cache` / `emergency_grid` |
| `emergency_update`/`ban_update` | 只在网格**成功提交**时出现(值恒为 `true`) |
| `rate_limit`/`req_err` | 只在**非零**时出现: 本 tick 的 429 次数 / request error 次数 |

**读这行的五个坑**(2026-09-28 改版后; **v2.0.44 及更早是旧格式**, 旧格式下这些项
一律**全打** —— 在生产上"看不到某字段"是真的没有, 不是'正常被省略了'):
1. **"正常就省略"**: 看不到 `=%` / `band=` 表示**那一项正常**, 不是没数据。要判断异常只看有没有 `band=low|over` 或 `max=over`。band 是**告警口径**: < 79% 才算 low、> 101% 才算 over(业务契约仍是 80~100, 那 1% 是给整手取整/浮点噪音留的容差)。
2. 百分比只有 1 位小数: `quota(1002.0/1000.0=100%,band=over)` 不是自相矛盾 —— 真值 100.2% / 或 100.004% 这种, 判定用的是原值, 显示才四舍五入。
3. 这只打**本进程负责的 step**(main 跑 0..N-2, far 只跑最后一步, 未 open 都不跑): main 的日志里不会再有 far 那个 step 的 0% 行(2026-09-28 前会打, 看着像"这一侧空了")。
4. 行尾整段没有 = 这一轮**没刷量、没兜底、没限流、没报错**; 计划段为空时连 ` plan:` 都不打(别把"没有"读成"日志被截断")。
5. 价格 < 1e-6 的币(VINU 那种)是**科学计数法**: `9.971e-10` 就是 `0.0000000009971`。这条线是 1e-6 —— 之上的币(包括 0.0000015)仍是定长写法。

注意 `mode=skip` 或 `ask1=bid1=0` 的 tick **不会打这行**(代码里提前 return), 所以"少了几个 tick"不等于故障。

**行尾出现 `fallback=...`(改版前写作 `fallback != none`)或 `mode=emergency` 是下游(行情/交易所)出问题的直接信号。**

### slow_tick(慢 tick 分阶段耗时)
`strategy_manager.cpp:1148` `logSlowTickIfDue()`, **WARNING 级别**

```
slow_tick: overdue tick per-phase breakdown, total_ms=334.8 resolve_quote_ms=323.6
quote_fetch_ms=0.2 spread_ms=0.0 update_strategies_ms=... step_plan_ms=... submit_ms=... brush_ms=... mode=normal
```

回答"这个 tick 慢在哪": `resolve_quote_ms` 大 → 上游报价/行情慢; `submit_ms` 大 → 交易所 API 慢。
**按 symbol + 间隔节流**, 所以条数不等于超时次数。429 降速窗期间成片出现是**特征不是故障**。

### 其他关键事件(实测线上是否可见, 2026-09-24 拉 24h 统计)

| 事件 | 位置 | 含义 | 线上可见 |
|---|---|---|---|
| `[position_stale]` | `spot_coro_strategy_context.cpp:374` | 仓位数据过期(>阈值), 用旧仓位继续 | ✅ 两环境都有 |
| `mode_transition` | `strategy_manager.cpp:200/275/312/330` | normal ↔ ban ↔ emergency ↔ skip 切换及原因 | ✅ |
| `price_default_grid_mode` | `strategy_manager.cpp:454` | 外部报价不可用, **进入 emergency 降级链**, 带 `reason=` | ✅ |
| `default_grid_orders_replace` | `strategy_manager.cpp:844` | 规划 emergency 网格订单 | ✅ |
| `special_grid_done` | `special_order_planner.cpp:233` | emergency/ban 网格已规划完成 | ✅ |
| `refill_order_skip` | `strategy_base.cpp:1199` | 有补单没挂出去, 本侧本轮少补 | ✅ 生产量极大(4.9M/24h) |
| `429_rate_limit_window_start` | `order_manager.cpp:1192` | 被限流, 进入 60s 降速窗(节拍压到 >=300ms, BTC/ETH 豁免) | ✅ |
| `*_rate_limited` | `spot_coro_exchange_client.cpp:330/597/749/896` | 批次被 429 中止, 下个 tick 重试。四种: `cancel_orders_` / `cancel_add_` / `add_orders_` / `brush_volume_` | ✅ 预发 488/24h, 生产 0 |
| `order_manager_step_failed` | | 订单提交失败 | ⚠️ 只在预发见到(35K/24h) |
| `fetch_symbol_configs_stats` | `spot_symbol_repository.cpp:331` | 5 分钟配置拉取统计(僵尸容器只有这条) | ✅ |
| `memory_stats` | `memory_stats.cpp` | jemalloc 大 JSON, **排查时忽略** | ⚠️ 只在预发见到 |
| `reconcile_*` / `plan_update_done` / `step_tick` / `429_backoff_cleared` / `ban_orders_replace` / `cancel_and_add` / `cancel_batch_failed` | | 老文档列过, **代码和线上都已消失** | ❌ 查不到 |

### ERROR 事件 = 告警事件

本服务所有 ERROR 都走 `LOGE_AND_ALERT` 宏, key 集中注册在
`adapters/spot_alert_log.hpp` 的 `kAlertRegistry`。**要枚举"可能出哪些 ERROR", 直接读那张表**,
比在日志里翻更准(每个 key 都配了中文标题/来源/排查建议)。

实测量级参考: 2026-09-24 生产 ERROR 仅 **1** 条; **2026-11-28 实测生产 24h 有 1456 条**
(主要是 H-USDT 下单全被拒守卫 + 下单请求断流的 read error)。预发 2026-09-24 是 358K 条。
**量级随版本和故障变化很大, 别拿旧数字当"正常"** —— 先看事件类型构成再判断。

## 排查方法论

### 第一步: 澄清输入
缺信息就问: **哪个环境(必问)**、具体日期(周期描述先确认哪天)、哪个组(默认 main+far 都查, main 为主)、时区(默认北京时间)。

### 第二步: 概览(先宽后窄)
```bash
# 1) 先确认这个时间窗有数据、且容器是活的
$S --site prod --group main --from now-1h --msg "tick done" --size 1
# 2) 时间窗内的 ERROR/WARNING
$S --site prod --group main --from "..." --to "..." --level WARNING --size 500
```
从**容器分布**确认活跃容器, 从 ERROR 列表判断: 行情 / 仓位 / 限流 / 代码逻辑。

### 第三步: 按症状钻取

| 症状 | 查什么 | 判定 |
|---|---|---|
| 横盘/不报价/订单不动 | `--msg "tick done"` 看 mode、ask1/bid1、fallback | `mode=emergency`、`ask1=0` → 下游行情问题。fallback 两种格式读法不同: **生产**(旧)是 `fallback=none` 才正常; **预发**(新)是**这串根本不出现**才正常 |
| 延迟高/卡顿 | `--msg "slow_tick"` 看各阶段耗时 | `resolve_quote_ms` 大 → 上游行情; `submit_ms` 大 → 交易所 API |
| 下游(行情/交易所)出问题 | `--level WARNING` + `position_stale`、`429_rate_limit_window_start`、`mode_transition`、`price_default_grid_mode` | 仓位 stale、429 集中、模式切换频繁 → 下游确认 |
| 限流 | `--msg "rate_limited"` | 被 429 中止的批次。**别用 `--msg "rate_limit"`**: 生产(旧格式)每条 tick_done 都含 `rate_limit=0`, 那样等于全量查询; 预发(新格式)只在非零时才打, 反而能用 |
| 铺单/撤单异常 | `--msg "tick done"` 比 before_tick / after_tick、`--msg "refill_order_skip"`、`order_manager_step_failed` | 缺口没补上且不是限流 → 提交被拦或算不出 |
| 某 symbol 单独异常 | `--msg "<币名>"`, 如 `--msg "AGLD-USDT"` | 单币挂 = 该币行情或配置; 全市场挂 = 系统/下游。**币名要在该环境真在跑**, 用错会得到 0 |

### 第四步: 对照验证
- **main vs far 对照**: 都异常 → 下游/共享服务; 只有 main → main 侧问题。
- **预发 vs 生产对照**: 只在预发复现 → 可能是预发实验配置; 只在生产复现 → 优先看生产配置和下游。
- **问题时段 vs 正常时段对照**: 拉相邻正常时段同样的查询, 确认异常是时段性的。
- 需要精确时间线时用 `--raw` 拿完整 `_source`(含 `kubernetes.pod_name`、`trace_id`)。

### 输出格式
```markdown
## 排查结论
**环境**: pre/prod  |  **时间窗**: <用户时间, 注明时区>  |  **组**: main/far

### 1. 结论
<一句话结论, 如: 3:30-8:00 横盘期间 mode=emergency 占比 100%, fallback=quote_cache,
行情源在此时段持续不可用, 是下游行情问题, 非本系统问题>

### 2. 证据
| 时间(UTC) | 事件 | 日志摘录 |
|---|---|---|
| ... | ... | ... |

### 3. 时间线
<关键事件按时间排列>

### 4. 对照
<main vs far / pre vs prod / 问题时段 vs 正常时段 对比结论>

### 5. 建议
<需要谁处理、还能怎么进一步验证>
```

## 注意事项

- `total=0` 先怀疑查询姿势(site / group / 时间窗 / 数据是否过期), 再下"日志不存在"的结论。脚本会主动提示。
- 查询量控制: 一次 `--size` 建议 <= 500; 量大的场景先聚合(level/msg 过滤)再钻取。
- 无法确认的结论不要猜, 证据不足就多拉一个时间窗/一个过滤条件。
