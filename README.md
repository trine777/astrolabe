# Astrolabe 星图

> **元数据可信度层** · Metadata trust layer
>
> *过去可信，当下清晰。*

星图不存数据，也不做召回。它只回答一个问题：

> **这条元数据，可信吗？**

给每个元数据对象打一个**可解释的信任分**，说清它是谁说的、多久没更新、AI 有多确信、人有没有确认过、有没有审计轨迹。Agent 和决策系统据此决定：能不能用、要不要先问人。

---

## 信任模型

`trust_score` 由五个维度加权（见 `src/xingtu/__init__.py`）：

| 维度 | 权重 | 信号 |
|---|---|---|
| 来源权威性 `source_authority` | 25% | human / ai / imported，来源可信度 |
| 新鲜度 `freshness` | 20% | 距今天数，>180 天标记 `stale` |
| 交叉引用 `cross_reference` | 20% | 关系密度；AI 推断关系打五折 |
| 人工确认 `confirmation` | 20% | 是否有 `confirmed` 事件 |
| 审计覆盖 `audit_coverage` | 15% | 审计事件数量 |

输出：

```json
{
  "item_id": "doc_123",
  "trust_score": 0.82,
  "confidence": 0.8,
  "flags": ["stale", "unconfirmed"],
  "dimensions": {"source_authority": 0.9, "freshness": 0.6, ...},
  "reasoning": "human 来源; 数据 120 天前创建; 3 条关系 (人工 2, AI 1); 未人工确认; 4 条审计事件"
}
```

- `confidence` = 有多少维度有真实证据（不是默认中立值）——**低置信要显式告诉调用方**
- `flags` 是机器可判断的异常：`stale` / `isolated` / `unconfirmed` / `no_audit_trail`

### AI 决策的渐进信任

```
AI 推断元数据 → 置信度 ≥ 0.85 → 自动应用 + 记录
              → 0.50–0.85   → 应用 + 入人工审核队列
              → < 0.50      → 只入队，不应用
```

---

## 快速开始

```bash
pip install -e ".[api,mcp]"

# HTTP
uvicorn xingtu_api.main:app --port 8000
curl http://127.0.0.1:8000/api/v1/trust/<item_id>

# MCP（Claude / Codex / Matrix Area 挂载）
python -m xingtu_mcp.server
```

MCP 客户端配置：

```json
{
  "mcpServers": {
    "astrolabe": {
      "command": "python",
      "args": ["-m", "xingtu_mcp.server"],
      "env": { "XINGTU_DB_PATH": "~/.xingtu/data" }
    }
  }
}
```

Docker（本地唯一支持方式）：

```bash
cp .env.example .env
docker compose up -d
```

---

## 架构

```
数据基础设施（lake / warehouse / pipeline）
        │  schema 变更、质量信号
        ▼
星图（本仓库）
  ├─ 元数据存储（LanceDB）
  ├─ 信任引擎（5 维评分 + flags）
  ├─ AI 决策日志 + 人工审核队列
  └─ 审计轨迹（meta_events，与变更同事务）
        │  trust_score / reviewed metadata
        ▼
Agent / 决策系统
```

访问层：**REST 与 MCP 1:1 映射**，两种客户端同一套语义。

代表性接口：

| 类型 | 接口 |
|---|---|
| 信任 | `GET /api/v1/trust/{item_id}`、`POST /api/v1/trust/batch` |
| 元数据 | `GET/POST /api/v1/collections`、`/documents` |
| 审计 | `GET /api/v1/system/events` |
| MCP | `xingtu_evaluate_trust` / `xingtu_batch_evaluate_trust` |

---

## 范围

**只做元数据可信度。** 文档全文归玄武、向量召回归记忆系统、世界模型归 wm、编排归 Matrix。完整边界见 **[docs/SCOPE.md](docs/SCOPE.md)**。

范围外的旧设计（Matrix 地图、语义探索协议、Cell/行技、向量重嵌）已归档到 `docs/_archive/`，不再维护。

## 状态

Alpha。**正在进行“切回信任层”的改造**，计划见 [docs/REFACTOR_PLAN.md](docs/REFACTOR_PLAN.md)：删掉 Universe/Matrix-map 等越界模块，收敛 API 与 schema，补 CI。

## 文档

见 [docs/README.md](docs/README.md)。

## License

MIT
