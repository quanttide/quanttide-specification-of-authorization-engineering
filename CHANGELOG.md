# CHANGELOG

## Unreleased

- 新增 `tenants/index.md`：租户领域模型——定义（资源所有权单位与隔离边界）、判据（三条口径）、关系（User / TenantUser / TenantMember，成员归属逐条记录无继承）、字段（含不加的字段与理由）、`name` 与 `is_active` 的约束

## [0.1.0-alpha.1] - 2026-12-12

- 新增 `definitions/index.md`：命名规则（本领域概念名不加领域前缀）与 User、Tenant、TenantUser 定义
- `definitions` 概念拆分「关系与权力」：TenantUser 为租户的用户（可外部可内部，对租户资源默认无权限），新增 TenantMember（成员，治理权唯一候选集合）
- `definitions` 角色定级：角色改 owner / member / user 三级，新增「角色」节
- `definitions` 命名规则改「不加领域前缀」：AuthUser / AuthOrg / AuthOrgUser / AuthOrgMember → User / Tenant / TenantUser / TenantMember
