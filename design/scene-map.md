# 版本-场景事件表与对齐口径

被评工程：`game-engine-lost-and-found`（原创 HTML5 单机游戏「失物招领站」），tag `v0.1` / `v0.2` / `v0.3`。

| scene_id | 含义 | 触发函数 / 事件 | 记录字段 |
|---|---|---|---|
| `S01_RECEIVE` | 传送带出现待登记失物 | `reset()` / `chooseClaim()` 推进 | `{id, item.name, place, time}` |
| `S02_SORT` | 选择 4 类之一 | `chooseCategory()` | `{scene, id, result}` |
| `S03_MATCH` | 选择认领单 | `chooseClaim()` | `{scene, id, result}` |
| `S04_SETTLE` | 归还结算 / 自动验收 | `runVerify()` | `{handled, perfect, wrong, accuracy_pct, score}` |

## 版本事件表
| tag | 覆盖场景 | 提交说明 |
|---|---|---|
| `v0.1` | S01_RECEIVE, S02_SORT | `v0.1 prototype: S01_RECEIVE S02_SORT` |
| `v0.2` | S01–S04 | `v0.2 core gameplay: S03_MATCH S04_SETTLE` |
| `v0.3` | S01–S04 + `?verify=1` | `v0.3 release polish: S01-S04 verify mode` |

对齐口径：每条评审与 Bug 复现记录携带 `tag` + `scene_id` + `step_index` + 相对时间（从页面加载起秒数）+ 截图文件名；`?seed=20261227&verify=1` 为确定性基线，事件顺序与 `state.events` 完全一致。
