---
name: grafana-pre
description: 只读查询 KCEX 预发 Grafana 的「cpp spot maker监控」看板(kmm-spot-prom-health)。列面板、看 PromQL、跑即时/范围查询、复现任意面板的曲线。用于排查 spot 做市的盘口健康、tick 延迟、行情链路、进程资源等问题。
---

# Grafana Pre (只读)

查 KCEX 预发 Grafana 上**唯一一个看板**: `Home > Dashboards > market > cpp spot maker监控`。

**这是只读工具。** 脚本里没有任何写路径 —— 只发 `POST /login`(换会话) 和
`GET /api/...`(读看板 / 读变量 / 跑 PromQL)。不接受 URL 参数、不接受看板 uid 参数。
要改看板请走 Grafana 界面。

## 环境速查

| 项 | 值 |
|---|---|
| Grafana | `https://gra.market.kcextest.com` |
| 账号 | `vito.lo` / `1314215kcex` (已硬编码在脚本里) |
| 看板 | `cpp spot maker监控`, uid `kmm-spot-prom-health` |
| Prometheus 数据源 | uid `P1809F7CD0C75ACF3` |
| 时间显示 | 容器时区 **UTC**(看板上是 `timezone=browser`, 会跟这里差 8 小时) |

脚本: `/root/.claude/skills/grafana-pre/scripts/grafana_pre.py`

## 命令

```bash
G=/root/.claude/skills/grafana-pre/scripts/grafana_pre.py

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

**想省事就直接 `panel <id>`** —— 它自动从看板里取查询、替换变量、跑出来。
排查具体币对时务必 `--set symbol_any=<SYMBOL>`(或 `symbol=`), 否则会聚合全部
币对, 慢且看不出是哪个币对的问题。

`panel` 对 `timeseries` / `stat` / `table` 三种面板都能跑, 但**统一按时间序列输出** ——
看板的 table 面板(46/73/81/91/93)在界面上是表格, 这里出来是"每个 series 一段数值"。
只要当前值就用 `q '<promql>'`。

## 三个必须知道的坑

### 1. 面板 100 的 upstream 段会显示夸张的负值 —— 那是 rate() 算错, 不是真数据

面板 100「行情驱动全链路延迟分解 · 各段平均」用的是:

```promql
sum(rate(..._sum[1m])) / sum(rate(..._count[1m]))
```

`cpp_mm_spot_quote_chain_seconds_sum` 是 counter, 但 upstream 段**会记负值**
(行情停更时 marketdata 做保活重放, 把 `ts` 写成本地当前时刻、`local_ts` 冻住),
这让 counter **下降**。Prometheus 的 `rate()` 假设 counter 单调递增, 看到下降就
当成"进程重启导致重置"并做补偿, 结果被放大几百倍。

**判据**: `resets(cpp_mm_spot_quote_chain_seconds_sum{segment="upstream"}[1h]) > 0`
就是中了。实测预发 1 小时内有 173 次假重置。

**取真值改用 `delta()` 或累计口径**:

```bash
# 真值(近期)
python3 $G q 'sum(delta(cpp_mm_spot_quote_chain_seconds_sum{segment="upstream"}[30m])) / sum(delta(cpp_mm_spot_quote_chain_seconds_count{segment="upstream"}[30m]))'
# 真值(自进程启动累计)
python3 $G q 'sum(cpp_mm_spot_quote_chain_seconds_sum{segment="upstream"}) / sum(cpp_mm_spot_quote_chain_seconds_count{segment="upstream"})'
```

同一个币对, `rate()` 口径能显示 -12000 秒, `delta()` 口径只有 -16 秒。
只有 upstream 段会这样(其他 4 段无负值), 只有 upstream 真值为负的币对会中招。
`histogram_quantile` 面板(101)不受影响 —— bucket 每次 observe 都 +1, 不会下降。

### 2. `field` 标签与 Redis 字段是交叉的

spot 读两条行情流, 指标 label 与 Redis field **正好相反**:

| 指标 label | 实际 Redis field | 角色 |
|---|---|---|
| `field="inner"` | `self` | **主行情**, Normal 模式报价用 |
| `field="self"` | `inner` | 备用行情, 仅 emergency 兜底用 |

(`external_price_field="self"` 是主行情, 但 `readQuote` 传的 metricField 是 `"inner"`。)

### 3. symbol 变量的 All 在面板里是"不加载"

看板的 `symbol` 变量 `allValue = __select_symbol_to_load__` —— 界面上选 All 时
业务面板**不出数**(避免全币对查询拖垮 Grafana)。脚本把它替换成 `.*`(真·全部),
所以命令行下 All 也会出数, 只是量大。排查具体问题优先指定币对。

## 排查套路

```bash
# 先看整体: 哪些进程在跑、谁的模式不对
python3 $G q 'count by (pod) (cpp_mm_spot_tick_total)'
python3 $G q 'count by (mode) (cpp_mm_spot_mode_total)'

# 行情链路: 上游延迟(面板 87 口径, Gauge 相减, 不受坑 1 影响)
python3 $G panel 87 --from now-30m --step 60s

# 链路分解: 记住 upstream 段要用 delta() 复核
python3 $G panel 100 --from now-30m --step 60s --set symbol_any=QNTB-USDT

# 看某个指标有哪些值
python3 $G q 'count by (symbol) (cpp_mm_spot_quote_chain_seconds_count)'
```

配合 `spot-es-log` skill 用: Grafana 看**现象**, Kibana 查**原因**。

## 维护

改脚本后跑一下单元测试(纯函数, 不碰网络):

```bash
cd /root/.claude/skills/grafana-pre/scripts && python3 -m unittest test_grafana_pre -v
```

覆盖变量替换(含 `$symbol` / `$symbol_any` 的前缀陷阱)、时间解析、步长解析、输出格式化。
HTTP 那一层没有 mock 测试 —— 靠上面那些命令实跑验收。
