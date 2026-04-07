# Channel Procurement Schema（v0.2）

> **定位**：New API 与前端系统（LH 或其他）的采购源描述协议
> **用途**：描述每个 channel 的采购形态、成本、约束，支撑对账和智能路由
> **日期**：2026-03-26
> **ADR**：[ADR-003: Procurement Schema 设计](ADR-003-Procurement-Schema)

---

## 1. 概述

### 1.1 这个 Schema 解决什么问题

New API 管理多个上游 channel（渠道），每个 channel 代表一个采购源。前端系统需要知道：

- **这个采购源的成本是什么** — 按 token？按次？按月订阅？按图？
- **这个采购源有什么约束** — rate limit？窗口限制？总量限制？
- **我还剩多少额度** — 预付费余额？订阅包含量？

有了这些信息，整体平台系统才能做：

- 路由决策（选成本最低且有容量的 channel）
- 毛利计算（卖方收入 - 买方成本）
- 容量规划（订阅型 channel 不能超卖）
- 混源优化（同模型多个 channel，按策略调度）

### 1.2 存储位置

存储在 New API channel 表的 `Other` JSON 字段中，key 为 `procurement`。不改表结构。

### 1.3 谁维护

New API 管理员在配置 channel 时填写。前端系统通过查询接口只读访问。

### 1.4 与 V1/V2 API 的关系

| 维度 | V1/V2 API | Procurement |
|------|-----------|-------------|
| 关注点 | 需求侧 — 用户和 Token 管理 | 供给侧 — 采购源描述 |
| 数据主体 | User / Token | Channel |
| 消费者 | 下游平台用户 | 下游平台运营系统（LH） |
| 交汇点 | logs 中的 `channel_id` 关联采购成本 | |

---

## 2. 设计原则

### 2.1 v0.1 → v0.2 变更动机

v0.1 的问题：

- `pricing` 用具名字段（`per_1k_input_tokens`, `per_1k_output_tokens`...），面额硬编码为 1K，实际供应商有 per 1K 也有 per 1M
- `limits` 用具名字段（`rpm`, `max_attempts_per_5h`...），把窗口大小写进字段名，新窗口就要加新字段
- `routing` 对象的属性（`supports_cache`, `supports_streaming`）本质是 channel 自身属性，和 procurement 无关

### 2.2 核心发现

分析 OpenAI / Anthropic / 智谱 / DeepSeek / DALL-E 等供应商后发现：

- **pricing** 的本质是：`price_per_unit`，不同维度的 unit 各异（tokens / attempts / images）
- **rate_limit** 的本质是：`max_count per time_window`，所有供应商都是这个模式
- **quota** 的本质是：`type + total + remaining`，独立于 rate limit

### 2.3 简化策略

| 原则 | 应用 |
|------|------|
| **参数化代替具名化** | 用数组 + dimension/metric/window 字段，代替固定字段名 |
| **新增供应商不改结构** | 新的计费维度、新的窗口大小，只需填不同的值 |
| **砍掉 routing 对象** | 路由参数是 channel 本身属性，不属于 procurement |
| **YAGNI** | 不为没有的渠道类型预设字段 |

---

## 3. Schema 结构

```json
{
  "procurement": {
    "source_type": "direct_api",
    "vendor": "anthropic",
    "billing_mode": "tokens",
    "currency": "USD",
    "contracted_at": "2026-03-01",
    "expires_at": null,

    "pricing": [
      { "dimension": "input_tokens",  "price": 3.00,  "per": 1000000 },
      { "dimension": "output_tokens", "price": 15.00, "per": 1000000 },
      { "dimension": "cached_input",  "price": 1.50,  "per": 1000000 }
    ],

    "rate_limits": [
      { "metric": "requests", "limit": 4000,   "window": "1m" },
      { "metric": "tokens",   "limit": 400000, "window": "1m" }
    ],

    "quota": {
      "type": "pay_as_you_go",
      "total": null,
      "remaining": null
    }
  }
}
```

**只有 3 个核心数组/对象** + 外层标量字段，能覆盖所有已知采购形态。

