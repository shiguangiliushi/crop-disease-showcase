# 安全设计

> 本文说明系统在**应用层**的安全设计（认证、授权、隐私、反滥用、审计）。
> 面向公开展示，**不包含**部署环境、服务器信息、真实配置与运维控制（这些只在私有仓库）。
> 关键实现可对照 `backend/api/{authentication,permissions,role_matrix,guest,media_sign,storage_private,image_validation,captcha,middleware_security,audit,auth_events,sensitive}.py`。

## 1. 认证（Authentication）

| 机制 | 说明 | 实现 |
|---|---|---|
| 用户 Token | 登录签发，请求带 `Authorization: Token <key>`；支持**过期时间（TTL）**与设备维度 Token；退出/改密/重置密码时吊销 | `authentication.py`、`models_token.py`、`views.py`（登录/退出）|
| 游客 Token | `POST /api/guest/session/` 创建，绑定来源 IP/设备；额度用尽或会话失效即不可用 | `views_guest.py`、`guest.py` |
| 图形验证码 | 注册、登录、找回密码前校验；一次性、带 TTL；独立限流 | `captcha.py` |
| 登录失败锁定 | 连续失败 5 次锁定 15 分钟；错误提示区分"密码错/已锁定"但不泄漏账号是否存在 | `views.py`、`models.py` |
| 密码策略 | 最小长度/复杂度校验（服务端统一）；PBKDF2 加盐哈希存储 | `password_policy.py`、Django 密码哈希 |

## 2. 授权（Authorization / RBAC + 归属）

- **角色**（`role_matrix.py`）：

| 角色 | 权限 |
|---|---|
| `ADMIN` | 全权：管理端三个能力（内容/用户/系统）+ 5 个内容模块 |
| `EDITOR` | 仅 `CONTENT`，且**只限被勾选的模块**（review/forum/news/pests/feedback）；不能碰账号与他人数据 |
| `USER` | 普通用户：仅农户端自身功能；进不了管理后台 |
| `GUEST` | 游客：只读 + 受限试用（识别 3 次/天、提问 5 次/天）；发帖/反馈/私信一律 403 |

- **管理端**：接口层统一校验"是否管理员/是否具备该模块授权"；**模块授权**与角色分离，支持细粒度勾选。
- **对象级归属**：识别记录、会话、消息、私信、草稿、反馈、通知等一律按 `owner == request.user` 校验；**无权访问时按不存在处理（404）**，不泄漏对象存在性（如 `session_id` 非本人 → 当不存在）。
- **越权测试矩阵**：接口 × 角色/归属的用例表见 [authz-test-matrix.md](authz-test-matrix.md)，对应测试在 `tests.py` 等模块中回归。

## 3. 隐私与媒体访问

- **哪些媒体是私有的**：识别图（`detection_uploads/`、`detection_history/`）、反馈截图（`feedback_images/`）、助手/咨询图、头像等用户上传目录。
- **签名 URL**：`SignedMediaStorage` 在生成 URL 时自动附加 `?sig=<HMAC-SHA256>&exp=<unix>`；默认 TTL **3600 秒**；服务端 `MediaView` 校验路径、签名与过期时间（`media_sign.py`、`views_media.py`、`storage_private.py`）。
- **无签名**：返回 403/404（不会回退到公开直出）；Nginx 对私有媒体前缀反代到后端，不做静态直出。
- **公开媒体**：词条配图等非隐私图片单独规则；配图本身不随公开仓库分发（见 [image-provenance.md](image-provenance.md)）。
- **图片校验**：体积 ≤ 5 MB（业务层）、MIME/魔数/可解码性检查、尺寸限制、重编码存储；防止伪装文件与超大图 DoS（`image_validation.py`、`image_quality.py`）。
- **上传约束**：识别/上传接口独立限流；游客上传受配额约束。

## 4. 反滥用与限流

- **双层限流**：
  - Nginx：对识别、游客会话、登录等**精确路径**按 IP 限速（超出返回 429）；
  - Django：DRF 作用域限流（`login 10/min`、`register 20/h`、`captcha 20/min`、`detect 10/min`、`guest_session 2/min` 等，见 [api.md](api.md#2-通用约定)）。
- **游客配额**：识别 3 次/天、提问 5 次/天，按来源 IP 每日重置；**DB 原子扣减**（`UPDATE … WHERE < 上限`），多 worker 下不会超发；用尽返回 402 并引导注册（`guest.py`、`models_guest.py`）。
- **验证码与锁定**：见第 1 节。
- **敏感词**：发帖/评论/反馈等内容进入敏感词过滤；管理端可处置并保留追溯（`sensitive.py`、管理端内容页）。
- **输入防护**：富文本白名单净化（`utils_html.py`、前端 `richText.js`）；富文本图片仅允许站内/白名单域名；前端 CSP 与 `nosniff` 等响应头（`middleware_security.py` + 接入层）。

## 5. 传输与浏览器侧

- 同源部署 + HTTPS；Cookie（如用于会话）设置 `HttpOnly`、`Secure`、`SameSite=Lax`（配置项可覆盖）；
- 安全响应头：`Content-Security-Policy`（默认源限制 + 禁止被嵌入）、`X-Frame-Options`、`X-Content-Type-Options`、`Referrer-Policy`、`Permissions-Policy`、`HSTS`（`middleware_security.py` 与接入层）；
- CORS：**白名单**制；生产禁止 `CORS_ALLOW_ALL_ORIGINS`（代码层兜底：DEBUG=False 时强制关闭，避免环境变量误设）；
- 前端不把 Token 拼进 URL；不信任前端传入的归属/角色字段。

## 6. 审计与可观测

- **认证事件**：登录成功/失败、注册、锁定、找回密码等写入 `AuthEvent`（含时间、来源 IP、UA、设备标识），管理端可查；
- **管理操作审计**：用户/内容/词条/配置等写操作写 `AdminAuditLog`（操作人、时间、对象、动作、来源 IP、详情），只读可查；
- **系统助手**：每次工具调用/写操作/撤销都落库（证据与前后快照），见 [assistant-ops.md](assistant-ops.md)；
- **指标**：请求计数/耗时/错误、最近 24h 识别量、最近 5 分钟登录失败、媒体文件数、磁盘水位等（`metrics.py`；`/api/metrics` 可加 Token 保护）。

## 7. 已知取舍与边界（如实说明）

- **Token 存于前端本地存储**（而非 httpOnly Cookie）：换取移动端/多端通用与简单鉴权；风险通过"短 TTL + 可吊销 + 富文本净化 + 图片域名白名单 + CSP"压低；如安全要求更高可改 Cookie 会话 + CSRF（需改造鉴权流程）。
- **对象不存在 vs 无权**：统一按 404/空结果处理，避免泄漏存在性，但会牺牲"明确提示无权限"的体验。
- **E2E/前端无法阻止全部客户端篡改**：所有授权、配额与校验都在服务端执行。
- **演示环境与生产差异**：本仓库不包含部署配置、运维控制与安全加固清单；生产环境应按实际威胁模型另行加固（WAF、IP 访问控制、密钥轮换、依赖升级、日志留存等）。
- **农业用药安全**：助手在涉及用药时要求带"以当地植保站当期防治方案为准"提示，并对用药字段做代码侧校验；系统不替代植保专业判断。
