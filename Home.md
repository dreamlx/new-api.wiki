# New API 二次开发文档

基于 [Calcium-Ion/new-api](https://github.com/Calcium-Ion/new-api) 的二次开发，集成外部用户管理系统。

## API 文档

| 文档 | 说明 |
|------|------|
| [API 总览](API-Overview) | 外部用户 API 统一入口 |
| [V1 API 规格](V1-External-User-API) | 用户+Token 模式，独立额度 |
| [V2 API 规格](V2-External-User-API) | 平台集成模式，无限额度 |
| [回调功能](Callback-Feature) | Token 消费回调（LH 集成） |
| [Channel 采购 Schema](Channel-Procurement-Schema) | 采购源描述协议 v0.2（供给侧） |
| [LH 集成指南](LH-Integration-Guide) | LH 平台正确集成路径（V1 + Callback + Internal） |
| [Token 额度迁移指南](Token-Quota-Migration-Guide) | Token 额度模型变更说明 |

## 架构决策记录 (ADR)

| ADR | 说明 |
|-----|------|
| [ADR-001: 额度模型](ADR-001-Quota-Model) | V1/V2 API 额度模型设计 |
| [ADR-002: 停用 API](ADR-002-Deactivation-API) | 外部用户停用策略 |
| [ADR-003: 采购 Schema](ADR-003-Procurement-Schema) | Channel 采购元数据设计 |
| [ADR-004: WiseModel 重建](ADR-004-WiseModel-Rebuild) | 独立模块迁移，不合并 Subscription |

## 产品规划 (Epic)

| Epic | 状态 | 说明 |
|------|------|------|
| [Epic-001: 外部用户系统](Epic-001-External-User) | ✅ 完成 | external_user_id 映射 + 7 个核心 API |
| [Epic-002: OpenID微信小程序](Epic-002-Wechat-Miniprogram) | ✅ 完成 | OpenID 优先匹配 + 多平台统一 |
| [Epic-003: 采购集成](Epic-003-Procurement-Integration) | 📋 规划中 | V2 扩展 + Internal API + 追溯字段 |

## 开发

- [开发指南](Development-Guide)

---

> 代码仓库: [dreamlx/new-api](https://github.com/dreamlx/new-api) | 旧代码备份: `legacy/main` 分支
