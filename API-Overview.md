# New API 外部用户系统集成总览

> **一站式导航**：快速了解New API的外部用户集成方案，选择适合你的API版本

---

## 🎯 快速决策：选择适合你的API版本

### V1 vs V2 对比表

| 维度 | V1 API (个人用户) | V2 API (平台集成) |
|------|------------------|-------------------|
| **适用场景** | 前端用户系统集成 | 下游平台（如asd）集成 |
| **Token额度** | 独立额度（RemainQuota） | 无限额度（UnlimitedQuota） |
| **计费主体** | New API计费 | 平台自己计费 |
| **用户管理** | New API管理用户 | 平台自己管理用户 |
| **接口复杂度** | 11个接口 | 2个核心接口 |
| **Token生成** | New API生成 | 平台自己生成 |
| **计费模式** | 用户余额池 → 分配给Token | 平台消费，New API仅作为网关 |
| **Callback回调** | ✅ 支持（可选） | ❌ 不支持 |

### 使用场景示例

**选择 V1 API，如果你的场景是**：
- ✅ 开发面向个人用户的前端应用
- ✅ 用户需要充值和余额管理
- ✅ 每个用户可以创建多个API Token
- ✅ 需要Token独立额度控制
- ✅ 需要详细的用户消费记录
- ✅ 需要实时消费回调通知

**选择 V2 API，如果你的场景是**：
- ✅ 你是一个下游平台（如API转售平台）
- ✅ 你有自己的用户系统和计费系统
- ✅ 你需要自己生成和管理API Token
- ✅ 你需要New API仅作为LLM网关
- ✅ 你需要查询平台整体的消费流水

---

## 📊 Quota 计费机制

### 基础单位

```
$1 USD = 500,000 quota
```

### 两种计价模式

New API 对不同类型的模型采用不同的计价方式：

#### 模式一：Ratio 倍率计价（文本/对话模型）

适用于绝大多数 LLM 模型（GPT、Claude、DeepSeek、Gemini 等）。

**核心公式**：

```
quota = (输入quota + 输出quota) × 模型倍率 × 分组倍率

其中：
  输入quota = 基础输入tokens
            + 缓存命中tokens × 缓存倍率
            + 缓存创建tokens × 缓存创建倍率
            + 图片tokens × 图片倍率
  输出quota = 输出tokens × 补全倍率
```

**关键倍率说明**：

| 倍率 | 含义 | 示例 |
|------|------|------|
| **模型倍率** (`modelRatio`) | 输入价格基准，`1 = $0.002/1K tokens` | deepseek-chat: 0.135, gpt-4o: 1.25, claude-3.5-sonnet: 1.5 |
| **补全倍率** (`completionRatio`) | 输出/输入价格比 | deepseek-chat: 4, gpt-4o: 4, claude-3.5: 5, o3: 4, gemini-2.5-pro: 8 |
| **缓存命中倍率** (`cacheRatio`) | 缓存命中时的折扣 | Claude: 0.1 (90%折扣), GPT-4o: 0.5, deepseek: 0.25 |
| **缓存创建倍率** (`cacheCreationRatio`) | 首次缓存创建的加价 | Claude: 1.25 (加价25%) |
| **分组倍率** (`groupRatio`) | 按用户分组的价格调整 | default: 1.0, vip: 1.0 |

#### 模式二：Price 按次/按价计价（图片/音频/视频模型）

适用于图片生成、音乐生成、视频生成等按次调用的模型。

```
quota = 模型单价(USD) × 500,000 × 分组倍率
```

| 模型 | 单价 |
|------|------|
| dall-e-3 | $0.04/次 |
| suno_music | $0.10/次 |
| gpt-image-1 | 按质量/尺寸定价 |
| sora-2 | $0.30/次 |

#### 附加计费项

以下计费项会叠加到基础 quota 之上：

| 附加项 | 计费方式 | 说明 |
|--------|---------|------|
| Web 搜索 | 按次计费 | OpenAI/Claude 模型的 web search 功能 |
| 文件搜索 | 按次计费 | OpenAI Responses API 的 file search |
| 音频输入 | 按 token 计费 | Gemini 音频输入的独立定价 |
| 图片生成调用 | 按次计费 | gpt-image-1 单次调用费用 |

### 常见模型价格示例

以 `default` 分组（倍率 1.0）为例，处理 1000 输入 + 1000 输出 tokens：

| 模型 | 模型倍率 | 补全倍率 | 输入 quota | 输出 quota | 合计 quota | 约合 USD |
|------|---------|---------|-----------|-----------|-----------|---------|
| deepseek-chat | 0.135 | 4 | 135 | 540 | 675 | $0.00135 |
| gpt-4o | 1.25 | 4 | 1,250 | 5,000 | 6,250 | $0.0125 |
| gpt-4o-mini | 0.075 | 4 | 75 | 300 | 375 | $0.00075 |
| claude-3.5-sonnet | 1.5 | 5 | 1,500 | 7,500 | 9,000 | $0.018 |
| o3 | 1.0 | 4 | 1,000 | 4,000 | 5,000 | $0.01 |
| gemini-2.5-pro | 0.625 | 8 | 625 | 5,000 | 5,625 | $0.01125 |

