# 产品化路线（元数据可信度）

> 取代 `_archive/PRODUCTIZATION-2026-04.md`。范围以 [SCOPE.md](SCOPE.md) 为准。
> 目标：把「元数据可信度」做成可被 agent/团队依赖的**独立服务**，而不是一个库。

---

## 现状

| 能力 | 状态 |
|---|---|
| 元数据 CRUD（collection/document/relation/event） | ✅ |
| 五维信任评分 + 分解 + flags | ✅ |
| REST（8 组路由）+ MCP（55 工具） | ✅（过宽，待收敛） |
| 多租户 + 三种认证 | ✅ |
| AI 决策日志 / 人工审核队列 | 🟡 仅 Swift 端，Python 缺 API |
| 审计不可变 / 导出 | 🟡 有事件表，无导出与校验 |
| CI / lockfile | ❌ |

---

## Phase 0 — 服务化底座（已完成）

- FastAPI + uvicorn，Docker 单镜像
- `tenant_id` 全模型
- 认证：`area_key` / `jwt` / `matrix_hmac` / `none`
- 验证：`docker compose up` + `/health` 200；三种认证各一条冒烟

## Phase 1 — 信任闭环（核心）

**目标**：一条元数据从「AI 推断」到「人工确认」全程可解释、可回溯。

| 交付 | 说明 |
|---|---|
| 审核队列 API/MCP | `GET /api/v1/review/queue`、`POST /api/v1/review/{id}/confirm|reject` |
| AI 决策记录 | `POST /api/v1/decisions` 记录 confidence/来源/模型 |
| 信任解释 | `GET /api/v1/trust/{id}` 返回五维 + flags + reasoning（已有） |
| 阈值可配置 | 按租户/集合配置 auto-apply 阈值 |
| 事件补全 | confirm/reject/修正写 `meta_events` |

**验收**：
1. 低置信决策默认入队，不自动应用
2. 确认后 `confirmation` 维度与 `trust_score` 同步变化
3. 每次确认/拒绝都有审计事件，可从信任分复现

## Phase 2 — 审计与合规

- 事件不可变（append-only）+ 哈希链（可选）
- 导出：按时间/租户导出审计包
- 保留策略：可配置 TTL
- 校验：`GET /api/v1/system/audit/verify` 检查事件链完整性

**验收**：任意一条元数据可回答「谁在何时改了什么、依据什么」。

## Phase 3 — 集成

| 集成 | 方式 |
|---|---|
| Matrix Area | MCP stdio/HTTP 挂载，信任查询作为 gate 输入 |
| 数据平台 | schema 变更事件 → `POST /api/v1/events` |
| Webhook | 元数据变更/信任跌破阈值时推送 |

**验收**：外部系统不改代码即可消费信任分。

## Phase 4 — 校准与度量

- 人工 override 率、AI 自动应用准确率
- 信任分校准曲线（高分是否真的更可信）
- 漂移告警：某集合信任分整体下滑

**验收**：能回答「我们的信任分准不准」。

---

## 非目标

向量检索、文档全文、世界模型、任务编排、Matrix 地图——都不在本路线内。
