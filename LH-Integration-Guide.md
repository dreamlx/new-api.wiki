# LH 平台集成指南

> **目标读者**：LH 前端/后端开发团队
> **日期**：2026-04-07
> **关联**：[API 总览](API-Overview) | [Epic-003: 采购集成](Epic-003-Procurement-Integration)

---

## 1. 核心结论：LH 应该用什么

| 场景 | 使用 | 不使用 |
|------|------|--------|
| 企业用户管理（创建/充值/Token） | **V1 API** | ~~V2~~ |
| 实时消费通知 | **V1 Callback** | - |
| 采购源信息查询 | **Internal API**（规划中） | - |
| 用量聚合/容量规划 | **Internal API**（规划中） | - |
| 对账流水查询 | **V1 logs** + Internal API | ~~V2 logs~~ |

**V2 不是给 LH 设计的。** V2 是给另一类平台设计的（平台自己生成 token_key，用户直连 newapi）。LH 的架构是 LH 作为中间层，不应让企业客户直连 newapi。

---

## 2. LH 架构与 New API 的关系

```
企业客户 → LH API key → LH 鉴权/路由 → New API（V1 Token）→ 上游 Channel
                              ↑                    ↑
                     LH 自己的用户系统        LH 持有的内部 Token
                     LH 自己的计费系统        企业客户不感知 newapi
```

### 职责划分

| 职责 | 谁做 | 怎么做 |
|------|------|--------|
| 企业客户鉴权 | **LH** | LH 自己的 API key 体系 |
| LLM 请求路由 | **LH** | 基于 procurement + usage-summary 选 channel |
| LLM 请求执行 | **New API** | LH 用 V1 Token 调 newapi relay |
| 企业额度管理 | **LH** | LH 自己的钱包/合同，通过 V1 topup 同步到 newapi |
| 消费展示（sell-side） | **LH** | LH 控制台展示卖方价格 |
| 成本核算（buy-side） | **LH 运营** | procurement 单价 × 消费量，仅内部可见 |
| 采购元数据维护 | **New API 管理员** | 配置 channel.Other.procurement |

### 关键区别：sell-side vs buy-side

```
Sell-side（LH 企业控制台展示）：
  "您本月消耗了 850 次请求，费用 ¥255"
  → 来源：V1 logs quota_cost 换算，或 LH 自定义定价

Buy-side（LH 运营后台内部）：
  "本月采购成本 ¥2.20，毛利 ¥252.80"
  → 来源：Internal API procurement 单价 × 用量
  → 不应暴露给企业客户
```

---

## 3. V1 API 集成路径

### 3.1 企业用户生命周期

```
企业客户注册 LH
  → LH 调 POST /api/user/external/sync   创建 newapi 用户
  → LH 调 POST /api/user/external/topup   同步额度（基于 LH 合同）
  → LH 调 POST /api/user/external/token   创建执行 Token（LH 内部持有）

企业客户使用
  → 企业客户调 LH API → LH 鉴权 → LH 用 Token 调 newapi /v1/chat/completions
  → Callback 回调 LH → LH 实时更新消费统计

企业客户注销
  → LH 调 DELETE /api/user/external/{id}  注销（余额作废，不退款）
```

### 3.2 Token 策略

LH 为每个企业客户创建的 Token 应：

| 属性 | 建议值 | 说明 |
|------|--------|------|
| `allocated_quota` | 基于企业合同额度 | Token 独立额度 = 风控上限 |
| `expires_in_days` | 合同剩余天数 | 对齐合同有效期 |
| `callback_url` | LH 回调地址 | 实时消费通知 |
| `callback_enabled` | `true` | 启用回调 |

**Token 额度管理**：
- 删除 Token 时，剩余额度退还用户余额
- 需要调整额度时：删除旧 Token → 创建新 Token
- Token 之间额度互相独立

### 3.3 Callback 接收

每次 LLM 请求成功后，New API 异步回调 LH：

