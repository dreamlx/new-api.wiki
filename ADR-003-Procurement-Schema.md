# ADR-003: Channel Procurement Schema 设计

**状态**: 已决策
**日期**: 2026-03-26（v0.2）
**决策者**: dreamlx

---

## 背景

New API 管理多个上游 channel（渠道），每个 channel 代表一个采购源。当前 channel 模型缺少采购元数据：

| 需要描述的 | 现状 | 缺口 |
|-----------|------|------|
| 采购源类型（官方 coding plan / 代理池 / exchange token） | 没有明确区分 | 缺 |
| 采购源约束（Zhipu: 80次/5h；代理池: 无限制） | 没有 | 缺 |
| 采购成本（每次/每 token 我们付多少） | 没有 | 缺 |

下游平台（LH 等）需要这些信息做：

- **路由决策** — 选成本最低且有容量的 channel
- **毛利计算** — 卖方收入 - 买方成本
- **容量规划** — 订阅型 channel 不能超卖
- **混源优化** — 同模型多个 channel 按策略调度

### 与 V1/V2 API 的关系

```
V1 API  — 管理用户和 Token（需求侧 / demand side）
V2 API  — 平台集成和授权（需求侧 / demand side）
Procurement — 描述 Channel 采购源（供给侧 / supply side）
```

Procurement 是正交于 V1/V2 的独立维度。交汇点在**对账**：V1/V2 logs 记录了 `channel_id`，关联到 procurement 的成本信息，LH 据此计算毛利。

---

## 决策

### 采用 v0.2 参数化数组 Schema

**存储**：channel 表 `Other` JSON 字段，key 为 `procurement`，不改表结构。

**接口**：新增 `/api/internal/channels/procurement` 只读接口，admin token 或 IP 白名单鉴权。

**Schema 核心结构**：

```json
{
  "procurement": {
    "source_type": "direct_api",
    "vendor": "anthropic",
    "billing_mode": "tokens",
    "currency": "USD",
    "pricing": [
      { "dimension": "input_tokens", "price": 3.00, "per": 1000000 }
    ],
    "rate_limits": [
      { "metric": "requests", "limit": 4000, "window": "1m" }
    ],
    "quota": { "type": "pay_as_you_go", "total": null, "remaining": null }
  }
}
```

只有 **3 个核心数组/对象**（pricing、rate_limits、quota）+ 外层标量字段，覆盖所有已知采购形态。

---

## 被否决的方案

### 方案 A: v0.1 具名字段 Schema

```json
{
  "procurement": {
    "cost_per_1k_input_tokens": 0.003,
    "cost_per_1k_output_tokens": 0.015,
    "rpm": 4000,
    "max_attempts_per_5h": 80
  }
}
```

**否决原因**：
- `per_1k_input_tokens` 面额硬编码为 1K，实际供应商有 per 1K 也有 per 1M
- `rpm`、`max_attempts_per_5h` 把时间窗口写进字段名，新窗口就要加新字段
- 新增供应商类型必须改 schema 结构

### 方案 B: 新建 procurement 表

**否决原因**：
- 过度设计 — procurement 是 channel 的属性，不需要独立表
- 增加 JOIN 查询复杂度
- channel.Other 已是 JSON 字段，直接使用即可

### 方案 C: routing 对象放入 procurement

v0.1 中有 `routing: { supports_cache, supports_streaming, latency_tier }` 对象。

**否决原因**：
- 路由参数是 channel 自身属性，不属于采购元数据
- 这些属性可以从 channel 其他字段推导

---

## 核心设计决策

### D1: 参数化代替具名化

| 对比 | 具名化（v0.1） | 参数化（v0.2） |
|------|---------------|---------------|
| pricing | `per_1k_input_tokens: 3.00` | `{ dimension: "input_tokens", price: 3.00, per: 1000000 }` |
| limits | `rpm: 4000` | `{ metric: "requests", limit: 4000, window: "1m" }` |
| 新增维度 | 加新字段 | 数组加新元素 |
| 新增窗口 | 改字段名 | 填不同 window 值 |

**收益**：新增供应商时不改 schema 结构，只需填不同的值。

### D2: pricing.per 解决面额不统一

供应商报价面额各异：
- Anthropic: $3.00 / 1M tokens → `"per": 1000000`
- 某代理: ¥0.008 / 1K tokens → `"per": 1000`

统一由 `per` 字段携带面额，消费者自行换算。

### D3: quota 独立于 rate_limits

- rate_limits = 速率约束（X次/时间窗口）
- quota = 总量约束（预付费余额、订阅包含量）

语义不同，独立建模。

### D4: dimension/metric 为自由字符串

不用枚举，新的计费维度直接写新值。常见值约定见 Schema 文档，但不强制。

---

## 覆盖的采购形态

| 形态 | source_type | billing_mode | 验证 |
|------|------------|-------------|------|
| 官方直连 API（OpenAI/Anthropic） | `direct_api` | `tokens` | ✅ |
| 官方 Coding Plan（Zhipu/Anthropic Max） | `official_coding_plan` | `subscription` | ✅ |
| 预付费 Token 包（DeepSeek） | `direct_api` | `prepaid` | ✅ |
| 代理池（中转站） | `proxy_pool` | `tokens` | ✅ |
| 图片生成（DALL-E） | `direct_api` | `attempts` | ✅ |
| Exchange Token（合作方） | `exchange_token` | `unlimited` | ✅ |

---

## 后果

### 正面

- **扩展性**：新供应商、新计费维度、新限速窗口不改 schema
- **统一性**：所有采购形态用同一结构描述
- **低侵入**：存在现有 `Other` JSON 字段，不改表结构
- **职责清晰**：schema 只描述事实，路由策略在前端系统

### 负面

- **LH 依赖此协议**：上线后变更需协商，接口兼容性要求高
- **维护成本**：管理员需手动填写 procurement 数据
- **自由字符串**：dimension/metric 没有强校验，依赖约定

### 风险缓解

- Schema 演进采用向后兼容原则：新增字段用 `null` 默认值
- 接口添加版本标识，便于未来升级
- 提供常见 dimension/metric 值约定文档

---

## 实现清单

| 工作项 | 说明 | 状态 |
|--------|------|------|
| Schema 文档（v0.2） | [Channel-Procurement-Schema](Channel-Procurement-Schema) | ✅ 完成 |
| channel.Other 补 procurement 结构 | Go struct + JSON 序列化 | 待开发 |
| `GET /api/internal/channels/procurement` | 全量查询接口 | 待开发 |
| `GET /api/internal/channels/:id/procurement` | 单个查询接口 | 待开发 |
| 管理后台 UI（可选） | procurement 配置表单 | 待评估 |

---

## 修订历史

| 版本 | 日期 | 变更内容 |
|------|------|---------|
| 0.1 | 2026-03-26 | 初稿 |
