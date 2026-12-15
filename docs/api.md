# 接口文档（API）

> 基线：`/api/` 前缀；完整接口清单以 [openapi.yaml](openapi.yaml)（151 条 path，由代码生成）为准。
> 本文是**接入概览**：认证、约定、分域端点、示例与错误码。生成方式与已知缺口见 [openapi-guide.md](openapi-guide.md)。

## 1. 认证与身份

| 身份 | 获取方式 | 请求头 | 说明 |
|---|---|---|---|
| 注册用户 | `POST /api/login/` | `Authorization: Token <key>` | 登录返回 Token（含过期时间，可配置；设备 Token 带 TTL）|
| 游客 | `POST /api/guest/session/` | `Authorization: Token <guest-key>` | 免登录试用；识别 3 次/天、提问 5 次/天（按来源 IP，DB 原子扣减），用尽返回 `402` |
| 管理端 | 同上（`ADMIN`/`EDITOR`）| 同上 | 管理接口在 `/api/admin/` 下，按角色与模块授权；`/api/schema/`、`/api/docs/` 仅管理员 |

- 认证类：`authentication.py` 支持用户 Token 与游客 Token；`check-auth/` 用于前端启动时恢复登录态。
- 权限：`permissions.py` + `role_matrix.py`；管理端与对象级归属校验在各自视图内完成（见 [rbac.md](rbac.md)、[authz-test-matrix.md](authz-test-matrix.md)）。
- 私密媒体**不通过 Header**，而是用签名 URL：`/media/<path>?sig=<hmac>&exp=<unix>`（默认 1 小时）；无签名/过期返回 403/404（`media_sign.py`、`views_media.py`）。

## 2. 通用约定

- **格式**：请求/响应 JSON（上传为 `multipart/form-data`）；编码 UTF-8；时间 ISO 8601（+08:00）。
- **分页**：列表接口用 `page` / `page_size`（见 `pagination.py`），响应含 `count`、`next`、`previous`、`results`。
- **错误**：使用标准 HTTP 状态码；响应体为 JSON。常见形态：
  - `{"detail": "…"}`（认证失败、限流、权限不足、对象不存在）；
  - 字段校验：`{"field": ["…"]}`（如 `captcha_code`）；
  - 业务错误：`{"error": "…"}` 或 `{"message": "…", "code": "…"}`（如登录失败、配额用尽、图片校验失败）。
  - 业务错误码以实际响应为准；`402` = 游客额度用尽，`429` = 触发限流（应用或 Nginx 层）。
- **限流**（DRF 作用域 + Nginx 双层，见 `settings.py` / `permissions.py`）：

| scope | 限制 | scope | 限制 |
|---|---|---|---|
| `login` | 10/min（同 IP）| `register` | 20/hour |
| `captcha` | 20/min | `password_reset` | 10/hour |
| `guest_session` | 2/min | `detect` | 10/min |
| `ros_detection` | 7200/hour | `username_check` | 60/min |
| `cancel_deletion` | 10/min | `user` / `anon` | 1200/hour / 300/hour（兜底）|

  另有登录失败 5 次锁定 15 分钟、图片验证码（注册/登录/找回密码）；识别/游客接口在 Nginx 层另有精确限速。
- **上传限制**：业务上限 5 MB（`image_validation.py`），Nginx 放宽到 12 MB 以容纳 multipart；校验类型、大小、可解码性。

## 3. 端点总览（按域）

> 完整签名/字段见 `openapi.yaml`；下表为**主要端点**。

### 3.1 认证与账号

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/api/captcha/` | 获取图形验证码 `{captcha_id, image, expires_in}` |
| POST | `/api/register/` | 注册（`username`、`password`、`email`、`captcha_id`、`captcha_code`…）|
| POST | `/api/login/` | 登录（`username`、`password`、`captcha_id`、`captcha_code`）→ Token |
| POST | `/api/logout/` | 退出（吊销当前 Token）|
| GET | `/api/check-auth/` | 当前登录态/用户信息 |
| POST | `/api/guest/session/` | 创建游客会话（返回游客 Token 与额度）|
| GET | `/api/guest/quota/` | 查询剩余识别/提问次数与重置时间 |
| GET | `/api/users/check-username/` | 用户名可用性 |
| POST | `/api/password-reset/` · `/api/password-reset/confirm/` | 找回密码（邮件链接，2 小时有效）|
| POST | `/api/users/me/delete/` · `/api/users/me/cancel-deletion/` | 注销申请（冷静期）/ 撤销注销 |

### 3.2 识别与记录

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/api/detect/` | 叶片识别：`multipart` 字段 `image`；可选 `crop_type`（作物提示，降低误判）。返回逐叶结果、病害名、置信度、标注图签名 URL |
| GET | `/api/detection-history/` | 我的识别记录（分页、筛选）|
| GET/DELETE | `/api/detection-history/<id>/` | 记录详情 / 删除 |
| GET | `/api/detection-history/export-excel/` | 导出 Excel |
| POST | `/api/detection-history/clear-all/` | 清空我的记录 |
| POST | `/api/upload/image/` | 富文本/帖子图片上传（返回 URL）|
| GET | `/api/statistics/` | 识别统计 |

**识别响应（示意）**

```json
{
  "id": 123,
  "detection_result": "番茄晚疫病",
  "confidence": 0.93,
  "disease_info": {"english_identifier": "tomato_late_blight", "name": "番茄晚疫病"},
  "leaves": [
    {"index": 1, "disease": "番茄晚疫病", "confidence": 0.93, "bbox": [x1, y1, x2, y2], "annotated": true}
  ],
  "annotated_image": "https://www.example.com/media/detection_uploads/annotated_xxx.jpg?sig=…&exp=…",
  "image": "https://www.example.com/media/detection_uploads/xxx.jpg?sig=…&exp=…",
  "prevention_methods": [{"category": "农业防治", "measure": "…"}],
  "model_version": "v1.0-yolov8n-39cls"
}
```

