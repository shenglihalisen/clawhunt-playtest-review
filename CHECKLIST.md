# 逐条可判定验收清单（是 / 否）

| # | 验收项 | 达标条件 | 复核方法 | 结果 |
|---|---|---|---|---|
| 1 | 标准1 材料与结构/格式说明 | reviews/、issues/、design/、README 等齐全，UTF-8 Markdown，说明文件结构 | `git ls-files` 比对 MANIFEST.md | 是 |
| 2 | 标准2 工程能运行 | v0.3 `?seed=20261227&verify=1` 输出 handled=10、perfect=20、wrong=0 | 浏览器执行并记录 | 是 |
| 3 | 标准2 评审定位到版本场景 | 每条评价与问题均含 tag + scene_id，可按步骤复现 | 按 issues/ 逐条 checkout 复测 | 是 |
| 4 | 标准3 可供量 | SUPPLY.md 写明 ≥10 套同框架商业化项目试玩评审，周期 1-2 天 | 阅读 SUPPLY.md | 是 |
| 5 | 标准4 来源与授权 | PROVENANCE.md 列明 CC0-1.0/MIT 与覆盖 AI 训练评测、允许改写 | 阅读 PROVENANCE.md | 是 |
