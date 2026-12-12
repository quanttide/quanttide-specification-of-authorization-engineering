# 租户用户

## 定义

租户用户是自然人在某个租户内的身份槽位：一个人在一个租户里只有一行，带一个角色。它记录的是「这个人和这条租户的关系」，不是人的账号本身。

认证始终走 User，租户用户不设独立密码。身份稳定，操作人可以换：人走，这一行不动，换绑即可；若把这一行与某个 User 写死，独立身份就只剩名字，耦合度与企业微信无异。

## 属性

- `id`——UUID 主键，不可改
- `tenant_id`——所属租户
- `user_id`——当前操作人，可换绑
- `role`——`user` / `member` / `owner`
- `is_active`——布尔，在职或离开
- `created_at`——创建时间
- `created_by`——创建者
- `updated_at`——最后修改时间
- `updated_by`——最后修改者

`(tenant_id, user_id)` 唯一：同一个人在同一条租户里不重复记两行，换角色改字段，不新增行。

## 事件

- `TenantUserCreated`——进入租户，带初始角色
- `TenantUserRoleChanged`——角色变更，带旧值与新值
- `TenantUserOperatorChanged`——换绑操作人，带旧值与新值
- `TenantUserDeactivated`——离开租户，`is_active` 置 `false`
- `TenantUserReactivated`——回到租户，`is_active` 置 `true`

## `role`

三级，权限递增，只有 `member` 与 `owner` 是治理角色：

- `user`——默认角色，无治理权，只见自己的东西
- `member`——日常管理：加成员、改成员资料、分配 `member` 及以下角色、租户内资源操作
- `owner`——只加租户本体：转让、停用与解封、改名、法人资料、授撤角色

`owner` 可以有一个或多个，不分主次；每个租户至少保留一个。

## `user_id`

`user_id` 是当前操作人，不是身份本身。换绑只改这一列，`id`、`role`、`created_at` 都不动，历史操作记录因此仍挂在这条租户用户上。

## `is_active`

- `true`——在职，按 `role` 行使权限
- `false`——已离开，行保留，权限失效，可回填复用

`false` 不是删除：删行会与「换绑不动行」的规则冲突，也让历史操作记录失去归属。
