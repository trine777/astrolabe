# 架构（信任层）

> 范围见 [SCOPE.md](SCOPE.md)。本文只描述「元数据可信度」的实现结构。

## 组件

```
src/xingtu/
  store.py        元数据存储（LanceDB）：collection / document / relation / event
  models.py       对象模型（含 tenant_id）
  metrics.py      指标定义与计算（支撑）
  ingest.py       导入（支撑：把 CSV/Excel 变成元数据）
  search.py       检索（支撑）
  config.py       配置
  __init__.py     XingTuService + trust 评分（核心）

src/xingtu_api/
  main.py         FastAPI 入口
  routes/         trust / collections / documents / system / metrics …
  middleware/auth.py  area_key / jwt / matrix_hmac / none

src/xingtu_mcp/
  server.py       55 个 MCP 工具（改造后将收敛到信任相关子集）
```

## 数据流

```
写入元数据（human/ai/imported）
   └─▶ meta_events（同事务，append-only）
   └─▶ 信任信号变化（来源/新鲜度/关系/确认/审计）

读取信任
   └─▶ 五维评分 → trust_score + confidence + flags + reasoning
```

## 信任评分

| 维度 | 权重 | 数据来源 |
|---|---|---|
| source_authority | 0.25 | 元数据 source 字段 |
| freshness | 0.20 | created_at / updated_at |
| cross_reference | 0.20 | meta_relations（AI 推断 ×0.5） |
| confirmation | 0.20 | meta_events 里的 confirmed |
| audit_coverage | 0.15 | meta_events 数量 |

`confidence` 独立计算：五维中有真实证据的比例。**低 confidence 必须暴露给调用方**，不能只给一个总分。

## 失败模式（设计上要防的）

| 失败 | 防护 |
|---|---|
| 信任分虚高（全是默认值） | `confidence` 低 + `flags: no_audit_trail` |
| AI 自我确认 | `confirmation` 只认人工 `confirmed` 事件 |
| 陈旧元数据被当真 | `freshness` + `stale` flag |
| 审计缺失 | `audit_coverage` + `no_audit_trail` |
| 跨租户泄漏 | 所有查询强制 `tenant_id` |

## 与其它系统

见 [SCOPE.md](SCOPE.md) 的边界表。星图不调用 wm/box/Matrix；集成由调用方完成。
