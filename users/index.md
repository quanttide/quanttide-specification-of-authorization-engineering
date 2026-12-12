# 用户

## 定义

用户是自然人的账号，本领域认证层的唯一入口：口令、短信验证码与令牌签发都挂在它身上，令牌 `sub` 永远指它。

它是操作人，不是租户资源的所有者。资源、成员、账单全部落在租户上，用户只通过租户用户与某个租户建立关系；同一个人在多个租户里的身份各自成立，互不推导。

## 属性

- `id`——UUID 主键，不可改
- `username`——登录标识
- `email`——邮箱，可作登录与联系
- `email_verified`——邮箱是否已验证，换邮箱时置回 `false`
- `phone`——手机号，可作验证码登录
- `phone_verified`——手机号是否已验证
- `password_hash`——口令摘要，不存明文
- `nickname`——显示名
- `avatar`——头像
- `role_id`——系统角色，与租户角色分属两轴
- `is_active`——布尔，启用或停用
- `created_at`——创建时间
- `updated_at`——最后修改时间

## 事件

- `UserCreated`——账号创建
- `UserPasswordChanged`——口令变更
- `UserEmailVerified`——邮箱验证通过
- `UserPhoneVerified`——手机号验证通过
- `UserProfileChanged`——显示资料变更，带旧值与新值
- `UserDeactivated`——停用，`is_active` 置 `false`
- `UserReactivated`——重新启用，`is_active` 置 `true`

## `role_id`

系统角色只管平台运维端点，与租户角色是两轴：它不通吃任何租户，也不会因为持有系统角色而自动进入某个租户。代管由该租户的 owner 显式授予。

## `is_active`

- `true`——可用：能登录、能签发令牌、能访问受保护端点
- `false`——停用：登录一律拒绝（密码登录对外表现为 `invalid_grant`，验证码登录与已签出的令牌表现为 `account_disabled`），已有令牌立即失效，不等过期

停用不是删除：注销会带走操作记录与租户用户里的历史归属，而停用可以随时恢复。

## `updated_at`

任何改写账号的路径都要推进 `updated_at`：改口令、改资料、改角色、换邮箱、补手机验证。建号时 `updated_at` 与 `created_at` 同值。

## 与租户的边界

- 用户的存亡与租户无关：租户封存不影响账号，账号注销也不删除其在租户中的历史记录。
- 用户在租户内的一切权力只记在租户用户上：角色不写进令牌，由服务端回查判定。
- 认证只有一次，跨租户通用；租户用户不设独立密码。
