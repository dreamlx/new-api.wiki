# Epic-003: Channel 采购集成（Procurement Integration）

**状态**: 📋 规划中
**创建日期**: 2026-04-07
**优先级**: P1
**关联**: [ADR-003: 采购 Schema](ADR-003-Procurement-Schema) | [Channel 采购 Schema v0.2](Channel-Procurement-Schema)

---

## 📋 Epic 概述

### 业务背景

New API 管理多个上游 channel（采购源），下游平台 LH 需要：
- **对账**：知道每条请求用了哪个 channel、消耗了什么 token、成本多少
- **路由决策**：知道每个 channel 的成本和实时用量，选最优 channel
- **容量规划**：订阅型 channel 不能超卖，需要跟踪窗口内用量

当前 V1/V2 API 和 Log model 缺少支撑这些场景的关键数据。

### 业务价值

- 支撑 LH 毛利计算（卖方收入 - 买方成本）
- 支撑智能路由（成本最优 + 容量感知）
- 支撑分布式请求追溯（LH → New API → 上游 provider）

### 成功指标

- LH 能通过 V2 logs 关联到每条请求的 channel 和细分 token
- LH 能通过 internal API 查询 channel 采购元数据和实时用量
- LH 能通过 source_request_id 追溯自己发出的请求

---

## 🔍 Gap Analysis

### 从 LH 的 3 个核心 User Story 出发

#### US1: 对账（Reconciliation）

```
LH 对账公式：
  成本 = Σ (每条 log 的 token 消耗 × 该 channel 的 procurement 单价)
```

**V2 logs 当前返回的字段 vs 对账需要**：

| 字段 | V2 现状 | 对账是否需要 | 说明 |
|------|---------|------------|------|
| model_name | ✅ 有 | ✅ | |
| prompt_tokens | ✅ 有 | ✅ | |
| completion_tokens | ✅ 有 | ✅ | |
| quota_cost | ✅ 有 | ⚠️ | newapi 内部 quota，不是采购成本 |
| **channel_id** | ❌ 无 | ✅ | **关键缺失** — 没有就无法关联 procurement 单价 |
| **cached_tokens** | ❌ 无 | ✅ | 缓存 token 单价不同（Anthropic 便宜 10x） |
| **reasoning_tokens** | ❌ 无 | ✅ | o-series 推理 token 单价不同 |
| **cache_write_tokens** | ❌ 无 | ✅ | cache write 单价不同 |
| **request_id** | ❌ 无 | ✅ | 请求追溯 |

**核心问题**：没有 `channel_id` 暴露给 LH，procurement schema 就是空中楼阁 — LH 拿到采购单价却不知道每条 log 用的哪个 channel，对账公式无法成立。

#### US2: 路由决策（Routing）

```
路由决策流程：
  1. GET /api/internal/channels/procurement  → 各 channel 的成本和限速
  2. 查用量 → 某 channel 过去 5h 已用多少次？
  3. 对比 rate_limits → 还有容量吗？
  4. 选最优 channel
```

**当前缺口**：
- V2 logs 只能按 platform_id 查，不能按 channel_id 聚合
- admin `/api/log/stat` 可按 channel 过滤，但是 admin 接口，不适合给 LH
- **缺少按 channel + 时间窗口聚合的专用接口**

#### US3: 请求追溯（Traceability）

```
LH → newapi:  X-Source-Request-Id: lh-req-001
newapi → log:  source_request_id = "lh-req-001", channel_id = 3
LH 查 log:    通过 lh-req-001 反查到 channel 3 → procurement cost
```

**当前缺口**：
- Log model 有 `request_id`（newapi 自己生成的），但没有 `source_request_id`（LH 透传的）
- 没有 `trace_id`（分布式追踪）
- `X-Source-Request-Id` / `X-Trace-Id` header 未被捕获和存储

---

## 🎯 改动范围判断

### V1 API — 不动

V1 面向个人用户管理，LH 对账走 V2 或 internal API。V1 的职责是用户+Token 额度管理，和 procurement 无关。

### V2 API — 需要扩展 logs 返回字段

V2 是 LH 查消费流水的主入口，必须能返回对账所需的细粒度数据。

### Log Model — 需要加字段

支撑 LH 请求追溯。

### Middleware — 需要捕获 header

将 LH 透传的追溯 ID 存入 log。

### Internal API — 新建