**缓存场景示例** — claude-3.5-sonnet，1000 输入中 800 缓存命中：

```
输入 = (200 基础 + 800 × 0.1 缓存命中) × 1.5 模型倍率 = 420 quota
输出 = 1000 × 5 补全倍率 × 1.5 模型倍率 = 7,500 quota
合计 = 7,920 quota（比无缓存的 9,000 节省 12%）
```

### V2 平台计费说明

V2 平台的 Token 是无限额度（`UnlimitedQuota=true`），New API 不控制额度消耗。平台需要：

1. 定期查询 `/api/v2/external/platforms/:id/logs` 获取消费流水
2. 每条 log 中的 `quota_cost` 是 New API 按上述公式计算的实际消耗
3. 平台可选择：
   - **按 quota 换算**：`cost_usd = quota_cost / 500000`
   - **按 tokens 自定义**：使用 `prompt_tokens` + `completion_tokens` 按自己定价
   - **加价转售**：`platform_price = api_cost × markup_ratio`

---

## 📚 Token 机制对比

### V1 Token（独立额度模式）
```
User充值 → User.Quota（余额池）
  ↓
创建Token → 从User.Quota扣除，分配给Token.RemainQuota
  ↓
Token消费 → Token.RemainQuota独立扣减
  ↓
删除Token → RemainQuota退还User.Quota
```

**特点**：
- Token额度独立，互不影响
- 删除Token时剩余额度退还用户
- 支持模型限制（`model_limits`）和分组（`group`）— ⚠️ 数据存储已实现，运行时 enforcement 待完善
- 充值幂等（同一 `payment_id` 不会重复扣款）

### V2 Token（无限额度模式）
```
Platform生成Token → New API授权
  ↓
Token.UnlimitedQuota = true（无限额度）
  ↓
Platform查询消费流水 → 平台自己计费
```

**特点**：
- Token无额度限制
- New API仅记录消费流水
- 平台根据流水自己计费
- 平台用户自动获得大额初始余额（Trust Quota Bypass）

---

## 🚀 快速开始指南

### V1 个人用户快速开始（5分钟上手）

#### 1. 用户注册并充值
```bash
# 同步用户
curl -X POST "http://localhost:3000/api/user/external/sync" \
  -H "Content-Type: application/json" \
  -d '{
    "external_user_id": "user_001",
    "username": "testuser",
    "display_name": "测试用户",
    "email": "user@example.com"
  }'

# 充值 $50
curl -X POST "http://localhost:3000/api/user/external/topup" \
  -H "Content-Type: application/json" \
  -d '{
    "external_user_id": "user_001",
    "amount_usd": 50,
    "payment_id": "payment_123"
  }'
```

#### 2. 创建Token（分配$20额度）
```bash
curl -X POST "http://localhost:3000/api/user/external/token" \
  -H "Content-Type: application/json" \
  -d '{
    "external_user_id": "user_001",
    "token_name": "我的API密钥",
    "allocated_quota": 10000000,
    "expires_in_days": 365
  }'
```

> **注意**：`model_limits` 和 `group` 参数可在创建时传入并存储，但运行时模型白名单 enforcement 尚未完善，暂勿依赖此功能做访问控制。

#### 3. 使用Token调用LLM
```bash
curl -X POST "http://localhost:3000/v1/chat/completions" \
  -H "Authorization: Bearer sk-xxxxxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-chat",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

👉 **完整文档**：[V1 个人用户API文档](V1-External-User-API)

---

### V2 平台集成快速开始（3分钟上手）

#### 1. 授权平台Token
```bash
curl -X POST "http://localhost:3000/api/v2/external/tokens/authorize" \
  -H "Content-Type: application/json" \
  -d '{
    "platform_id": "asd",
    "token_key": "sk-abc123def456789xyz0123456789abcd",
    "metadata": {
      "platform_user_id": "user_123"
    }
  }'
```

**注意**：
- ✅ Token格式：`sk-{连续字符串}`（推荐32-48位字母数字）
- ❌ 禁止格式：`sk-2-xxx`（不能有额外的短横线）
- V2 Token自动获得**无限额度**（UnlimitedQuota=true）

#### 2. 查询平台消费流水
```bash
# 查询全部
curl "http://localhost:3000/api/v2/external/platforms/asd/logs?start_date=2026-04-01&end_date=2026-04-30"