```json
{
  "token_id": 132,
  "token_name": "LH用户Token-001",
  "model_name": "deepseek-chat",
  "prompt_tokens": 1500,
  "completion_tokens": 800,
  "quota_cost": 9000,
  "created_at": 1711958400
}
```

LH 接收后做二次聚合（按企业客户、按时间段汇总）。

详见：[Callback 功能文档](Callback-Feature)

---

## 4. Internal API 集成路径（Epic-003，规划中）

### 4.1 采购信息查询

```
GET /api/internal/channels/procurement
```

LH 运营后台用，获取每个 channel 的采购成本和约束。详见 [Channel 采购 Schema](Channel-Procurement-Schema)。

### 4.2 用量聚合查询

```
GET /api/internal/usage-summary?channel_id=3&window=5h
```

LH 路由决策用，查特定 channel 在时间窗口内的实际用量，对比 rate_limits 判断剩余容量。

### 4.3 请求追溯

LH 发送请求时附带追溯 header：

```
X-Source-Request-Id: lh-req-001
X-Trace-Id: trace-abc-123
```

New API 记录到 log，LH 可通过这些 ID 反查消费记录。

---

## 5. 不应使用 V2 的原因

| V2 设计假设 | LH 实际情况 | 冲突 |
|------------|------------|------|
| 平台自己生成 token_key | LH 不生成 key，由 newapi V1 生成 | ✅ 冲突 |
| 用户直连 newapi | 企业客户不感知 newapi，通过 LH 中转 | ✅ 冲突 |
| 无限额度，平台自己计费 | LH 需要 Token 级额度风控 | ✅ 冲突 |
| 2 个极简接口 | LH 需要完整的用户/Token 生命周期管理 | ✅ 冲突 |

V2 适合的场景是：下游平台有自己的用户系统和 key 体系，只把 newapi 当作无状态的 LLM 网关。LH 不是这个模式。

---

## 6. 功能实现状态

| 功能 | 状态 | 说明 |
|------|------|------|
| V1 用户同步/充值/扣减 | ✅ 已实现 | 可用 |
| V1 Token 创建/删除/列表/验证 | ✅ 已实现 | 删除退还额度 |
| V1 消费日志/统计 | ✅ 已实现 | 可用 |
| V1 Callback 回调 | ✅ 已实现 | Token 创建时配置 |
| V1 用户注销 | ✅ 已实现 | 软删除，不退款 |
| Token model_limits | ⚠️ 存储已实现 | **运行时 enforcement 未完善，暂勿依赖** |
| Internal 采购查询 | 📋 规划中 | Epic-003 Phase 3 |
| Internal usage-summary | 📋 规划中 | Epic-003 Phase 3 |
| Log 追溯字段 | 📋 规划中 | Epic-003 Phase 1 |
| V1 logs 返回 channel_id | 📋 规划中 | Epic-003 Phase 2（V2 logs 也会扩展） |

---

## 7. FAQ

### Q1: LH 需要用 V2 API 吗？

**不需要。** V1 + Callback + Internal API 覆盖 LH 的所有场景。V2 是为不同类型的平台设计的。

### Q2: LH 企业控制台应该展示 quota_cost 还是 procurement 成本？

展示 **sell-side 价格**（基于 quota_cost 换算或 LH 自定义定价）。Procurement 成本是 buy-side 内部数据，不应暴露给企业客户。

### Q3: Token model_limits 能用来限制企业客户可用模型吗？

**暂时不能。** 数据存储已实现（创建 Token 时可传 model_limits 参数），但 relay 层尚未读取和 enforce。如果需要模型级访问控制，建议 LH 在自己的路由层实现。

### Q4: 企业客户注销后余额怎么办？

注销不退款。用户余额和所有 Token 剩余额度作废。LH 应在自己的业务层处理退款逻辑（如有）。

### Q5: Callback 失败了怎么办？

Callback 是异步 fire-and-forget，失败只记日志不重试。LH 应定期用 V1 logs 接口做全量对账，Callback 作为实时补充。

---

*文档版本：v1.0*
*创建日期：2026-04-07*
