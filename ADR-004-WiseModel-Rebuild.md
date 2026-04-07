# ADR-004: WiseModel 重建策略 — 独立模块 vs 复用上游 Subscription

**状态**: 已决策
**日期**: 2026-04-07
**决策者**: dreamlx

## 决策结果

**保持 WiseModel Package 为独立模块，从 legacy/main 迁移。不合并到上游 Subscription 体系。**

## 背景

上游 New API 新增了完整的 Subscription 体系（`model/subscription.go`），包含：
- `SubscriptionPlan` → `UserSubscription` 生命周期
- `PreConsumeUserSubscription` / `PostConsumeUserSubscriptionDelta` / `RefundSubscriptionPreConsume`
- `BillingSession` + `SubscriptionFunding` 原生集成
- 到期处理、周期性重置、分组升降级

WiseModel 有独立的 Package 体系（`model/wisemodel_package.go`），两者表面相似。需要决定重建时是否合并。

## 分析

### 核心差异：计费哲学

```
Subscription: 资金来源（FundingSource）
  用户购买 → UserSubscription.AmountUsed 直接扣减 → 不经过 user.Quota

WiseModel Package: 记账标签（Attribution Layer）
  平台充值 → user.Quota 增加 → 消费扣 user.Quota → Package 只做归因追踪
```

### 强行合并的问题

| 问题 | 说明 |
|------|------|
| Quota 回收失效 | Package 过期时需从 user.Quota 扣回，但 Subscription 从未扣过 user.Quota |
| BillingPreference 冲突 | WiseModel 用户若被识别为有 active subscription，会走 SubscriptionFunding 而非 WalletFunding |
| AmountTotal 语义不同 | Subscription 是硬上限，Package 只做记账 |
| FIFO 语义不同 | Subscription FIFO 选扣费源，Package FIFO 做归因展示 |
| 大量适配代码 | Points/Tokens 双模式、per-model 明细、is_free 概念、外部 package_id — 都需要扩展 Subscription |

### 独立迁移的优势

| 优势 | 说明 |
|------|------|
| 架构清晰 | Package = 记账层，Subscription = 资金层，职责分离 |
| 风险低 | legacy 代码已上线验证 |
| 侵入极小 | refactor 后只有 log.go 加 1 字段 + 1 行 context 读取 |
| 上游计费天然兼容 | WiseModel token (UnlimitedQuota=true) 走 BillingSession Wallet 路径 |
| 接口不变 | WiseModel 平台无需改动 |

### 上游 BillingSession 兼容性

legacy 的 WiseModel token 使用 `DeductUserQuota=true`，但上游已移除此字段。验证兼容性：

1. WiseModel token: `UnlimitedQuota=true` → token 级别检查跳过
2. WiseModel 用户无 active subscription → BillingSession fallback 到 Wallet
3. Wallet funding: `DecreaseUserQuota(userId, amount)` → 扣 user.Quota
4. **结果**：计费路径与 legacy 完全一致，无需 `DeductUserQuota` 字段

## 迁移计划

### 直接迁移（独立文件，零冲突）
- `model/wisemodel_package.go` — Package 模型 + FIFO 归因
- `model/wisemodel_package_test.go` — Package 测试
- `model/wisemodel_refactor_test.go` — Context 自动填充测试
- `controller/wisemodel_user.go` — 用户管理接口 1-5
- `controller/wisemodel_package.go` — 套餐包接口 6-7
- `middleware/wisemodel_package_check.go` — LLM 调用链中间件
- `router/wisemodel-router.go` — 专用路由

### 需要适配的
- `middleware/wisemodel_auth.go` → 替换为统一 `ExternalAPIAuth` 中间件（方案 C）
- `model/log.go` → Log struct 加 `WisemodelPackageId` 字段 + RecordConsumeLog 加 context 读取
- `controller/wisemodel_user.go` → 移除 `DeductUserQuota` 引用（已不需要）

### 不迁移的
- `scripts/` 下的运维脚本 — 按需手动迁移
- `docs/` 下的设计文档 — 已有 Wiki

## 修订历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 1.0 | 2026-04-07 | 初稿，决策保持独立模块 |