---

## 4. 顶层字段

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| `source_type` | string | 是 | 采购源类型，见 4.1 |
| `vendor` | string | 是 | 供应商标识：`anthropic` / `openai` / `zhipu` / `deepseek` 等 |
| `billing_mode` | string | 是 | 计费模式，见 4.2 |
| `currency` | string | 是 | 成本货币单位：`USD` / `CNY` |
| `pricing` | array | 是 | 成本定义，见第 5 节 |
| `rate_limits` | array | 是 | 限速规则，见第 6 节。无限制时为空数组 `[]` |
| `quota` | object | 是 | 配额信息，见第 7 节 |
| `contracted_at` | string / null | 否 | 采购日期（ISO 8601），如 `"2026-03-01"` |
| `expires_at` | string / null | 否 | 过期日期，`null` 表示不过期 |

### 4.1 source_type 枚举

| 值 | 说明 | 典型 billing_mode |
|----|------|-------------------|
| `direct_api` | 官方直连 API | tokens / prepaid |
| `official_coding_plan` | 官方 coding plan 订阅 | subscription |
| `proxy_pool` | 代理/中转池 | tokens |
| `exchange_token` | Exchange Token 接入 | unlimited |

### 4.2 billing_mode 枚举

| 值 | 说明 | pricing 示例 |
|----|------|-------------|
| `tokens` | 按 token 实际消耗计费（pay-as-you-go） | input_tokens, output_tokens |
| `attempts` | 按请求次数计费 | attempt |
| `subscription` | 按周期订阅，包含固定用量 | subscription + attempt |
| `prepaid` | 预充值 token 池 | input_tokens, output_tokens |
| `unlimited` | 不计量 | 空数组 `[]` |

---

## 5. pricing 数组

描述"我们为这个采购源付多少钱"。每个元素是一个计费维度。

```json
{ "dimension": "input_tokens", "price": 3.00, "per": 1000000 }
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `dimension` | string | 计费维度名称 |
| `price` | float | 单价（以 `currency` 计） |
| `per` | int | 面额（每 N 个单位的价格）。`per: 1` 表示单次/单个 |
| `period` | string / 缺省 | 仅 subscription 用：`"month"` / `"year"` |

### 5.1 常见 dimension 值

| dimension | 含义 | 搭配的 per |
|-----------|------|-----------|
| `input_tokens` | 输入 token | 1000 或 1000000 |
| `output_tokens` | 输出 token | 1000 或 1000000 |
| `cached_input` | 缓存读取 token | 1000 或 1000000 |
| `cache_write` | 缓存写入 token | 1000 或 1000000 |
| `reasoning_tokens` | 推理 token（o-series） | 1000 或 1000000 |
| `attempt` | 单次请求 | 1 |
| `subscription` | 订阅费（需配 `period`） | 1 |
| `image_1024x1024` | 图片生成（指定分辨率） | 1 |
| `image_1792x1024` | 图片生成（大分辨率） | 1 |

**说明**：
- `dimension` 不是枚举，是自由字符串。新的计费维度直接写新值，不改 schema
- `per` 解决面额不统一问题：供应商报 $3/1M 就写 `"per": 1000000`，报 $0.003/1K 就写 `"per": 1000`
- subscription 模式下 `per_attempt` 为等效成本：月费 / 预估月用量

---

## 6. rate_limits 数组

描述"这个采购源的限速约束"。每个元素是一条限速规则。

```json
{ "metric": "requests", "limit": 4000, "window": "1m" }
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `metric` | string | 限速指标 |
| `limit` | int | 窗口内最大数量 |
| `window` | string / null | 时间窗口。`null` 表示实时约束（如并发数） |

### 6.1 常见 metric 值

| metric | 含义 |
|--------|------|
| `requests` | 请求数 |
| `tokens` | token 总数（input + output） |
| `attempts` | 使用次数（coding plan 场景） |
| `images` | 图片生成数 |
| `concurrent` | 并发连接数（window 为 null） |

### 6.2 window 格式

自由格式字符串，常见值：

