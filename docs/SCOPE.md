# 范围与边界（Scope）

> 状态：2026-12-07 定稿。**这份文档优先于其它文档**——与它冲突的旧文档一律以本文为准。

## 一句话定位

**星图 = 元数据可信度层。** 只回答一个问题：

> 这条元数据，可信吗？

它不回答"数据在哪"（那是玄武），也不回答"怎么召回"（那是记忆系统），更不负责"任务怎么执行"（那是 Matrix）。

## 范围内（In scope）

| 能力 | 说明 |
|---|---|
| 元数据建模 | `meta_objects` / `meta_properties` / `meta_relations` |
| 信任信号 | 来源（provenance）、新鲜度（freshness）、AI 置信度（confidence）、人工确认（human_confirmed） |
| 信任评分 | `trust_score` 的计算、阈值、等级、可解释分解 |
| AI 决策闭环 | `ai_decisions` 记录 + 按置信度自动应用/入队 |
| 人工审核 | `review_queue`：确认 / 拒绝 / 修正，带审计 |
| 审计轨迹 | `meta_events`：与变更同事务写入，不可变 |
| 访问层 | REST + MCP 两套 1:1 接口 |
| 多租户 | `tenant_id` 隔离；`area_key` / `jwt` / `matrix_hmac` 认证 |

## 范围外（Out of scope）

| 能力 | 归属 |
|---|---|
| 文档全文存储、Blob | 玄武 |
| 大规模向量召回、记忆 | 记忆系统 |
| 世界模型 / 意图 / 差分 / 导航 | world-model |
| 任务编排、契约、门控 | Matrix / shell |
| 证据账本（产物存证） | box-model |
| Matrix 操作地图、Cell/行技 | 归档（见 `docs/_archive/`） |

## 与其它系统的边界

```
数据基础设施 ──schema/quality 事件──▶ 星图（元数据 + 信任）
                                      │  trust_score / reviewed metadata
                                      ▼
                                 Agent / 决策系统
```

| 系统 | 它管什么 | 星图怎么配合 |
|---|---|---|
| 玄武 | 数据本体与全文 | 星图只存指向与元数据，不复制正文 |
| 记忆系统 | 语义召回 | 星图不承担通用 RAG |
| world-model | 系统结构/意图/缺口 | 需要时用 `cross_ref` 关联，不互相建模 |
| box-model | 证据与产物 | 星图的 `meta_events` 只覆盖元数据变更 |
| Matrix | 执行治理 | 星图作为 Area MCP 挂载，提供信任查询 |

## 非目标（Non-goals）

1. 不做通用向量数据库
2. 不做多模态内容理解平台
3. 不做 Agent 编排或自主执行
4. 不做 Matrix 导航/地图
5. 不追求"大而全"，只追求**信任信号可解释、可校准**

## 演进守则

任何新能力进入范围前，必须回答：

1. 它提升哪一个信任信号（provenance / freshness / confidence / human_confirmed）？
2. 它如何进入 `trust_score` 或审核流程？
3. 它是否让星图变成另一个系统的职责？

答不上来 → 不做。
