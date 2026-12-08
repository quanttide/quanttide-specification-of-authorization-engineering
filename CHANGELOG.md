# CHANGELOG

## Unreleased

- 新增 `definitions/index.md`：Auth 前缀命名规则与 AuthUser、AuthOrg、AuthOrgUser 定义
- `definitions` 概念拆分「关系与权力」：AuthOrgUser 改为组织的用户（可外部可内部，对组织资源默认无权限），新增 OrgMember（成员，治理权唯一候选集合）