| window | 含义 |
|--------|------|
| `"1m"` | 1 分钟滑动窗口 |
| `"5h"` | 5 小时滑动窗口 |
| `"1d"` | 每日（日历重置） |
| `"1w"` | 每周（日历重置） |
| `"1M"` | 每月（日历重置） |
| `null` | 实时约束（并发数等） |

**说明**：
- 多条规则可以同时生效（如 Anthropic Max plan: 1125/5h + 6000/1w）
- 无限制时整个 `rate_limits` 为空数组 `[]`
- New API 本身不 enforce 这些限制，前端系统用于容量规划和路由调度

---

## 7. quota 对象

描述"这个采购源我还剩多少额度"。

```json
{ "type": "pay_as_you_go", "total": null, "remaining": null }
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `type` | string | 配额类型，见下表 |
| `total` | int / null | 总额度（token 数或次数），`null` 表示无上限 |
| `remaining` | int / null | 剩余额度，`null` 表示不跟踪 |

### 7.1 quota type 枚举

| type | 含义 | total / remaining |
|------|------|-------------------|
| `pay_as_you_go` | 按量付费，无上限 | 均为 null |
| `prepaid` | 预充值，用完即停 | 均有值 |
| `subscription_included` | 订阅包含量 | 可选 |
| `unlimited` | 不计量 | 均为 null |

---

## 8. 各采购形态完整示例

### 8.1 官方直连 API — Anthropic Claude Sonnet 4（tokens 模式）

```json
{
  "procurement": {
    "source_type": "direct_api",
    "vendor": "anthropic",
    "billing_mode": "tokens",
    "currency": "USD",
    "contracted_at": null,
    "expires_at": null,

    "pricing": [
      { "dimension": "input_tokens",  "price": 3.00,   "per": 1000000 },
      { "dimension": "output_tokens", "price": 15.00,  "per": 1000000 },
      { "dimension": "cached_input",  "price": 1.50,   "per": 1000000 },
      { "dimension": "cache_write",   "price": 3.75,   "per": 1000000 }
    ],

    "rate_limits": [
      { "metric": "requests", "limit": 4000,   "window": "1m" },
      { "metric": "tokens",   "limit": 400000, "window": "1m" }
    ],

    "quota": { "type": "pay_as_you_go", "total": null, "remaining": null }
  }
}
```

### 8.2 官方直连 API — OpenAI GPT-5（tokens 模式，含 reasoning）

```json
{
  "procurement": {
    "source_type": "direct_api",
    "vendor": "openai",
    "billing_mode": "tokens",
    "currency": "USD",
    "contracted_at": null,
    "expires_at": null,

    "pricing": [
      { "dimension": "input_tokens",     "price": 5.00,  "per": 1000000 },
      { "dimension": "output_tokens",    "price": 15.00, "per": 1000000 },
      { "dimension": "cached_input",     "price": 2.50,  "per": 1000000 },
      { "dimension": "reasoning_tokens", "price": 60.00, "per": 1000000 }
    ],

    "rate_limits": [
      { "metric": "requests", "limit": 500,    "window": "1m" },
      { "metric": "tokens",   "limit": 150000, "window": "1m" }
    ],

    "quota": { "type": "pay_as_you_go", "total": null, "remaining": null }
  }
}
```

### 8.3 官方 Coding Plan — Anthropic Max Plan（subscription + 多窗口限制）

```json
{
  "procurement": {
    "source_type": "official_coding_plan",
    "vendor": "anthropic",
    "billing_mode": "subscription",
    "currency": "USD",
    "contracted_at": "2026-03-01",
    "expires_at": "2026-04-01",

    "pricing": [
      { "dimension": "subscription", "price": 200.00, "per": 1, "period": "month" },
      { "dimension": "attempt",      "price": 0.18,   "per": 1 }
    ],

    "rate_limits": [
      { "metric": "attempts", "limit": 1125, "window": "5h" },
      { "metric": "attempts", "limit": 6000, "window": "1w" }
    ],

    "quota": { "type": "subscription_included", "total": null, "remaining": null }
  }
}
```

> `attempt` 的 `price: 0.18` 是等效单次成本：$200 / ~1100次/月 ≈ $0.18

### 8.4 官方 Coding Plan — 智谱 GLM-4（subscription + 日/月窗口）

```json
{
  "procurement": {
    "source_type": "official_coding_plan",
    "vendor": "zhipu",
    "billing_mode": "subscription",
    "currency": "CNY",
    "contracted_at": "2026-03-01",
    "expires_at": "2026-04-01",

    "pricing": [
      { "dimension": "subscription", "price": 99.00, "per": 1, "period": "month" },
      { "dimension": "attempt",      "price": 1.24,  "per": 1 }
    ],

    "rate_limits": [
      { "metric": "attempts", "limit": 80,   "window": "5h" },
      { "metric": "attempts", "limit": 3000, "window": "1M" }
    ],

    "quota": { "type": "subscription_included", "total": null, "remaining": null }
  }
}
```

### 8.5 预付费 Token 包 — DeepSeek

```json
{
  "procurement": {
    "source_type": "direct_api",
    "vendor": "deepseek",
    "billing_mode": "prepaid",
    "currency": "CNY",
    "contracted_at": "2026-03-01",
    "expires_at": "2026-06-01",

    "pricing": [
      { "dimension": "input_tokens",  "price": 1.00, "per": 1000000 },
      { "dimension": "output_tokens", "price": 2.00, "per": 1000000 },
      { "dimension": "cached_input",  "price": 0.10, "per": 1000000 }
    ],

    "rate_limits": [
      { "metric": "requests", "limit": 500, "window": "1m" }
    ],

    "quota": { "type": "prepaid", "total": 10000000, "remaining": 7500000 }
  }
}
```

### 8.6 代理池 — DeepSeek 中转

```json
{
  "procurement": {
    "source_type": "proxy_pool",
    "vendor": "reseller-x",
    "billing_mode": "tokens",
    "currency": "CNY",
    "contracted_at": null,
    "expires_at": null,

    "pricing": [
      { "dimension": "input_tokens",  "price": 0.50, "per": 1000000 },
      { "dimension": "output_tokens", "price": 1.00, "per": 1000000 }
    ],

    "rate_limits": [],

    "quota": { "type": "pay_as_you_go", "total": null, "remaining": null }
  }
}
```

### 8.7 DALL-E 图片生成（按次/按分辨率）

```json
{
  "procurement": {
    "source_type": "direct_api",
    "vendor": "openai",
    "billing_mode": "attempts",
    "currency": "USD",
    "contracted_at": null,
    "expires_at": null,

    "pricing": [
      { "dimension": "image_1024x1024", "price": 0.04, "per": 1 },
      { "dimension": "image_1792x1024", "price": 0.08, "per": 1 }
    ],

    "rate_limits": [
      { "metric": "images", "limit": 50, "window": "1m" }
    ],

    "quota": { "type": "pay_as_you_go", "total": null, "remaining": null }
  }
}
```

### 8.8 Exchange Token — 合作方

```json
{
  "procurement": {
    "source_type": "exchange_token",
    "vendor": "partner-abc",
    "billing_mode": "unlimited",
    "currency": "CNY",
    "contracted_at": null,
    "expires_at": null,

    "pricing": [],

    "rate_limits": [],

    "quota": { "type": "unlimited", "total": null, "remaining": null }
  }
}
```

---

## 9. 查询接口

### 9.1 获取所有 channel 的采购信息

```
GET /api/internal/channels/procurement
```

鉴权：admin token 或 IP 白名单。

响应：

```json
{
  "success": true,
  "data": [
    {
      "channel_id": 1,
      "channel_name": "anthropic-max-plan",
      "channel_type": 1,
      "status": "enabled",
      "models": ["claude-sonnet-4-20250514"],
      "priority": 1,
      "weight": 100,
      "procurement": {
        "source_type": "official_coding_plan",
        "vendor": "anthropic",
        "billing_mode": "subscription",
        "currency": "USD",
        "pricing": [
          { "dimension": "subscription", "price": 200.00, "per": 1, "period": "month" },
          { "dimension": "attempt", "price": 0.18, "per": 1 }
        ],
        "rate_limits": [
          { "metric": "attempts", "limit": 1125, "window": "5h" },
          { "metric": "attempts", "limit": 6000, "window": "1w" }
        ],
        "quota": { "type": "subscription_included", "total": null, "remaining": null }
      }
    }
  ]
}
```

### 9.2 获取单个 channel 的采购信息

```
GET /api/internal/channels/:channel_id/procurement
```

响应结构同上，`data` 为单个对象。

---

## 10. 使用场景

### 10.1 路由决策

```
请求：model=deepseek-chat

