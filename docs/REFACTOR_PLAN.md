# 改造计划（切回信任层）

> 文档先行已完成（2026-12-07）。本文件是代码改造的执行清单。
> 原则：**先删越界，再收敛接口，最后补工程化**。

## 目标状态

```
src/xingtu/
  store.py        保留（元数据 + 事件）
  models.py       保留（Collection/Document/Relation/Event/TrustVerdict）
  __init__.py     保留（服务 + 信任评分）
  ingest.py       保留为支撑（仅 CSV/Excel → 元数据）
  search.py       保留为支撑（不在主路径）
  metrics.py      保留（支撑）
  universe.py     ❌ 移除
  delta.py        ❌ 移除
  intent.py       ❌ 移除
  matrix_map.py   ❌ 移除
  events.py       保留（审计事件）
  scheduler.py    移除或降级为内部工具（待定）
```

- `cells/`、`xingji/`、`scripts/import_matrix_map.py`、`scripts/import_xingtu_map.py`：移除
- `docs/_archive/`：保留（只读）
- Swift（`Sources/`）：暂保留为 macOS 审核客户端；若 Python 审核 API 完成，再评估是否只读化

## 步骤

### Step 1 — 代码移除（1 天）
1. 删 `universe.py` / `delta.py` / `intent.py` / `matrix_map.py`
2. 删 `cells/`、`xingji/`、两个 map 导入脚本
3. 清理 `XingTuService` 里 universe/matrix_map 的装配
4. `pytest` 全绿（先修受影响的测试）

### Step 2 — 接口收敛（1–2 天）
1. MCP 工具从 55 收敛到信任相关子集（目标 ≤20）：
   - 元数据：collection/document/relation 的 CRUD
   - 信任：evaluate / batch / explain
   - 审核：queue / confirm / reject
   - 系统：stats / events
2. 删除 map_* / intent_* / goal_* / delta_* / memory_* 工具
3. REST 同步删除 `matrix_map` 路由
4. 更新 `docs/API.md` / `docs/MCP_SERVER.md`

### Step 3 — 信任闭环补齐（2–3 天）
1. Python 侧新增 `review_queue` 与 `ai_decisions`（对齐 Swift schema）
2. `GET /api/v1/review/queue`、`POST /api/v1/review/{id}/confirm|reject`
3. 确认/拒绝写 `meta_events`
4. 阈值配置化（租户/集合）

### Step 4 — 工程化（1 天）
1. 加 GitHub Actions：`pytest`（Python 3.11）+ `ruff` + `docker build`
2. 加 lockfile（`uv.lock` 或 `requirements.lock`）
3. Docker 内跑测试的入口（`make test-docker`）
4. 删除 Fly 相关（统一本地 Compose）

### Step 5 — 数据迁移
1. 现有实例里的 universe/goal/delta 数据：导出到 `_archive` 后删除表
2. `matrix_map` 数据：删除（已归档为文档）
3. 迁移脚本 + 回滚说明

## 验收

- `pytest` + `ruff` + `docker build` 全绿
- MCP 工具 ≤20，且都能在 SCOPE 里找到归属
- `docs/` 无死链，README/SCOPE/ARCHITECTURE 一致
- 一条元数据可完整走通：写入 → 信任评分 → 低置信入队 → 人工确认 → 信任分变化 → 审计可查
