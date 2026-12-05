---
name: spot-prod-health-scan
description: 一键体检生产 spot 做市 (KCEX C++): 拉 24h ERROR/WARNING 样本、全局健康指标、交易所错误码、提交守卫与逐单拒单分布, 输出带数据的报告。用户说"扫一下生产"、"看看 cpp spot 有没有啥问题"、"跑个体检"时用。
---

# Spot 生产健康扫描

给 KCEX C++ 现货做市 (prod) 做一轮固定体检, 回答"现在有没有问题"。
Grafana 看现象 (本 skill 的自动判定), Kibana 查原因 (深挖时用 `spot-es-log`)。

## 一条命令

```bash
python3 /root/.claude/skills/spot-prod-health-scan/scripts/scan.py            # 最近 24h
python3 /root/.claude/skills/spot-prod-health-scan/scripts/scan.py --hours 6  # 最近 6h
```

只读。输出 markdown。任何数据源失败会非零退出, 不会输出一份"看起来健康"的空报告。
单测: `cd /root/.claude/skills/spot-prod-health-scan/scripts && python3 -m unittest test_scan -v`。

## 报告怎么读

### 第 1 节: 自动判定 (最重要)

表格里有行 = **活跃币** (`symbol_active=1`) 出现了 5 类硬异常之一:
账本不可信 / 核对超过 2 分钟 / 有认不出的挂单 / 非 normal 模式 / 行情非 ok。
无 = 这几类没有; 有 = 逐条往下查 (见"深挖路径")。

### 第 2 节: 已下线币的残留指标

**不用处理**。`symbol_active=0` 的币, 指标会留在 Prometheus 里直到进程重启。
2026-11-28 实例: `MEMEROBINHOOD-USDT` (账本不可信), `SANC-USDT` (非 normal + 行情非 ok), 两个币都已下线。

### 第 3 节: tick 延迟

P99 < 200ms 正常 (2026-11-28 实测 90ms)。持续 > 500ms、或个别币比全局高一个量级才查。

### 第 4 节: 交易所错误码

| 码 | 含义 | 判定 |
|---|---|---|
| `cancel_too_quick` | 撤单请求"太新"被交易所拒 | **噪音**。每次几万到几十万, 下个 tick 自愈。看量级突变, 不看绝对值 |
| `30072` | 刷量价格不在买一卖一之间 | **噪音**。刷量重试即可 |
| `30004 Insufficient position` | 仓位不足 | **要查**。看第 9 节是哪个币、哪一侧 |
| `30071` | 买卖一数据不足 | 少量是噪音; 持续高要看行情源 |
| `transport` / `read error` | 没收到响应 (超时/断流) | 少量正常; 突增查网络链路或交易所 |
| `700022 Internal Server Error` | 交易所 5xx | 少量正常; 突增问交易所 |
| `4xx` / `30000` / `30016` | 我们的请求有问题 / 币对下线 / 暂停交易 | **要查** |
| `parse` | 响应读不懂 | **要查**。可能是交易所改了格式 |

### 第 5 节: 错误码按 pod

看是否**集中在某一组 pod**。集中 = 该组 pod 的账户/链路问题。
2026-11-28 实例: `30004` 只出现在 `main/far-c-10-12`, 其他 pod 几乎为 0。
注意:**错误码指标没有 symbol 标签**, 归因到币要看第 9 节。

### 第 6 节: 提交守卫

`adds_all_rejected` = 这一轮新单全被交易所拒 → 撤单跳过 → 旧单保留 (ADR-0003 的保护)。
按币看: 集中在 1-2 个币 = 该币问题; 广泛分布 = 系统性问题 (交易所/网络)。
2026-11-28 实测: 24h 685 次, 其中 H-USDT 占绝大部分。

### 第 7/8 节: ERROR / WARNING 事件分布

**不是故障**的常见项:
- `position_stale`: 仓位 20s 未刷新, 用旧值继续。每币约 2 分钟一条, 量很大是常态
- `quote_ts_anomaly`: 行情模块 keepalive replay (行情停更时补发), 已知现象
- `slow_tick` 且 `brush_ms` 占大头: 刷量拖慢
- `cancel_add_cancel_failed`: 撤单被拒 (cancel_too_quick 的日志形态)
- `http_io_error` (read error): 下单请求中断, 不重试, 下个 tick 补。每小时几十条以内可接受
- `refill_order_skip`: 补单被跳过, 正常路径

### 第 9 节: 逐单拒单原因

**把交易所原话归因到币的唯一直接证据** (错误码指标没有 symbol 标签)。
看到 `Insufficient position` 时, 结合第 5 节的 pod 集中度和 tick 日志确认是哪一侧的单。

## 深挖路径

0. **先核对版本**: 报告第一行的镜像 tag。不同版本日志/tick 格式不同, 别照旧模板读。
1. 某币的完整上下文 (tick done / decision / 拒单):
   ```bash
   S=/root/.claude/skills/spot-es-log/scripts/query_logs.sh
   $S --site prod --group all --from now-1h --msg "cancel_add_order_rejected" --size 50 --desc
   $S --site prod --group all --from now-1h --msg "tag=H-USDT" --size 100 --desc
   ```
2. 指标随时间怎么变:
   ```bash
   G=/root/.claude/skills/grafana-prod/scripts/grafana_prod.py
   python3 $G qr '<promql>' --from now-24h --step 1h
   ```
3. 按 pod / step / side 拆:
   ```bash
   python3 $G q 'sum by (pod, step, side)(cpp_mm_spot_book_quote_used{symbol="X-USDT"})'
   ```

## 判据背后的坑 (全部实际踩过)

1. **已下线币的指标是残留**: 所有异常必须 join `symbol_active=1`。不 join 会把 SANC / MEMEROBINHOOD 报成故障。
2. **`feed_status` 不能查 `==0`**: 它是"状态迁移才写"的 gauge —— 旧状态清 0, 当前状态置 1。查 `{status!="ok"} == 1`。查 `==0` 会把已恢复的币误报成断流 (2026-11-28: 误报 9 个, 实际 0 个)。
3. **错误码指标没有 symbol 标签**: 用第 5 节的 pod 集中度 + 第 9 节的逐单日志联合归因。
4. **日志条数 != 事件次数**: ERROR 正文有 "compressed due to alert rate limit" (2/min), WARNING 正文有 "compressed N warnings"。真实触发次数看 Prometheus (`cpp_mm_spot_submit_guard_total`)。
5. **生产版本会变**: 2026-11-28 生产是 `v2.0.47-2a0d04c` (新 tick 格式), 不是 skill 文档里的 v2.0.44 (旧格式)。每次以报告第一行为准。
6. **`step4` 档位 0.80 是全局普遍现象** (2026-11-28: 457 个币都是), 不是异常。
7. **ES 里 `total=0` 先怀疑查询姿势**: site / group / 时间窗 / 数据是否过期 (生产保留约 4 天)。
8. **生产 Grafana 地址是 `https://gra.market.kcexprd.com`** (旧的 `market-gra.kcexprd.com` 已无 DNS)。生产排查只有日志和 Grafana 两条路, vito 机器对生产无效。

## 输出报告给用户

按这个顺序, 前面放结论:
1. 一句话结论 (健康 / 有 N 个问题)
2. 问题清单, 每条带: 现象 → 数据证据 → 影响 → 建议
3. 噪音部分粗略提一句 (不代表没看)
4. 没做到 / 无法确认的部分 (诚实列出, 不藏)
5. 大白话总结 (不说代码)
