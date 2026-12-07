# Astrolabe 星图 — Agent 使用指引

## 先读这个

**[docs/SCOPE.md](docs/SCOPE.md)** —— 星图只做「元数据可信度」。任何与你直觉冲突的功能，先看范围文档。

## 星图是什么

回答一个问题：**这条元数据可信吗？**

- 输入：元数据（集合 / 文档 / 属性 / 关系）
- 输出：`trust_score` + 五维分解 + flags + 可读理由
- 闭环：AI 推断 → 阈值决策 → 人工审核 → 审计留痕

## 你要怎么用

### 1. 评估信任

```
GET  /api/v1/trust/{item_id}
POST /api/v1/trust/batch   {"item_ids": ["a","b"]}
MCP: xingtu_evaluate_trust / xingtu_batch_evaluate_trust
```

### 2. 看审计与事件

```
GET /api/v1/system/events
MCP: xingtu_get_events
```

### 3. 查元数据

```
GET /api/v1/collections, /api/v1/documents
MCP: xingtu_list_collections / xingtu_get_document
```

### 4. 写入元数据

写入必须带来源（human / ai / imported），系统会据此计算 `source_authority`。

```
POST /api/v1/documents
MCP: xingtu_add_documents
```

## 工程约束（重要）

1. **不加新表**——能用 Collection / Document / Relation 表达的，不要新建概念。
2. **不做向量库**——检索是支撑能力，不是产品定位；向量召回归记忆系统。
3. **事件不可变**——`meta_events` 只追加，不修改；变更与审计同事务。
4. **信任分必须可解释**——新增维度要能回答“它提升了哪个信号”，并写进 `reasoning`。
5. **租户隔离**——所有查询必须带 `tenant_id`，不允许跨租户读。

## 不要做

- 不要把星图做成通用 RAG / 多模态平台
- 不要做 Matrix 导航、世界模型、任务编排
- 不要在 `docs/` 里恢复已归档的越界设计（见 `docs/_archive/`）
- 不要直接改 `trust_score` 的权重而不写测试与理由

## 调试

```bash
# 单条信任评估
curl -s localhost:8000/api/v1/trust/<item_id> | jq

# 批量
curl -s -X POST localhost:8000/api/v1/trust/batch \
  -H 'content-type: application/json' -d '{"item_ids":["a","b"]}' | jq

# 统计
curl -s localhost:8000/api/v1/system/stats | jq
```

## 提交流程

- 一次一个 PR，不堆特性
- 文档与代码同 PR（README / SCOPE / SCHEMA 不能漂移）
- 新增信任信号必须补测试
- 合并前跑 `pytest`（CI 恢复后由 CI 保证）
