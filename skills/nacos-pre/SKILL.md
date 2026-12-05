---
name: nacos-pre
description: 查询 KCEX 预发 Nacos 配置中心(nacos.market.kcexpre.com): 默认命名空间 mk-pre(pre, 以后默认都查它; mk-test 很少用), 列配置、读某条配置内容、看历史版本。默认只读; 只有用户在当前会话明确要求修改/发布配置时才允许走受控 update 路径(先 dry-run 出 diff, 再加 --confirm 发布)。用于查 spot/swap/marketdata 的预发配置(如 mold_spot_cpp, mold_spot_cpp_usdc, marketdata_spot)及相关 Nacos 数据。
---

# Nacos Pre (默认只读)

查 KCEX **预发** Nacos 配置中心。脚本:

```
/root/.claude/skills/nacos-pre/scripts/nacos_pre.py
```

**默认只读。** 脚本里唯一的写路径是 `update`, 它本身也是受控的:
不加 `--confirm` 时只打印 diff(dry run), 不会发 POST。此外, 按本 skill 的
规则, 只有当**用户在当前会话里明确要求**更新/修改/发布某条配置时, 才允许
执行 `update --confirm`; 任何含糊的情况都只读, 不确定就先问。

## 环境速查

| 项 | 值 |
|---|---|
| 控制台 | `https://nacos.market.kcexpre.com/nacos/` (UI 链接见下) |
| API 基址 | `https://nacos.market.kcexpre.com/nacos` (v1 REST, 直连可达, 不用代理) |
| 版本 | Nacos 2.2.1, standalone |
| 账号 | `nacos` / `nacos` (globalAdmin, 已硬编码在脚本里) |
| 命名空间 | **默认 `mk-pre` (pre env, 19 条; 以后默认都读它, mk-test 很少用)** / `mk-test` (test env, 13 条) / `public` (空) |
| 登录 | 每次运行自动登录, token TTL 5 小时, 不落盘 |
| 历史版本 | **这台服务器上历史 API 全空**(实测多条配置 totalCount=0), 可能未开启; 别承诺能看/回滚历史 |

UI(用户给过的链接):

```
https://nacos.market.kcexpre.com/nacos/#/configurationManagement?dataId=&group=&appName=&namespace=&pageSize=&pageNo=
```

`mk-pre` 里 19 条配置(全部在 `DEFAULT_GROUP`):

| 分组 | dataId |
|---|---|
| spot 做市 | `mold_spot_cpp`, `mold_spot_cpp_usdc` |
| swap 做市 | `mold-swap-cpp`, `mold-swap` |
| 行情 | `marketdata`, `marketdata_spot`, `marketdata_swap`, `marketdata_usdc_spot`, `marketdata_usdc_swap`, `market-stream-server-golang` |
| 基础 | `common`, `cpp_db_config`, `configuration_map`, `price-trade` |
| 其他 | `admin-web`, `web-socket-dashboard`, `mm-toolbox-config`, `kcex-market-spot-pnl`, `future-alpha-hedge` |

## market 行情配置速查 (2026-12-03 实测)

market 进程用 `MARKET_TYPE` 环境变量选 dataId(Tiangong 部署配置里的环境变量, 不是 Nacos):

| Tiangong 应用 | job | MARKET_TYPE | Nacos dataId | 订阅表 |
|---|---|---|---|---|
| `kcex-market-marketdata-spot` | 22 | `spot` | `marketdata_spot` | `quant.spot_symbol_configs` |
| `kcex-market-marketdata-swap` | 23 | `swap` | `marketdata_swap` | `quant.symbol_configs` |
| `kcex-market-marketdata-usdc-spot` | 235 | `usdc-spot` | `marketdata_usdc_spot` | `quant.spot_symbol_configs_usdc` |
| `kcex-market-marketdata-usdc-swap` | 236 | `usdc-swap` | `marketdata_usdc_swap` | `quant.symbol_configs_usdc` |

**预发现状 (2026-12-03):**

- 四个应用都**只有 `a-1-1` / `d-1-1` 两个 pod 在跑**; b/c 单元在部署配置里定义了但没起
  (spot 的 c 组是 12 分片, swap 的 c 组是 **14** 分片, 和 spot 不一样)。
- 2026-12-03: marketdata-spot 与 maker-spot main/far 的 **d-1-1** 已发到
  `vito/support_redis_stream` 分支 (market 577c1f1 / spot f07ab32); `marketdata_spot`
  已加 `select id` + `Redis.Stream`; 其余单元仍是旧镜像 v2.0.3.3-964f102 (无 stream 功能)。
- **注意**: 老镜像的 JSON 解析不容忍未知字段, 配置里出现 `Stream` 后, 还跑旧镜像的
  单元一旦重启会解析失败; 加字段前先把对应应用换成支持 Stream 的镜像。

