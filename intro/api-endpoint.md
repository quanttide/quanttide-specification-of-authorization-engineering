# API端点

本文定义量潮科技 HTTP API 端点的分类、命名与设计规范，适用于各服务的对外 API 设计与评审。

## 端点分类

端点按性质分为两类，分别遵循不同的规则来源：

- 协议端点：有权威规范的端点（如 OAuth 2.0、OIDC），路径保持规范定义的标准形态，规则以协议文档为准；
- 业务端点：无权威规范的业务功能端点，遵循本文的资源化命名与设计规则。

协议优先是本规范中优先级最高的一条：协议端点不做资源化改造，也不套用本文其余命名规则；协议端点的错误格式与状态码由对应协议约束，本文的状态码规则为合理例外。

业务端点与协议端点不得混入同一前缀。以量潮身份云(`qtcloud-auth`)为例：

- `/oauth/*`：协议端点，路径遵循 OAuth 2.0 / OIDC；
- `/admin/*`：运维管理端点，鉴权方式独立于业务；
- 裸资源路径（如 `/accounts`、`/verification-codes`）：业务端点。

## 资源化命名

业务端点用名词复数表示资源集合，用 HTTP 方法表达动作，不得将动作写进 URL：

- `GET /users`：列表；
- `POST /users`：创建；
- `GET /users/{id}`：详情；
- `PATCH /users/{id}`：部分更新；
- `DELETE /users/{id}`：删除。

反例：`POST /getUserInfo`、`POST /sms/send` 等把操作写进 URL 的 RPC 风格端点。

## 层级与嵌套

集合、成员、子资源的层级最多两层嵌套，超过时考虑拍平：

- `GET /accounts/{id}/roles`：可以；
- `GET /accounts/{id}/roles/{rid}/permissions`：应拍平为顶层资源或用查询参数过滤。

无嵌套语义的条件过滤用查询参数表达，如 `GET /users?status=active`，不得派生 `GET /active-users` 之类的专用端点。

## 动作端点

无法映射到 CRUD 的业务动作有两种建模方式：

- 指令资源法：把动作建模为可创建的资源，如「发送验证码」建模为 `POST /verification-codes`；
- 自定义方法法：采用冒号后缀（Google AIP-136），如 `POST /accounts/{id}:disable`，冒号避免与真正的资源路径混淆。

## 命名细节

- 路径全小写，多词用连字符 `-` 连接；
- 查询参数命名风格全 API 统一（snake_case 或 camelCase，不得混用）；
- 路径不带文件扩展名，内容格式由 `Accept` 与 `Content-Type` 协商；
- 顶层前缀按职责分组，一个前缀承载一类语义（见「端点分类」）。

## 状态码与幂等

- `GET`、`PUT`、`DELETE` 保持幂等语义，`POST` 不幂等；
- 创建成功返回 201 并附 `Location` 头；无响应体的成功操作返回 204；
- 业务端点的错误体结构全 API 统一；协议端点的错误格式（如 OAuth 的 `error` / `error_description`）以协议为准。

## 参考

- Google API Improvement Proposals：AIP-121（资源命名）、AIP-136（自定义方法）；
- Microsoft REST API Guidelines；
- RFC 6749 / OpenID Connect Core 1.0（协议端点）。