前端查 channels/procurement，找到所有支持 deepseek-chat 的 channel：

  channel 2: proxy_pool,  cost=¥1.00/1M out, vendor=reseller-x, 无限制
  channel 3: direct_api,  cost=¥2.00/1M out, vendor=deepseek,   rpm=500
  channel 4: prepaid,     cost=¥2.00/1M out, vendor=deepseek,   remaining=7.5M tokens

路由策略示例：
  1. 优先 channel 2（最便宜）
  2. channel 2 不可用时 fallback 到 channel 3
  3. channel 4 的预付费额度快过期时加大使用（用完不浪费）
```

### 10.2 对账

```
LH 月度对账：

卖方：
  Plan "LH-code" 售出 850 次，单价 ¥0.30/次
  收入 = 850 × 0.30 = ¥255

买方（从 New API logs + procurement 计算）：
  channel 2（proxy）消耗 600 次，平均 2K output tokens/次
  成本 = 600 × 2000 × (1.00 / 1000000) = ¥1.20

  channel 3（direct）消耗 250 次，平均 2K output tokens/次
  成本 = 250 × 2000 × (2.00 / 1000000) = ¥1.00

  总采购成本 = ¥2.20
  毛利 = ¥255 - ¥2.20 = ¥252.80
```

### 10.3 容量规划

```
Anthropic Max Plan：1125 次/5h，6000 次/week，$200/month

