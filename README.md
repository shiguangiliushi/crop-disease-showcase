# 智能农作物叶片病虫害识别系统

**Crop Disease Recognition System** · 精简导读版（脱敏展示仓库）

> 面向农户与农技人员的 Web / 移动端应用：上传一片叶子的照片，得到**病害名、置信度、逐叶标注框**与可执行的防治建议；识别结果可继续追问 AI 助手，答案只来自站内知识库并给出引用。配套管理后台覆盖词条、用户、内容、审计与助手质量。

> **完整源码**：[shiguangiliushi/crop-disease-system](https://github.com/shiguangiliushi/crop-disease-system)（主仓库现已公开：完整应用代码、测试、CI、界面截图、1 份 39 类分类权重与全部公开技术文档；部署运维脚本/内部文档仍不公开）。本仓库是它的**精简导读版**：只节选**关键代码、架构说明、接口文档、测试报告与脱敏后的技术文档**，**不能一键运行**，用于快速阅读与评估。

---

## 目录

- [功能概览](#功能概览)
- [系统架构](#系统架构)
- [技术栈](#技术栈)
- [工程亮点](#工程亮点)
- [仓库结构](#仓库结构)
- [接口文档](#接口文档)
- [测试与质量](#测试与质量)
- [文档索引](#文档索引)
- [范围与脱敏说明](#范围与脱敏说明)
- [许可与声明](#许可与声明)

---

## 功能概览

| 端 | 模块 | 能力 |
|---|---|---|
| 农户 | **病虫害识别** | 拍照/上传 → YOLOv8 叶片检测 → 逐叶病害结论与置信度；中文标注图；可下载 PDF 报告 |
| 农户 | **智能问答** | 只依据站内知识库作答、带引用编号；查不到就明说；流式输出；可上传叶片图作锚点（图不落盘）；多轮会话与反馈 |
| 农户 | **病害百科** | 65 条词条（53 种病害 + 12 种健康作物）、7 个维度、中英双语、来源与修订说明、配图 |
| 农户 | **识别历史 / 预警 / 日历** | 历史记录分页/详情/删除/导出；当期高发病害；农事任务与提醒 |
| 农户 | **社区** | 论坛（发帖/评论/点赞收藏/草稿/置顶加精）、专家咨询、私信、通知、举报 |
| 游客 | **免登录试用** | 每天 3 次识别 + 5 次提问（按来源 IP；服务端口径的原子配额，次日重置）|
| 管理 | **内容 / 用户 / 百科 / 反馈** | 帖子·评论·举报审核与追溯；用户停用/恢复/角色授权/注销冷静期；词条增删改与批量导入；反馈流转与训练样本导出 |
| 管理 | **系统 / 助手质量** | 操作审计（只读）；系统健康与 14 天趋势；助手质量看板（引用支撑率、拒答率、耗时）；模型版本登记与切换 |
| 管理 | **系统助手** | 自然语言查状态 + 代执行**可逆**操作（带确认/撤销状态机与审计）|
| 设备 | **ROS 2 桥接** | `rclpy` 节点订阅相机图像 → 本地 YOLOv8 推理 → 可选回传后端入库 |

## 系统架构

![系统架构](docs/assets/architecture.svg)

- 逻辑分层与请求流见 [docs/architecture.md](docs/architecture.md)：**客户端 → Nginx 接入层 → Django REST API → 识别 / 助手 / 知识库 → SQLite + Redis + 媒体存储 + 外部 LLM/翻译 API**。
- 关键设计：同源部署（Web 端与 API 同域，避免 CORS 与 Cookie 复杂度）；识别与问答均为**服务端**逻辑；私有媒体走**签名 URL**；管理端与农户端共用一套 API 但按角色/归属做对象级鉴权。

## 技术栈

| 层 | 选型 |
|---|---|
| 后端 | Python 3.11 · Django 5.2 · Django REST Framework · drf-spectacular（OpenAPI）· Graph/流式 SSE · SQLite（生产可换）· Redis（缓存/限流计数） |
| 识别 | Ultralytics YOLOv8n（检测 17 类 + 分类 39 类两段式）· OpenCV · Pillow · 文泉驿正黑（标注图中文） |
| 助手 | 兼容 OpenAI 协议的自定义 LLM 客户端（可切换供应商）· 知识库检索 + 引用 + 守卫 + 用药字段校验 |
| 前端 | Vue 3 · Vite · Element Plus · Pinia · Vue Router · vue-i18n · jsPDF + html2canvas（PDF 报告）· Playwright（E2E）|
| 移动端 | Vue 3 + Vant（H5）；**uni-app** 一套代码出 H5 / 微信小程序 / App（相机、离线队列、分享卡）|
| 机器人 | ROS 2（rclpy）节点 |
| 质量 | Django Test（1677 项）· Vitest（290 项）· Playwright · Ruff · ESLint/oxlint · GitHub Actions · pip-audit / npm audit |

## 工程亮点

- **两段式识别**：`best_plantdoc17.pt`（PlantDoc 17 类，逐叶定位 + 类别）+ 39 类分类模型（整图/复核）——检测与判型解耦；训练与选型依据见 [docs/model.md](docs/model.md)。
- **知识库可溯源**：65 条词条每条带 `scientific_name`、`host_crop`、`sources`、`calibration_notes`；中英双语覆盖 **65/65 名称、症状、规律，325/325 防治**；`apply_kb_en_additions` 写库前做**完整性 + 无中文残留 + 数字对齐**三重校验（剂量/安全间隔数字漏一个都不放过）。
- **助手不是"能聊天的模型"**：只依据检索到的词条作答并附引用编号；覆盖不到的病害给明确边界提示；用药字段做代码侧校验；拒答/降级/异常都有可观测指标；评测集 + 黄金问题回归。
- **系统助手的安全边界**：只读查询 + 白名单内的**可逆**写操作；确认 → 执行 → 可撤销状态机；写前快照与审计；不可逆操作直接拒绝。
- **权限与越权**：4 类角色（ADMIN/EDITOR/USER/GUEST）+ 5 个管理模块 + 对象级归属校验；越权用例矩阵见 [docs/authz-test-matrix.md](docs/authz-test-matrix.md)。
- **媒体隐私**：识别图、反馈图、助手图等私有媒体使用 **HMAC 签名 URL**（默认 1 小时）；无签名 403/404；`SignedMediaStorage` 自动签名，前端统一规范化。
- **反滥用**：图片验证码 + 登录失败锁定 + 双层限流（Nginx 精确限速 + DRF 作用域限速）+ 游客配额按 DB 原子扣减（不依赖进程内缓存）。
- **移动端工程化**：uni-app 覆盖登录/识别/结果/历史/我的/反馈/通知等；离线队列 + 弱网重试；图片压缩与上传约束；条件编译处理 App 专属"服务器地址"。
- **端到端质量**：后端 1677 测试 / 前端 290 测试 / E2E 10 个 spec；CI 三 job（后端、前端、文档门禁；配置见 [docs/ci-workflow.yml](docs/ci-workflow.yml)，在完整主仓库运行）见 [TEST_REPORT.md](TEST_REPORT.md)。

## 仓库结构

```text
crop-disease-showcase/
├── README.md                 本文件
├── TEST_REPORT.md            测试报告（数字、分层、方法、局限）
├── NOTICE.md                 第三方依赖与数据来源声明
├── LICENSE                   AGPL-3.0
├── docs/                     架构 / 接口 / 模型 / 助手 / 权限 / 知识库 / 测试…
│   ├── architecture.md       架构与关键流程（含架构图）
│   ├── api.md                接口文档（认证、约定、端点总览、示例）
│   ├── openapi.yaml          OpenAPI 3.0 规范（151 条 path）
│   ├── model.md              模型训练、两段式识别、指标与版本登记
│   ├── assistant-rag.md      农户智能问答框架
│   ├── assistant-ops.md      管理端系统助手框架
│   ├── rbac.md / authz-test-matrix.md   角色权限与越权测试矩阵
│   ├── knowledge-base.md     知识库入库与校验
│   ├── guest-trial.md        游客试用方案
│   ├── model/                开放词汇探索 / 数据缺口盘点 / 采集标注规范
│   └── ci-workflow.yml       完整主仓库的 CI 配置（仅供参考，不在此仓库运行）
├── backend/                  关键后端代码（Django，节选）
│   ├── crop_disease_backend/ 设置与路由
│   └── api/                  模型、序列化器、视图、AI 服务、助手、鉴权、媒体签名、命令与测试节选
├── frontend/                 关键前端代码（Vue 3 + Element Plus，节选）
├── mobile-uni/               uni-app 移动端（H5 / 小程序 / App，节选）
├── ros2_ws/                  ROS 2 检测节点
└── TEST_REPORT.md · NOTICE.md · LICENSE
```

> 入口文件与阅读顺序、哪些代码被省略（迁移、权重、管理命令全量、内部工具等）见 [docs/code-map.md](docs/code-map.md)。

## 接口文档

- 概览与约定：[docs/api.md](docs/api.md)（认证头、错误码、限流、主要端点、检测/问答/登录示例）
- 机器可读规范：[docs/openapi.yaml](docs/openapi.yaml)（OpenAPI 3.0，151 条 path；由 `drf-spectacular` 从代码生成）
- 生成与使用说明：[docs/openapi-guide.md](docs/openapi-guide.md)
- 认证：`Authorization: Token <key>`（登录后签发；含设备 Token 与 TTL）或游客会话；管理端接口要求 `ADMIN/EDITOR` 且按模块授权。

## 测试与质量

| 门禁 | 结果 | 说明 |
|---|---|---|
| 后端测试（Django Test） | **1677 通过 / 1 skipped** | 33 个测试模块；含鉴权/越权、媒体隐私、助手、检测、知识库、运维助手等 |
| 前端单测（Vitest） | **290 通过（35 文件）** | store、api、i18n、utils、视图挂载 |
| E2E（Playwright） | 10 个 spec | 覆盖登录/识别/管理端等真实流程（需完整环境）|
| 文档门禁 | 132 个相对链接全通过 · 全 LF | `check_line_endings` / `check_md_links` |
| 依赖漏洞扫描 | `pip-audit` + `npm audit --omit=dev` | 见 CI 工作流 |
| CI | 3 个 job | 后端（检查+测试+覆盖率）、前端（规范+i18n+单测+构建）、文档 |

完整说明、测试分层与**局限**见 [TEST_REPORT.md](TEST_REPORT.md)。

## 文档索引

| 文档 | 内容 |
|---|---|
| [docs/architecture.md](docs/architecture.md) | 架构分层、组件职责、三条关键流程、数据模型概要、设计取舍 |
| [docs/api.md](docs/api.md) | 接口总览（认证、约定、分域端点、示例、错误码）|
| [docs/model.md](docs/model.md) | 数据集、训练配置、两段式识别、指标、版本登记与权重指纹 |
| [docs/assistant-rag.md](docs/assistant-rag.md) | 农户问答：检索、引用、守卫、拒答、评测 |
| [docs/assistant-ops.md](docs/assistant-ops.md) | 系统助手：工具调用、只读/可逆写、确认与撤销、审计 |
| [docs/rbac.md](docs/rbac.md) · [docs/authz-test-matrix.md](docs/authz-test-matrix.md) | 角色权限矩阵、越权用例矩阵 |
| [docs/knowledge-base.md](docs/knowledge-base.md) | 65 条知识库的 schema、入库映射与校验 |
| [docs/guest-trial.md](docs/guest-trial.md) | 游客试用：配额、原子扣减、限流与边界 |
| [docs/model/](docs/model/) | 开放词汇方案、训练数据缺口盘点、试点采集标注规范 |
| [docs/code-map.md](docs/code-map.md) | 代码导览与节选范围 |
| [docs/image-provenance.md](docs/image-provenance.md) | 词条配图来源、授权口径与替换方式（图片不随仓库分发）|
| [TEST_REPORT.md](TEST_REPORT.md) | 测试报告 |

## 范围与脱敏说明

- **已脱敏**：真实域名/IP/服务器路径/账号/密钥/通知邮箱/电话/云桶等已替换为 `<your-org>`、`contact@example.com`、`example.com`、`000-0000-0000` 等占位符；内部运维、部署、安全加固、备份、变更记录类文档不在本仓库。
- **不包含**：模型权重（`.pt`）、数据库（`db.sqlite3`）、`backend/media/` 下的全部图片与用户数据、真实 `.env`、证书、nginx/机器配置、备份、日志、内部脚本与内部审计文档。
- **模型可视化**（PR 曲线 / 混淆矩阵 / 训练曲线）是训练记录生成图，作为静态图片随 `docs/images/` 附带，不含用户数据。
- **配图**：站内词条配图未随仓库分发（来源/授权口径见 [docs/image-provenance.md](docs/image-provenance.md)）；`docs/images/` 之外的图片资源均为占位或未包含。
- **代码是节选**：只保留最能说明设计的关键模块与代表性测试；直接运行需要补齐权重、媒体、迁移与配置，因此本仓库定位为**阅读型 showcase**。

## 许可与声明

- 本仓库代码以 **AGPL-3.0** 发布（见 [LICENSE](LICENSE) 与 [NOTICE.md](NOTICE.md)）——因识别链路依赖 **Ultralytics YOLOv8（AGPL-3.0）**；权重不随仓库分发。
- 知识库内容来自公开农业推广与科研资料，逐条列出来源；**不构成农药使用推荐**；实际用药以当地植保部门当期方案与农药登记标签为准。
- 项目用于学习、研究与演示，不提供任何明示或暗示的担保；田间识别指标与生产使用边界见 [docs/model.md](docs/model.md) 的"已知局限"。
