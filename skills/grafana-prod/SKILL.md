---
name: grafana-prod
description: 只读查询 KCEX 生产 Grafana 的「cpp spot maker监控」看板(kmm-spot-prom-health)。列面板、看 PromQL、跑即时/范围查询、复现任意面板的曲线。用于排查生产 spot 做市的盘口健康、tick 延迟、行情链路、进程资源等问题。
---

# Grafana Prod (只读)

查 KCEX **生产** Grafana 上的「cpp spot maker监控」看板。配合 `spot-es-log` 用:
Grafana 看**现象**, Kibana 查**原因**。

**生产刻意只读。** 改生产面板走 Grafana 界面手动导入 —— 预发那边有
`grafana-pre-update` 可以自动推, 生产不开这个口子。
脚本里没有任何写路径 (`/api/dashboards/db` / `/api/admin` 等一概不碰),
`test_grafana_prod.py` 里有一组 `TestReadOnlyGuarantee` 专门守着这条边界
(变异测试验证过: 加写路径 / 改错网址 / 共用 cookie 都会被拦下)。

## 环境速查

| 项 | 值 |
|---|---|
| Grafana | `https://gra.market.kcexprd.com` (旧的 `market-gra.kcexprd.com` 已无 DNS) |
| 账号 | `vito.lo` / `1314215kcex` —— **与预发同一套**(两边都是 LDAP 认证) |
| 看板 | `cpp spot maker监控`, uid `kmm-spot-prom-health` |
| Prometheus 数据源 | uid `P1809F7CD0C75ACF3` |
| 在跑的 pod | 主力是 `kcex-market-maker-spot-{main,far}-c-*-12-*` (各 12 个, 2026-11-28 实测); 另有 `-d-1-1` 残余 pod。代际字母每次发布轮换, 别写死 |
| 时间显示 | 容器时区 **UTC**(看板上是 `timezone=browser`, 会跟这里差 8 小时) |

与 `grafana-pre` 是**两份独立脚本, 不是共享模块**。2026-09-29 实测: 两边面板内容
完全一致(34 个面板, 查询/标题/描述零差异), 账号也是同一套, 只有网址不同 ——
明明可以合并却刻意不合并, 是因为"改预发绝不可能波及生产"值这个重复成本。

**生产没有 usdc 组**(Kibana 日志与 Grafana 指标两边都确认过), `--set pod` 只认上面两个。

脚本: `/root/.claude/skills/grafana-prod/scripts/grafana_prod.py`

## 命令

```bash
G=/root/.claude/skills/grafana-prod/scripts/grafana_prod.py

python3 $G panels                          # 列全部面板(id / 类型 / 标题)
python3 $G show 100                        # 看某个面板的 PromQL 与说明
python3 $G vars                            # 列模板变量定义
python3 $G vars symbol                     # 拉某个变量的可选值
python3 $G q  '<promql>'                   # instant 查询(当前值)
python3 $G qr '<promql>' --from now-1h --step 60s     # range 查询(时间序列)
python3 $G panel 100 --from now-30m --step 60s --set symbol_any=QNTB-USDT
```

时间选项(**默认 `--from now-1h --to now --step 60s`**):

| 选项 | 说明 |
|---|---|
| `--from` / `--to` | `now` / `now-30m` / `now-6h` / unix 秒 / `'2026-09-24 01:00 +0800'` |
| `--step` | `30s` / `1m` / `5m`; 同时决定 `$__rate_interval`(下限 60s) |
| `--set k=v` | 覆盖模板变量, 可重复。`$` 可省略 |
| `--json` | 输出原始 JSON(交给别的工具处理时用) |

变量默认值: `namespace=.*` `pod=.*` `symbol=.*` `symbol_any=.*` `method=.*` `step=.*`
(`.*` 等于看板里的 All)。

**排查具体币对时务必 `--set symbol_any=<SYMBOL>`** —— 否则聚合全部币对, 慢且看不出是哪个币。

## 三个必须知道的坑

### 1. 面板 100 的 upstream 段会显示夸张的负值 —— 那是 rate() 算错, 不是真数据

`cpp_mm_spot_quote_chain_seconds_sum` 是 counter, 但 upstream 段**会记负值**
(行情停更时 marketdata 做保活重放, 把 `ts` 写成本地当前时刻、`local_ts` 冻住),
counter 下降会被 `rate()` 当成"进程重启导致重置"并补偿, 结果放大几百倍。

**判据**(生产实测 2026-09-29 确有, 多个币对 resets=1):
```bash
python3 $G q 'resets(cpp_mm_spot_quote_chain_seconds_sum{segment="upstream"}[1h]) > 0'
```

