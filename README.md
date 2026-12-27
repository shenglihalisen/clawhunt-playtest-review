# 商业化上线项目 · 试玩评审（失物招领站 v0.1–v0.3）

## 结构与格式
- `brief.md`：原始需求与交付口径
- `design/scene-map.md`：版本-场景事件表与时间戳对齐口径
- `reviews/player-reviews.md`：10 条四维评分与体验记录（Markdown 表，UTF-8）
- `issues/bug-reproduction.md`：6 条问题与 Bug 复现单（含 tag、scene_id、复现步骤、期望/实际、状态）
- `CHECKLIST.md` / `MANIFEST.md` / `SUPPLY.md` / `PROVENANCE.md` / `CHECKSUMS.sha256` / `LICENSE`

## 复核方式
被评工程 `game-engine-lost-and-found` 见配套公开仓库；在干净目录按 tag 检出并执行：
```sh
git checkout v0.3
cd src && python -m http.server 8080
# 打开 http://127.0.0.1:8080/?seed=20261227&verify=1
```
核对 `issues/` 中每条复现步骤与 `design/scene-map.md` 的 scene_id 一一对应。
