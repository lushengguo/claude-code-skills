---
name: grafana-pre-update
description: 把仓库里的 dev/grafana/spot_maker_dashboard.json 覆盖到预发 Grafana 的「cpp spot maker监控」看板。改完面板 JSON 后用它同步，省去手动导入导出。只做这一件事，不碰别的看板、不做其他写操作。
---

# Grafana Pre Update (只做一件事)

把**仓库里的面板 JSON** 推到预发 Grafana 上, 覆盖 `Home > Dashboards > market > cpp spot maker监控`。

**这是本项目唯一一个有写权限的 skill。** 边界卡死在两处常量上:

| 读 | 只读这一个文件 | `dev/grafana/spot_maker_dashboard.json` |
|---|---|---|
| 写 | 只写这一个看板 | uid `kmm-spot-prom-health` |

脚本里**没有任何参数**能改这两个位置。没有删除、没有新建、不碰数据源 / 告警 / 用户,
不做别的小动作。要改别的看板请走 Grafana 界面。

与只读的 [[grafana-pre]] 是两件事: 那个查数据, 这个推配置。

## 命令

```bash
U=/root/.claude/skills/grafana-pre-update/scripts/grafana_pre_update.py

python3 $U check                 # 只读: 对比本地与远端, 列出会增删改哪些面板
python3 $U apply --dry-run       # 只打印会提交什么, 不发保存请求
python3 $U apply                 # 覆盖(先自动打印一遍差异)
python3 $U apply --force         # 两边一致时也强推一遍
python3 $U apply --message "..." # 写进 Grafana 版本历史的一句话
```

**习惯用法是先 `check` 看清要改什么, 再 `apply`。** `apply` 自己也会先打一遍差异。

## 它做的事

`POST /api/dashboards/db`, payload 只有四项:

```json
{
  "dashboard":  <本地 JSON 原样>,
  "folderUid":  <从远端 meta 读, 保持看板现在所在的目录>,
  "overwrite":  true,
  "message":    "..."
}
```

`overwrite: true` 是必须的: 仓库那份 JSON 是导出时留下的, 里面的 `version` 跟线上对不上
(2026-09-24 实测: 本地 29, 预发 6)。不带它 Grafana 会因乐观锁拒绝。

## 三个要注意的

**1. 覆盖是破坏性的 —— 界面上改过的东西会没。**
如果有人直接在 Grafana 界面上改了这个看板, `apply` 会把它整个换掉, 且**没有 undo**。
所以: 改面板请改仓库里的 JSON, 别在界面上改; 真要改也记得导回来。
`check` 就是给这件事用的刹车 —— 它会告诉你哪些面板会消失。

**2. Grafana 的 session token 会轮换, 缓存的 cookie 必然过期。**
脚本遇到 401 会自动重登一次, 不用管。登录用的还是 `vito.lo`(硬编码在脚本里)。

**3. 推完不等于面板就有数了。**
新加的指标要**先部署新镜像**才会出现在 `/metrics` 里, 否则推上去的面板画的是空线。
反过来也一样: 面板引用了还没部署的指标, 图上就是"No data", 不是配置错。

## 常见排查

| 现象 | 原因 |
|---|---|
| `本地 JSON 的 uid 是 ..., 期望 ...` | 这个文件不是那份看板 —— 拦住了, 别硬来 |
| `本地 JSON 里没有 panels` | 文件被改坏了, 或导出成了空壳 |
| `保存失败: ... version-mismatch` | `overwrite` 没生效, 检查脚本是不是被改过 |
| `apply` 后浏览器还显示旧的 | Grafana 前端有缓存, 硬刷新一次 |
| `check` 说"完全一致"但界面上不对 | 看的是不同的环境或不同的看板 |

## 维护

改脚本后跑单元测试(纯函数 + 防呆, 不碰网络):

```bash
cd /root/.claude/skills/grafana-pre-update/scripts && python3 -m unittest test_grafana_pre_update -v
```

覆盖两块: `describe_diff`(差异清单说错了会让覆盖变成盲操作) 与 `load_local` 的六条防呆
(uid 不符 / 缺 uid / 空 panels / 文件不存在 / JSON 语法错 / 正常放行)。
真实写路径没有自动化测试 —— 靠 `apply --dry-run` 加人工确认。
