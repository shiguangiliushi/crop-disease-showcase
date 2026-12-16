# 代码导览（Code Map）

> 本仓库是**阅读型 showcase**：从完整主仓库节选了最能说明设计的模块与代表性测试。
> 不是完整可运行工程——缺权重、迁移、媒体、真实配置与部分前端资源；依赖也未全量引入。
> 完整测试与 CI 在完整主仓库运行（数字见 [TEST_REPORT.md](../TEST_REPORT.md)）。

## 1. 建议阅读顺序

1. [architecture.md](architecture.md) —— 先建立整体图景（三层 + 三条流程）
2. `backend/api/ai_service.py` + `api/leaves.py` + `api/views.py`（`DetectView`）—— 识别主链路
3. `backend/api/assistant/` —— 问答主链路（`orchestrator.py` → `retriever.py` → `prompts.py` → `guard.py`）
4. `backend/api/views_assistant_ops.py` + `models_assistant_ops.py` —— 系统助手的安全边界（可逆写 + 撤销）
5. `backend/api/{authentication,permissions,role_matrix,guest,media_sign}.py` —— 认证、授权、配额、媒体隐私
6. `backend/api/management/commands/{load_kb,attach_pest_images,apply_kb_en_additions}.py` —— 知识库与英文译稿校验
7. `frontend/src/views/{DetectView,AssistantView}.vue`、`src/utils/pdfReport.js`、`src/api/http.js` —— 前端核心交互
8. `mobile-uni/src/`、`ros2_ws/` —— 移动端与 ROS 2 接入
9. `docs/` 其余专题文档

## 2. 后端（`backend/`，节选）

| 目录/文件 | 说明 |
|---|---|
| `crop_disease_backend/settings.py` · `urls.py` | 配置（环境变量驱动、安全默认值）与路由总表 |
| `api/ai_service.py` · `leaves.py` · `pest_lookup.py` | YOLOv8 检测/分类封装、两段式逐叶流程、类名 → 词条映射 |
| `api/views.py` · `views_*.py` | 业务视图：认证、识别、历史、百科、社区、管理端、健康检查等（节选常用） |
| `api/models*.py` | 数据模型：用户/权限、词条与防治、识别记录、社区、助手会话、审计、Token、配额、模型版本 |
| `api/serializers*.py` | 序列化与字段校验 |
| `api/assistant/` | 问答框架：`orchestrator`、`retriever`、`prompts`、`guard`、`dosage`、`capability`、`llm`、`vision`、`service` |
| `api/assistant/agent/` | **系统助手**的 LangGraph Agent 层：`graph`（模型→工具→模型循环）、`model`、`prompts`、`runner`、`state`、`tools` |
| `api/assistant/ops/` | **系统助手**的运维工具与安全边界：`actions`（只读/可逆写白名单）、`intent`、`pending`（确认）、`undo`（撤销）、`evidence`、`verify`、`redact`、`tools`、`orchestrator` |
| `api/views_assistant*.py` | 问答接口、会话、管理端质量与**系统助手**（ops ask/undo/stats）|
| `api/authentication.py` · `permissions.py` · `role_matrix.py` | Token/游客认证、对象级权限、角色与模块矩阵 |
| `api/guest.py` · `models_guest.py` | 游客配额（DB 原子扣减）|
| `api/media_sign.py` · `storage_private.py` · `views_media.py` | 私有媒体签名与访问控制 |
| `api/image_validation.py` · `image_quality.py` | 上传校验与图片质量 |
| `api/captcha.py` · `middleware_security.py` · `audit.py` · `auth_events.py` · `sensitive.py` | 验证码、安全响应头、审计、认证事件、敏感词 |
| `api/metrics.py` · `views_metrics.py` | Prometheus 指标 |
| `api/management/commands/`（节选）| `load_kb`、`attach_pest_images`、`apply_kb_en_additions`、`register_model_version`、`check_model_labels`、`assistant_eval`、`add_detailed_pests` 等 |
| `api/tests_*.py`（节选 27 个）| 授权/越权、媒体隐私、助手、检测、知识库、系统助手、游客、指标等代表性测试 |
| `.env.example` · `.env.production.example` | 配置模板（全部占位符，无真实密钥）|

