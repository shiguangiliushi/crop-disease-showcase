# NOTICE · 第三方依赖、数据与许可说明

本仓库是「智能农作物叶片病虫害识别系统」的**公开展示版**（代码与文档节选），
以 **AGPL-3.0** 发布（见 [LICENSE](LICENSE)）。以下声明随仓库一并保留。

## 1. 为什么是 AGPL-3.0

识别链路使用 **Ultralytics YOLOv8**（`ultralytics` 包，**AGPL-3.0**）。按 AGPL 的传染性，
包含/链接它的衍生作品在分发或作为网络服务提供时应以兼容方式开源。因此本项目整体按
AGPL-3.0 发布；若需闭源商用，需向 Ultralytics 取得商业许可，或把推理替换为不含 AGPL
依赖的实现（例如导出 ONNX 后用 onnxruntime 推理）。

> 本仓库**不包含**任何 `.pt` 模型权重。线上检测权重（PlantDoc 17 类）与 39 类分类权重
> 只在私有部署环境与本机保存，指纹与选型见 [docs/model.md](docs/model.md)。

## 2. 主要第三方组件（非穷尽）

| 组件 | 用途 | 许可（以官方为准）|
|---|---|---|
| Django / Django REST Framework | Web 框架 / API | BSD-3-Clause |
| drf-spectacular | OpenAPI 生成 | BSD-3-Clause |
| django-cors-headers / django-filter | CORS / 过滤 | MIT / BSD-3-Clause |
| gunicorn / whitenoise | WSGI 服务 / 静态文件 | MIT |
| PyTorch / torchvision | 模型推理 | BSD-3-Clause |
| Ultralytics YOLOv8 | 目标检测/分类 | **AGPL-3.0** |
| OpenCV (`opencv-python`) | 图像处理 | Apache-2.0 |
| Pillow | 图像处理 | MIT-CMU |
| NumPy | 数值计算 | BSD-3-Clause |
| Redis（服务端）/ redis-py | 缓存、限流计数 | 见官方许可 / MIT |
| Vue 3 / Vite / Pinia / Vue Router / vue-i18n | 前端框架与工具 | MIT |
| Element Plus | 管理端与农户端 UI | MIT |
| jsPDF / html2canvas | 浏览器端生成 PDF 报告 | MIT |
| Playwright / Vitest | E2E / 单元测试 | Apache-2.0 / MIT |
| uni-app（DCloud） / Vant | 移动端跨端 / H5 UI | Apache-2.0 / MIT |
| ROS 2（rclpy 等） | 机器人桥接 | Apache-2.0 |
| 文泉驿正黑（WenQuanYi Zen Hei） | 标注图中文渲染（镜像内系统字体，不随仓库分发）| GPLv3 + 字体嵌入例外 |
| Bootstrap Icons / Font Awesome Free | 图标 | MIT / CC BY 4.0（图标）+ SIL OFL（字体）|

> 上表为人工整理，个别版本与许可以各项目官方仓库为准；本仓库不重新分发上述组件的源码或二进制（除节选代码中引用的依赖声明）。

## 3. 数据与知识库

- **训练数据**：PlantVillage、PlantDoc 等公开研究数据集（各自遵循其原始许可与引用要求）；本仓库不包含数据集文件，只保留训练配置、指标与选型记录。
- **知识库**：65 条词条（53 种病害 + 12 种健康作物）由公开农业推广、科研与农药登记资料整理而来，逐条在私有数据中保留 `sources` 与修订说明；本仓库不含词条原始数据与英文译稿全文，只含入库方案与校验逻辑。
- **词条配图**：早期 38 张与新增 27 张均来自公开科普/科研页面，未逐张取得商用授权，**不随本仓库分发**；来源与替换口径见 [docs/image-provenance.md](docs/image-provenance.md)。
- **模型可视化图**（`docs/images/*.webp`）：由训练过程生成（PR 曲线、混淆矩阵、训练曲线），不含用户数据。

## 4. 用户数据与隐私

本仓库**不包含**任何真实用户数据：无数据库、无上传图片、无反馈截图、无日志、无备份、无真实账号或联系方式。
节选代码/测试中的邮箱、电话、域名、IP、Token 均为占位符或测试专用合成值（如 `contact@example.com`、`example.com`、`000-0000-0000`、`198.51.100.x`）。

## 5. 免责声明

- 本项目用于学习、研究与演示用途，**不构成农业植保或农药使用建议**；实际用药请遵循当地植保部门指导与农药登记标签；
- 识别结果可能出错，**不得作为唯一决策依据**；模型指标与适用边界见 [docs/model.md](docs/model.md)；
- 代码按"现状"提供，不附带任何明示或暗示的担保（详见 LICENSE 第 15–17 条）。

## 6. 联系

- 代码/文档问题：请在本仓库开 Issue；
- 授权或安全问题：`contact@example.com`（占位符，实际联系方式见私有仓库页面）。
