# CHANGELOG

## Unreleased

- 新增 `definitions/index.md`：Auth 前缀命名规则与 AuthUser、AuthOrg、AuthOrgUser 定义
- `definitions` 概念拆分「关系与权力」：AuthOrgUser 改为组织的用户（可外部可内部，对组织资源默认无权限），新增 OrgMember（成员，治理权唯一候选集合）
- `definitions` 更名与角色定级：OrgMember → AuthOrgMember（对齐 Auth 前缀规则）；角色改 owner / member / user 三级，新增「角色」节