**未包含**（在主仓库）：`api/migrations/`（280+ 迁移）、`api/newmodels/` 与 `api/models/` 权重（`.pt`）、
`api/tests.py`（1309 项的主测试文件）、全部管理命令/视图、`scripts/`（训练数据盘点/试点脚本）、内部运维命令与备份脚本。

## 3. 前端（`frontend/`，节选）

| 目录/文件 | 说明 |
|---|---|
| `src/views/`（节选 19 个）| 农户端：首页/登录/注册/识别/历史/问答/百科/详情/关于/帮助/隐私/条款；管理端：仪表盘/健康/助手/质量/用户/模型版本 |
| `src/api/`（节选 19 个）| `http.js` 封装（Token、错误、媒体 URL 规范化）+ 各域 API |
| `src/stores/` | `auth`、`opsAssistant`、`user`（Pinia）|
| `src/router/` | 路由与守卫（登录态、管理端权限、功能开关）|
| `src/utils/` | `pdfReport.js`（jsPDF+html2canvas 中文报告）、`richText.js`、`mediaUrl.js`、`localized.js`、`markdown.js`、`inlineText.js`、`image.js`… |
| `src/i18n/` | `messages.js` 中英词条与 i18n 初始化 |
| `src/components/`（节选 15 个）| 布局、拍照、图谱、游客条、语言切换、富文本、报告弹窗等 |
| `src/**/__tests__/`（节选 14 个）| Vitest 单测样例 |
| `package.json` · `vite.config.ts` · `vitest.config.ts` · `tsconfig*.json` | 构建与测试配置 |
| `.env.example` | 前端环境变量模板（`VITE_API_BASE_URL`、功能开关，无真实值）|

**未包含**：`src/assets/`（图标/字体/图片等 2.9 MB 媒体）、`src/views/` 其余页面、部分 api/utils、E2E 测试与 `public/`（站点图标/robots/sitemap 等 PWA 资源）。

## 4. 移动端与机器人

- **`mobile-uni/`**（uni-app，Vue 3 + Vite）：`src/pages/*`（登录/识别/结果/历史/百科/我的/反馈/通知/设置…）、`src/api/*`、`src/utils/{request,api,image,offlineQueue,shareCard,config}.js`、`src/stores/auth.js`、`src/i18n/`、`manifest.json`/`pages.json`（应用与路由配置，appid 留空）。另一份 `mobile/`（Vue 3 + Vant 的 H5 版）与打包/发布脚本未包含。
- **`ros2_ws/`**：`crop_disease_ros/{detector_node,backend_client}.py`、launch 与参数（`backend_url`/`backend_token` 默认留空）、`package.xml`。

## 5. 文档节选说明

`docs/` 下的专题文档（接口、模型、助手、权限、知识库、游客、模型探索等）来自主仓库并已脱敏：
- 个人路径、真实域名/IP、联系方式、云桶/账号已替换为占位符；
- 指向内部文档（部署/运维/备份/变更记录等）的引用已改为中性描述或普通文本；
- 内部批次编号（"第 N 批"）保留，用于说明设计动机与踩坑背景。

## 6. 想复现完整运行需要什么

完整主仓库额外包含：模型权重（`api/newmodels/best.pt` 随主仓库；`best_plantdoc17.pt` 等不在 git）、`api/migrations/`、完整 `api/` 与 `frontend/src/`、`mobile/`、`public/` 静态资源、测试数据生成与部署配置。若需本地跑通，按私有仓库的部署文档准备环境变量与权重，并执行迁移与数据初始化命令。