采购元数据查询 + 用量聚合，这两个不属于 V1/V2 的职责范围。

---

## 📊 Phase 拆分

### Phase 1: Log Model 扩展 + Header 捕获

**工作量**: 2 人天

为后续所有 Phase 打基础 — 数据先采集到位。

| Story | 说明 | 状态 |
|-------|------|------|
| 1.1 Log model 加 `source_request_id` | varchar(128), indexed, nullable | ⬜ |
| 1.2 Log model 加 `trace_id` | varchar(128), indexed, nullable | ⬜ |
| 1.3 Middleware 捕获 `X-Source-Request-Id` header | 写入 context → RecordConsumeLog | ⬜ |
| 1.4 Middleware 捕获 `X-Trace-Id` header | 写入 context → RecordConsumeLog | ⬜ |
| 1.5 数据库迁移脚本 | 3 数据库兼容（SQLite/MySQL/PostgreSQL） | ⬜ |

**迁移 SQL 示意**：
```sql
ALTER TABLE logs ADD COLUMN source_request_id VARCHAR(128) DEFAULT '';
ALTER TABLE logs ADD COLUMN trace_id VARCHAR(128) DEFAULT '';
CREATE INDEX idx_logs_source_request_id ON logs(source_request_id);
CREATE INDEX idx_logs_trace_id ON logs(trace_id);
```

---

### Phase 2: V2 API Logs 扩展

**工作量**: 2 人天

V2 logs 是 LH 对账的主入口，扩展返回字段。

| Story | 说明 | 状态 |
|-------|------|------|
| 2.1 V2 logs 返回 `channel_id` | 从 Log.ChannelId 映射 | ⬜ |
| 2.2 V2 logs 返回 `request_id` | newapi 生成的请求 ID | ⬜ |
| 2.3 V2 logs 返回 `source_request_id` | LH 透传的请求 ID | ⬜ |
| 2.4 V2 logs 返回细分 token | `cached_tokens`, `reasoning_tokens`, `cache_write_tokens`（从 Log.Other 解析） | ⬜ |
| 2.5 V2 logs 支持 `channel_id` 过滤参数 | 查特定 channel 的消费 | ⬜ |
| 2.6 V2 logs summary 增加按 channel 分组 | 各 channel 消费占比 | ⬜ |
| 2.7 更新 V2 API 文档 | wiki + OpenAPI spec | ⬜ |

**V2 logs 扩展后单条记录**：
```json
{
  "log_id": 12345,
  "time": "2026-04-01T10:30:00Z",
  "token_key": "sk-abc123",
  "model_name": "claude-sonnet-4-20250514",
  "prompt_tokens": 1500,
  "completion_tokens": 800,
  "cached_tokens": 500,
  "reasoning_tokens": 0,
  "cache_write_tokens": 200,
  "total_tokens": 3000,
  "quota_cost": 9000,
  "channel_id": 3,
  "request_id": "20260401103000-abc123",
  "source_request_id": "lh-req-001"
}
```

**V2 summary 扩展（按 channel 分组）**：
```json
{
  "summary": {
    "total_requests": 850,
    "total_quota_consumed": 7650000,
    "by_channel": [
      {
        "channel_id": 2,
        "requests": 600,
        "prompt_tokens": 300000,
        "completion_tokens": 150000,
        "cached_tokens": 80000,
        "quota_consumed": 4500000
      },
      {
        "channel_id": 3,
        "requests": 250,
        "prompt_tokens": 125000,
        "completion_tokens": 62500,
        "cached_tokens": 0,
        "quota_consumed": 3150000
      }
    ]
  }
}
```

---

### Phase 3: Internal API — 采购查询 + 用量聚合

**工作量**: 3 人天

新建 `/api/internal/` 路由组，admin token 或 IP 白名单鉴权。

| Story | 说明 | 状态 |
|-------|------|------|
| 3.1 channel.Other 补 procurement 结构 | Go DTO + JSON 序列化/反序列化 | ⬜ |
| 3.2 `GET /api/internal/channels/procurement` | 全量查询，返回 channel 元信息 + procurement | ⬜ |
| 3.3 `GET /api/internal/channels/:id/procurement` | 单个 channel 查询 | ⬜ |
| 3.4 `GET /api/internal/usage-summary` | 按 channel + model + 时间窗口聚合用量 | ⬜ |
| 3.5 Internal API 鉴权中间件 | admin token 或 IP 白名单 | ⬜ |
| 3.6 管理后台 procurement 配置入口（可选） | React 表单编辑 channel.Other.procurement | ⬜ |