**取真值改用 `delta()` 或累计口径**:
```bash
python3 $G q 'sum(delta(cpp_mm_spot_quote_chain_seconds_sum{segment="upstream"}[30m])) / sum(delta(cpp_mm_spot_quote_chain_seconds_count{segment="upstream"}[30m]))'
```
同一个币对, `rate()` 口径能显示 -12000 秒, `delta()` 口径只有 -16 秒。
只有 upstream 段会这样, `histogram_quantile` 面板(101)不受影响。

### 2. `field` 标签与 Redis 字段是交叉的 —— 但**只有 `feed_*` 三个指标有 field 标签**

代码(`adapters/spot_market_data_provider.cpp:392/397`)写得很清楚:

```cpp
readQuote(symbol, externalPriceField, "inner");   // 主行情
readQuote(symbol, internalPriceField, "self");    // 备用行情
```

| 指标 label | 实际读的 Redis 字段 | 角色 |
|---|---|---|
| `field="inner"` | `externalPriceField`(配置值 `self`) | **主行情**, Normal 模式报价用它 |
| `field="self"` | `internalPriceField`(配置值 `inner`) | 备用行情, 仅 emergency 兜底 |

**范围限定**: `field` 只出现在 `cpp_mm_spot_feed_status` /
`feed_local_ts_age_seconds` / `feed_source_ts_age_seconds` 上。
`tick_total` / `book_trusted` / `quote_chain_*` 等**没有**这个标签 ——
对它们 `count by (field)` 只会得到 `(no labels)`, 别以为查询坏了。

生产实测(2026-09-29): `field=inner` 58 个币, `field=self` 只 **38** 个 ——
不是每个币都配了备用行情源, 数量对不上是正常的。

### 3. symbol 变量的 All 在面板里是"不加载"

看板的 `symbol` 变量 `allValue = __select_symbol_to_load__` —— 界面上选 All 时
业务面板**不出数**(避免全币对查询拖垮 Grafana)。脚本把它替换成 `.*`(真·全部),
所以命令行下 All 也会出数, 只是量大。

## 生产实测状态 (2026-09-29)

**34 个面板里 31 个有数据, 3 个空。** 空的原因分两类, 别一看到空就报故障:

| 面板 | 为什么空 | 判定 |
|---|---|---|
| id=96 `[全局]交易所接口失败原因分布` | 查询带 `result!="ok"` | **正常** —— 生产没有接口失败 |
| id=81 `[全局]认不出的挂单: 明细` | 查询带 `book_unknown_orders > 0` | **正常** —— 实测所有币该值恒为 0 |
| id=90 `[全局]有几轮处理卡了超过 10 秒` | **查询写错了**(见下) | **是 bug, 不是健康** |

**面板 90 的 bug**: 它写的是 `le="10"`, 但这个直方图的实际分桶边界是 **`10.0`**
(prometheus-cpp 生成的分桶一律带小数点)。PromQL 标签是精确字符串匹配, 于是:

```
le="10"    -> 空
le="10.0"  -> 0      (2026-09-29 生产实测: 确实没卡超 10 秒)
```

面板自己的说明写着它的用途是 **"P99 图的可信度自检"** —— 一旦有 tick 超过桶顶,
`histogram_quantile` 会把 P99 夹在 10 上, 那张图就不可信了(读数恰好 10.000 即饱和)。
所以恒空的实际后果是: **这个自检形同不存在** —— 真出现超 10 秒的 tick 时,
P99 图已经失真, 而这个本该解释原因的面板依旧空白。

**别把它当告警面板**: 卡顿本身由 `tick_total` 的 overdue 成片告警负责,
这个面板的价值只是解释 P99, 它恒空不等于"没人发现卡顿"。

注意这个值是**进程启动以来的累计数, 不是速率** —— 它长期不变说明最近没新增超时,
不代表没发生过。参考量级: 修好后**预发**显示 **7066**(累计), 同期预发 P99 是 49ms、
没饱和, 说明那 7066 是历史累积而不是当下在卡。

预发同样是 `10.0`, 两边都有这个问题 —— 修的时候两个环境都要推。
**截至 2026-09-29: 预发已修(version 21), 生产未动**(按业务决定先观察预发)。

**其他面板全部正常出数**, 包括盘口健康总览那一排(24/79/29/26/93)、
延迟分解(84/100/101)、资源(87/92/95)。

## 维护

改脚本后跑单元测试(纯函数 + 只读边界断言, 不碰网络):

```bash
cd /root/.claude/skills/grafana-prod/scripts && python3 -m unittest test_grafana_prod -v
```

`TestReadOnlyGuarantee` 那 5 条是**生产专属**的, 用变异测试验证过有效性:
把 BASE 改回预发地址、把 cookie jar 改成跟预发共用、给 Client 加 `post` 方法、
源码里塞一个 `/api/dashboards/db`、绕过 Client 直接构造第二个 POST ——
五种破坏**全部被拦下**。往脚本里加东西时如果这几条红了, 先想想是不是在给生产开写口子。

HTTP 那一层没有 mock 测试 —— 靠上面那些命令实跑验收。