**Redis Stream 旁路需要的配置** (market 仓库 `vito/support_redis_stream` 分支, 详见 `/kcex/market`):

1. `SubscriptionSQL.Spot.Query` (spot 进程) / `Swap.Query` (swap 进程) 必须带 `id` 列:

   ```
   "Query": "select id, symbol, routers, `group` from quant.spot_symbol_configs {WHERE}"
   ```

   缺 `id` 时 market 日志会报 `stream_routing_empty`, 一个币都路由不出去。

2. 顶层 `Redis` 里加 `Stream`:

   ```json
   "Stream": {
     "Enabled": true,
     "Key": "",
     "MaxLen": 100000,
     "Shards": { "A_CPP": 1, "B_CPP": 6, "C_CPP": 12, "D_CPP": 1 }
   }
   ```

   - `Shards` 的 count 必须等于 spot 做市**同一组** `DEPLOY_PROCESS` 的 count;
     预发/生产的 **swap C 组是 14**, 改 swap 配置时写 `"C_CPP": 14`。
   - key 形如 `kcex:md:<spot|usdc_spot|swap|usdc_swap>:<group>-<id % count>-<count>`;
     USDC 由 dataId 里的 `usdc` 自动分到单独的 scope。
   - `Key` 留空走按币分片; 显式 Key 只用于本地调试。
   - 灰度期保持 `Redis.Enabled=true` 双写, 不要先关 KV。

3. spot 侧**默认开启, 没有开关**: 进程启动时只要能从 `DEPLOY_PROCESS` 推导出
   分片 key 就消费 stream (行情快照未命中回退 KV), 推导不出来时降级为纯 KV 轮询。
   不需要给 Tiangong 部署配置加任何环境变量。

## 命令

```bash
N=/root/.claude/skills/nacos-pre/scripts/nacos_pre.py

python3 $N namespaces                     # 列命名空间及配置条数
python3 $N ls                             # 列 mk-pre 全部配置(dataId/group/type, 不显示内容)
python3 $N ls --data-id 'mold_spot*'      # 按 dataId 通配过滤
python3 $N ls --namespace mk-test         # 看另一个命名空间
python3 $N get mold_spot_cpp              # 打印某条配置全文
python3 $N history mold_spot_cpp          # 列历史版本(这台服务器上通常为空)
```

**更新(受控, 默认 dry run):**

```bash
python3 $N update mold_spot_cpp --file /tmp/new.yaml             # 只打印 diff, 不发请求
python3 $N update mold_spot_cpp --file /tmp/new.yaml --confirm   # 真的发布
```

- `--type auto`(默认)沿用该配置当前的 type(`yaml`/`json`/...), 也可 `-t json` 显式指定。
- 内容与现有配置**完全相同**时拒绝发布(`no change`);
- 空文件拒绝发布;
- 不存在的 dataId 会当作新建, 建议新建前先确认清楚命名空间和 group。

## 注意事项

1. **配置里是明文密钥。** 预发配置含 MySQL / ClickHouse / Kafka 等明文口令。
   `ls` 刻意只列名字不显示内容; `get` 会打印全文并在 stderr 打警告。
   不要把配置内容贴到外部系统, 也不要在回答里大段引用。
2. **历史版本不可依赖。** 这台服务器 `history` 接口实测全空(common /
   mold_spot_cpp / marketdata_spot 均 totalCount=0), 发布后没法通过它回滚;
   改配置前若需要留底, 先用 `get > 文件` 备份。
3. 命名空间在 API 里是 `tenant` 参数; `public` 命名空间的 tenant 为空串,
   脚本里用 `--namespace public` 会被当成字面量, 需要公共空间时直接调 API
   或改脚本(`--namespace ''`)。
4. 密码错返回 403, 配置不存在返回 404(脚本已转成可读错误)。
5. 脚本无任何第三方依赖(纯标准库), 与 grafana-pre / grafana-prod 是独立实现,
   不共享模块。

## 测试

改完脚本必须跑单元测试(本地假 Nacos 服务器, 不碰真实环境):

```bash
cd /root/.claude/skills/nacos-pre/scripts && python3 -m unittest test_nacos_pre -v
```

9 个用例覆盖: 命名空间/列表/读配置/404/history 的读路径, 以及写路径的
安全边界(dry-run 不发 POST、`--confirm` 恰好发一次且表单字段正确、
内容相同不发、空文件拒绝)。真实环境的只读冒烟:

```bash
python3 $N namespaces && python3 $N ls --data-id 'mold_spot*'
```

真实环境**从不**跑 `update --confirm` 测试; 写路径只用假服务器验证。
