# 文档索引

本目录是「智能农作物叶片病虫害识别系统」的技术文档（公开展示版）。完整运行与运维文档不随本仓库分发。

| 文档 | 内容 | 先读谁 |
|---|---|---|
| [architecture.md](architecture.md) | 系统架构：分层、组件职责、识别/问答/系统助手三条流程、数据模型概要、设计取舍 | ⭐ 先读 |
| [api.md](api.md) | 接口文档：认证、约定、分域端点总览、示例、错误码 | ⭐ |
| [openapi.yaml](openapi.yaml) | OpenAPI 3.0 规范（151 条 path，`drf-spectacular` 生成）| 对接/联调 |
| [openapi-guide.md](openapi-guide.md) | OpenAPI 的生成方式、在线文档、已知缺口 | 开发 |
| [model.md](model.md) | 数据集、训练配置、两段式识别（检测 17 类 + 分类 39 类）、指标、版本登记、权重指纹、局限 | 模型相关 |
| [assistant-rag.md](assistant-rag.md) | 农户智能问答框架：检索、引用、守卫、拒答、流式、质量指标 | 助手相关 |
| [assistant-ops.md](assistant-ops.md) | 管理端系统助手框架：工具调用、只读/可逆写、确认与撤销、审计 | 助手相关 |
| [rbac.md](rbac.md) | 角色与权限矩阵（ADMIN/EDITOR/USER/GUEST + 5 个管理模块）| 权限 |
| [authz-test-matrix.md](authz-test-matrix.md) | 越权测试用例矩阵（接口 × 角色/归属）| 安全测试 |
| [security.md](security.md) | 安全设计：认证、授权、媒体签名、限流/验证码、审计、已知取舍 | 安全 |
| [knowledge-base.md](knowledge-base.md) | 知识库入库：65 条词条结构、映射、幂等与校验 | 内容 |
| [guest-trial.md](guest-trial.md) | 游客试用方案：配额、原子扣减、限流与边界 | 产品/后端 |
| [model/open-vocabulary.md](model/open-vocabulary.md) | 开放词汇检测探索（CLIP 零样本实测与结论）| 模型探索 |
| [model/data-gap.md](model/data-gap.md) | 缺口病害训练数据盘点（27 类的可拍性与采集量估算）| 模型规划 |
| [model/pilot-annotation.md](model/pilot-annotation.md) | 试点 6 类采集与标注规范 | 标注 |
| [image-provenance.md](image-provenance.md) · [image-provenance-audit.md](image-provenance-audit.md) · [image-map.csv](image-map.csv) | 词条配图来源、授权口径、38 张旧图逐条核对与替换清单 | 合规 |
| [ci-workflow.yml](ci-workflow.yml) | 原私有主仓库的 CI 配置（三 job：后端/前端/文档）——仅供阅读，不在本仓库运行 |
| [code-map.md](code-map.md) | 代码导览：本仓库节选了哪些代码、阅读顺序、省略了什么 | 读代码前 |

其它根目录文档：

- [README.md](../README.md) —— 项目介绍与总览
- [TEST_REPORT.md](../TEST_REPORT.md) —— 测试报告
- [NOTICE.md](../NOTICE.md) —— 第三方依赖、数据来源与许可
- [LICENSE](../LICENSE) —— AGPL-3.0

> 说明：本仓库为**公开展示版节选**，部分文档保留了项目演进中的"第 N 批"编号与踩坑记录，用于还原设计动机；不含真实环境、账号、密钥与运维细节。