# 按 token_key 筛选
curl "http://localhost:3000/api/v2/external/platforms/asd/logs?token_key=sk-abc123def456789xyz0123456789abcd"
```

👉 **完整文档**：[V2 平台Token API文档](V2-External-User-API)

---

## 📖 详细文档导航

### V1 个人用户API
- **文档**：[V1-External-User-API](V1-External-User-API)
- **核心接口**：
  1. `POST /api/user/external/sync` - 用户同步
  2. `POST /api/user/external/topup` - 用户充值（幂等）
  3. `POST /api/user/external/deduct` - 余额扣除
  4. `POST /api/user/external/token` - 创建Token（⚠️ model_limits 存储已实现，enforcement 待完善）
  5. `DELETE /api/user/external/:id/token/:token_id` - 删除Token（退还额度）
  6. `GET /api/user/external/:id/tokens` - Token列表
  7. `POST /api/user/external/token/verify` - Token验证
  8. `GET /api/user/external/:id/stats` - 用户统计
  9. `GET /api/user/external/:id/logs` - 消费记录
  10. `GET /api/user/external/models` - 模型列表和定价
  11. `DELETE /api/user/external/:id` - 注销用户

### V1 Callback回调功能（可选扩展）
- **文档**：[Callback-Feature](Callback-Feature)
- **使用场景**：下游平台需要实时接收消费通知

### V2 平台Token API
- **文档**：[V2-External-User-API](V2-External-User-API)
- **核心接口**：
  1. `POST /api/v2/external/tokens/authorize` - Token授权
  2. `GET /api/v2/external/platforms/:id/logs` - 平台消费流水（支持 token_key 筛选）

---

## Channel 采购信息（供给侧）

V1/V2 API 描述的是**需求侧**（用户和 Token 管理），采购信息描述的是**供给侧**（上游 channel 的成本、约束、配额）。

- **文档**：[Channel-Procurement-Schema](Channel-Procurement-Schema)
- **ADR**：[ADR-003: 采购 Schema 设计](ADR-003-Procurement-Schema)
- **核心接口**：
  1. `GET /api/internal/channels/procurement` - 获取所有 channel 采购信息
  2. `GET /api/internal/channels/:id/procurement` - 获取单个 channel 采购信息
- **鉴权**：admin token 或 IP 白名单
- **用途**：路由决策、对账、容量规划
- **实施计划**：[Epic-003: 采购集成](Epic-003-Procurement-Integration)

### 与 V1/V2 的交汇

```
LH 请求 → V1/V2 Token 鉴权 → New API 路由到 channel → logs 记录 channel_id
                                                              ↓
LH 对账 ← procurement 成本 × logs 消耗量 ← /api/internal/channels/procurement
```

---

## ❓ 常见问题 (FAQ)

### Q1: V1和V2可以同时使用吗？
✅ **可以**。两种模式完全独立，互不干扰。

### Q2: 如何选择V1还是V2？
```
你是否有自己的计费系统？
├─ 是 → 使用 V2 API（平台模式）
└─ 否 → 使用 V1 API（个人用户模式）
```

### Q3: 充值金额如何转换为quota？
```
$1 USD = 500,000 quota
$50 USD = 25,000,000 quota
$100 USD = 50,000,000 quota
```

### Q4: 输入和输出价格为什么不同？
大多数 LLM 提供商对输出 token 收费高于输入 token，因为输出需要更多计算资源。New API 通过**补全倍率**（completionRatio）表达这个价格差。例如 Claude 的补全倍率是 5，意味着输出价格 = 5 × 输入价格。

### Q5: 缓存是怎么计费的？
当请求命中 prompt cache 时：
- **缓存命中**：按 `cacheRatio` 折扣（Claude 0.1 = 90% 折扣，GPT-4o 0.5 = 50% 折扣）
- **缓存创建**：首次创建缓存时按 `cacheCreationRatio` 加价（Claude 1.25 = 25% 加价）
- **普通请求**：无缓存则按标准价格计算

### Q6: V2 平台如何根据 quota_cost 计算费用？
```
cost_usd = quota_cost / 500000
```
例如 `quota_cost: 9000` → `$0.018`

### Q7: 模型倍率和价格在哪里配置？
管理后台 → 运营设置中可以自定义：
- 模型倍率（modelRatio）、补全倍率（completionRatio）
- 分组倍率（groupRatio）、缓存倍率（cacheRatio）
- 按次计价模型价格（modelPrice）

所有倍率支持通过 API 动态更新。

---

## 🛠️ 开发资源

### 单元测试
```bash
# V1 + V2 全部测试（56 个子用例）
go test ./controller/ -v -timeout 60s
```

### 相关文档
- [ADR-001: 额度模型设计](ADR-001-Quota-Model)
- [ADR-002: 注销API设计](ADR-002-Deactivation-API)
- [ADR-003: 采购Schema设计](ADR-003-Procurement-Schema)
- [LH 集成指南](LH-Integration-Guide)
- [Channel采购Schema](Channel-Procurement-Schema)
- [Callback回调功能](Callback-Feature)
- [开发指南](Development-Guide)

---

*文档版本：v2.0*
*最后更新：2026-04-07*
