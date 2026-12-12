# CHANGELOG

## Unreleased

- 新增 `users/index.md`：用户模型——定义（认证唯一入口、只作操作人不持有资源）、属性（按 `model.User` 现状）、事件、`role_id` 系统角色与租户角色两轴、与租户的边界三条
- 新增 `tenants/user.md`：租户用户模型——定义（租户内的身份槽位，不设独立密码，操作人可换绑）、属性、事件、`role` 三级分工、`user_id` 与 `is_active` 的语义
- 新增 `tenants/index.md`：租户领域模型——定义（资源所有权单位与隔离边界）、属性（列表）、事件（创建 / 改名 / 改显示名 / 授撤所有者 / 封存 / 解封）、所有者（一对多、不分主次、至少保留一个、只能由 owner 发起）、`name` 与 `is_active` 的约束

## [0.1.0-alpha.1] - 2026-12-12

- 新增 `definitions/index.md`：命名规则（本领域概念名不加领域前缀）与 User、Tenant、TenantUser 定义
- `definitions` 概念拆分「关系与权力」：TenantUser 为租户的用户（可外部可内部，对租户资源默认无权限），新增 TenantMember（成员，治理权唯一候选集合）
- `definitions` 角色定级：角色改 owner / member / user 三级，新增「角色」节
- `definitions` 命名规则改「不加领域前缀」：AuthUser / AuthOrg / AuthOrgUser / AuthOrgMember → User / Tenant / TenantUser / TenantMember

## [0.1.0-beta.1] - 2026-12-12

### Added
- 新增用户领域模型文档，涵盖 email_verified、is_active、updated_at 等字段
- 新增租户用户模型文档
- 新增租户领域模型文档，说明模型定义与属性
- 补充租户规范的事件列表，包含授予/撤销所有者、改名等事件

### Changed
- 精简租户领域模型文档，仅保留定义与属性，移除已有实例章节
- 明确租户 name 可修改、id 不可修改，并在事件中补充改名事件
- 租户与所有者关系调整为一对多，并同步补充授予/撤销所有者事件
- 记录租户领域模型的整体变更
