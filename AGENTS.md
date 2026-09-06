# AGENTS

本仓库为量潮科技规范文档库。AI 辅助撰写或修改文档时遵循以下约定。

## API 命名风格

涉及 API 端点的文档（含示例与规范条文），命名风格参考 Auth0（调研见 `quanttide-library-of-authorization` 仓库 `auth0/api-endpoints.md`）：

- 协议端点保持标准路径，落在根路径，不带版本前缀（如 `/oauth/token`、`GET /userinfo`）；
- 业务端点按资源分组归入独立前缀，不裸在根路径，不使用 `/api/v1` 之类的版本前缀；
- 不采用 Firebase / Google 的 `/v1` + `:action` 冒号自定义方法风格；
- 动作语义优先建模为可创建的资源（如 `POST /verification-codes`），而非动词路径。

完整规则见 `intro/api-endpoint.md`；本文与其冲突时以该文件为准。