前端查 usage-summary 得知：过去 5h 已用 1080 次
剩余容量：1125 - 1080 = 45 次

决策：
  - 剩余 45 次可以继续用（已付费）
  - 超过后路由到其他 channel
  - 月底评估：如果周均用量 < 4000 次，Max plan 不划算，考虑降级
```

---

## 11. v0.1 → v0.2 变更对照

| 项目 | v0.1 | v0.2 | 原因 |
|------|------|------|------|
| pricing | 具名字段（`per_1k_input_tokens` 等） | 数组 `[{ dimension, price, per }]` | 支持任意计费维度和面额 |
| limits | 具名字段（`rpm`, `max_attempts_per_5h` 等） | 数组 `[{ metric, limit, window }]` | 窗口是参数不是字段名 |
| routing | 独立对象 | **砍掉** | channel 自身属性，不属于 procurement |
| source_name | 有 | 改为 `vendor` | 更简洁，channel_name 已有完整描述 |
| total_quota | 在 limits 里 | 移入独立的 `quota` 对象 | 语义独立，不属于 rate limit |
| per 面额 | 硬编码 1K | 每个 pricing 项自带 `per` | 不同供应商面额不同 |

**核心收益**：新增供应商类型时，不需要改 schema 结构，只需填不同的值。

---

## 12. Schema 演进原则

### 12.1 向后兼容

新增字段时使用 `null` 默认值，不破坏已有配置。

### 12.2 只描述事实，不承载业务逻辑

Schema 描述的是"这个采购源是什么"，不是"应该怎么用它"。路由策略、混源比例、降级规则都在前端系统。

### 12.3 扩展方式

- 新的计费维度 → `pricing` 数组加新 dimension 值
- 新的限速规则 → `rate_limits` 数组加新条目
- 新的配额类型 → `quota.type` 加新枚举值
- 顶层新属性 → 加 nullable 字段

不需要改结构，只需要填新值。

---

*文档版本：v0.2*
*日期：2026-03-26*
*变更：v0.1 → v0.2：全面简化 schema，用参数化数组替代具名字段*