> 字段名以实际代码/OpenAPI 为准（逐叶结果字段随版本演进）；图片 URL 为**签名 URL**，过期需重新获取。

### 3.3 病害百科与知识库

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/api/pests/` | 词条列表（支持作物/类型/关键词筛选；含中英、模型可识别标记）|
| GET | `/api/pests/<english_identifier>/` | 词条详情（症状、规律、7 维防治、来源、修订说明）|
| GET | `/api/pests/hot/` · `/api/pests/recent/` | 热门 / 最近词条 |
| GET | `/api/pest-types/` · `/api/preventions/` | 类型与防治数据 |
| GET | `/api/pests/offline-pack/` | 移动端离线包 |
| POST | `/api/pests/import/` | 管理端批量导入词条（需权限）|

### 3.4 智能问答（农户端）

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/api/assistant/ask/` | 提问：`{question, session_id?}`（可带 `image` 锚点，图不落盘）→ 答案 + 引用 + 边界提示 |
| POST | `/api/assistant/ask/stream/` | 同上的 SSE 流式版本（逐字返回）|
| GET | `/api/assistant/suggestions/` | 推荐问题 |
| GET | `/api/assistant/sessions/` · `/sessions/<id>/` | 我的会话列表 / 详情 |
| POST | `/api/assistant/messages/<pk>/feedback/` | 回答反馈（有用/无用/原因）|
| POST | `/api/assistant/sessions/<id>/escalate/` | 转人工（写入专家咨询）|

**提问示例**

```bash
curl -X POST https://www.example.com/api/assistant/ask/ \
  -H "Authorization: Token <key>" -H "Content-Type: application/json" \
  -d '{"question": "番茄晚疫病用什么药？安全间隔期多久？", "session_id": 12}'
```

回答中的 `citations` 对应知识库词条编号；问题涉及模型/知识库覆盖不到的病害时，会给出**能力边界提示**而不是编造。

### 3.5 管理端（`/api/admin/` 或 `/admin/` 页面调用）

- 仪表盘/统计：`/api/admin/dashboard/`、新闻/样本统计等；
- 用户管理：列表、停用/恢复、角色与模块授权、重置链接、注销处置；
- 内容管理：帖子/评论/举报、论坛版块、新闻、反馈流转、敏感词；
- 百科：词条 CRUD、批量导入、配图挂载（`attach_pest_images`）、翻译；
- 系统：`/api/admin/health/`（系统健康与模型指标）、操作审计、`/api/admin/model-versions/`（登记/激活）、阈值与站点配置；
- 助手质量：`/api/admin/assistant/stats/`、`/turns/`、反馈；
- **系统助手**：`POST /api/admin/assistant/ops/ask/`（及 `/stream/`）、`POST /api/admin/assistant/ops/undo/`、`/stats/`。

> 管理端权限与对象级归属规则见 [rbac.md](rbac.md)，越权用例见 [authz-test-matrix.md](authz-test-matrix.md)。
> 具体路径与字段以 `openapi.yaml` 及 `urls.py` 为准。

### 3.6 健康、模型与设备

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/api/health/` | 探活：进程、数据库、缓存、模型加载状态；`?deep=true` 追加迁移与模型文件检查 |
| GET | `/api/model-version/` | 当前线上模型版本名、训练日期、类别数、核心指标（匿名可读）|
| GET | `/api/metrics` | Prometheus 文本指标；生产设置 `METRICS_TOKEN` 后需 `?token=` 或 Bearer |
| POST | `/api/ros/detection/` | ROS 2 节点回传识别结果（Token 认证，独立限流）|
| GET | `/api/ros/pests/` | ROS 端词条名表（类名 → 中文名/防治）|

### 3.7 社区与内容（摘要）

论坛 `/api/forums/*`（版块/帖子/评论/点赞收藏）、专家咨询、通知 `/api/notifications/*`、私信、日历与提醒 `/api/calendar/*`、反馈 `/api/feedback/*`、公告、关注/粉丝等。详见 `openapi.yaml` 与 `views_*.py`。

## 4. 错误码速查

| 状态码 | 含义 | 常见场景 |
|---|---|---|
| 400 | 参数/业务校验失败 | 缺图片、图片不合格、验证码错误、字段非法 |
| 401 | 未认证 / Token 失效 | 未带 Token、Token 过期、游客会话失效 |
| 402 | 游客额度用尽 | 当天识别 3 次 / 提问 5 次已用完 |
| 403 | 无权限 / 媒体签名无效 / 账号不可用 | 普通用户访问管理端、编辑员越模块、无签名访问私有媒体 |
| 404 | 资源不存在（含"无权访问时按不存在处理"）| 他人的会话/记录、已删除词条 |
| 409 / 422 | 冲突/状态不允许 | 重复用户名、重复操作、状态机不允许 |
| 429 | 触发限流 | 登录/识别/游客接口超过阈值（Nginx 也会返回 429）|
| 500 | 服务端异常 | 未预期错误（会记录日志并进入错误指标）|

## 5. 安全与隐私相关

- 认证/权限/限流/验证码/审计/媒体签名的设计说明见 [security.md](security.md)；
- OpenAPI 在线文档（`/api/schema/`、`/api/docs/`）**仅管理员可见**；
- 已在 CI 中做安全静态检查与越权测试矩阵回归（见 [TEST_REPORT.md](../TEST_REPORT.md)）。