**usage-summary 接口设计**：

```
GET /api/internal/usage-summary?channel_id=3&model_name=claude-sonnet-4&window=5h
```

响应：
```json
{
  "success": true,
  "data": {
    "channel_id": 3,
    "model_name": "claude-sonnet-4-20250514",
    "window": "5h",
    "window_start": "2026-04-01T05:30:00Z",
    "window_end": "2026-04-01T10:30:00Z",
    "requests": 1080,
    "prompt_tokens": 540000,
    "completion_tokens": 270000,
    "cached_tokens": 120000,
    "reasoning_tokens": 0
  }
}
```

LH 容量规划示例：
```
Anthropic Max Plan rate_limit: { metric: "attempts", limit: 1125, window: "5h" }
usage-summary 返回: requests = 1080
剩余容量 = 1125 - 1080 = 45 次 → 快满了，准备切到其他 channel
```

---

## 📐 架构视图

### 改动前

```
LH ──→ V2 logs ──→ { token_key, model, tokens, quota_cost }
                     ↑ 没有 channel_id，无法关联采购成本
```

### 改动后

```
LH ──→ V2 logs ──→ { ..., channel_id, cached_tokens, request_id, source_request_id }
  │                  ↑ 有 channel_id，可关联 procurement 单价
  │
  ├──→ /internal/channels/procurement ──→ { channel_id → pricing[], rate_limits[] }
  │                                        ↑ 拿到每个 channel 的采购成本
  │
  └──→ /internal/usage-summary ──→ { channel_id, window, requests, tokens... }
                                    ↑ 拿到实时用量，对比 rate_limits 做路由
```

### 对账完整链路

```
1. LH 查 /internal/channels/procurement
   → channel 3: Anthropic direct, input=$3/1M, output=$15/1M, cached=$1.5/1M

2. LH 查 V2 logs (channel_id=3, 2026-04 月度)
   → 250 条 log，总 prompt=125K, completion=62.5K, cached=30K

3. LH 计算成本
   → prompt:     125000 × (3.00 / 1000000)  = $0.375
   → completion:  62500 × (15.00 / 1000000) = $0.9375
   → cached:      30000 × (1.50 / 1000000)  = $0.045
   → 总采购成本 = $1.3575

4. LH 对比卖方收入
   → 卖方收入 $50 - 采购成本 $1.36 = 毛利 $48.64
```

### 路由决策完整链路

```
1. LH 收到用户请求: model=claude-sonnet-4

2. LH 查 /internal/channels/procurement (缓存)
   → channel 1: Max Plan, $0.18/attempt, limit=1125/5h
   → channel 3: Direct API, $3/1M input, limit=4000 rpm
   → channel 5: Proxy, ¥1/1M input, 无限制

3. LH 查 /internal/usage-summary?channel_id=1&window=5h
   → requests=1080 (剩余 45 次)

4. LH 路由决策
   → channel 1 快满，但已付费，先用完 → 路由到 channel 1
   → 45 次后 → fallback 到 channel 5（最便宜）
```

---

## ⚠️ 注意事项

### 向后兼容

- V2 logs 扩展的字段全部是**新增**字段，不改已有字段
- 已有的 LH 对接代码无需修改，新字段按需使用
- `channel_id`、细分 token 等新字段在旧 log 中可能为 0 / null

### 安全考虑

- Internal API 不能暴露 channel key 等敏感信息
- procurement 查询只返回成本和约束，不返回认证凭证
- IP 白名单 + admin token 双重鉴权

### 数据库兼容

- 新字段迁移需兼容 SQLite / MySQL / PostgreSQL
- 索引策略需考虑 log 表数据量（可能很大）
- usage-summary 聚合查询需要合理使用索引

---

## 🔗 关联文档

| 文档 | 说明 |
|------|------|
| [ADR-003: 采购 Schema](ADR-003-Procurement-Schema) | Schema 设计决策 |
| [Channel 采购 Schema v0.2](Channel-Procurement-Schema) | 完整 Schema 规格 |
| [V2 API 规格](V2-External-User-API) | 当前 V2 API（待更新） |
| [API 总览](API-Overview) | API 导航页（待更新） |

---

*文档版本：v1.0*
*创建日期：2026-04-07*
