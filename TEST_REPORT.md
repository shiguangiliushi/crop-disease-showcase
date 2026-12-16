# 测试报告（Test Report）

> 对应代码版本：主仓库第 629 批（2026-12-16）。
> 本仓库附带的 [docs/ci-workflow.yml](docs/ci-workflow.yml) 是**完整主仓库的 CI 配置**，仅供阅读；因本仓库是代码节选，工作流不在本仓库运行。完整源码与 CI 见 [crop-disease-system](https://github.com/shiguangiliushi/crop-disease-system)。本报告的**数字来自真实运行**；
> 展示仓库只节选了部分代码与测试，**全部测试在完整主仓库运行**，不能在本仓库直接复跑。

## 一、总览

| 层 | 测试框架 | 数量 | 结果 | 耗时（参考）|
|---|---|---|---|---|
| 后端 | Django `manage.py test`（unittest） | **1677** 项（33 个 `api.tests*` 模块） | ✅ 通过（1 skipped） | ~49–90 s |
| 前端 | Vitest | **290** 项 / **35** 个测试文件 | ✅ 通过 | ~65 s |
| 端到端 | Playwright | **10** 个 spec（`frontend/e2e/*.spec.mjs`） | 需完整运行环境，未在本报告重跑 | — |
| 文档门禁 | 自研脚本 | 132 个相对链接 + 全仓行尾 | ✅ 全部通过 | < 5 s |
| 后端覆盖率 | coverage.py | 门槛 **60%**（`.coveragerc` `fail_under`）| 项目记录约 **80%**（本次展示环境未重算）| — |
| 依赖漏洞 | pip-audit / `npm audit --omit=dev` | 0 高危（以 CI 输出为准）| ✅ 见 CI 工作流 | — |

- 后端测试命令：`python manage.py test <全部 api.tests* 模块> --noinput`（CI 中通过 `coverage run --source=api` 执行）。
- 前端单测命令：`npx vitest run`。
- 展示仓库节选了 27 个后端测试文件与 14 个前端测试文件作为样例（见 [docs/code-map.md](docs/code-map.md)），数量与上表总数不同。

## 二、测试分层

### 2.1 后端（Django Test）

| 类别 | 代表测试模块 | 覆盖点 |
|---|---|---|
| 核心业务 | `tests.py`（1309 项）| 认证/锁定/验证码、用户与角色、论坛/咨询/通知、管理端接口、检测记录、反馈、导出、i18n 等主流程 |
| 识别链路 | `tests_detect_leaves.py`、`tests_detection_label.py`、`tests_leaves_summary.py`、`tests_thresholds.py` | 两段式逐叶结果、阈值、标注图中文标签、汇总字段 |
| 模型能力/版本 | `tests_model_capabilities.py`、`tests_model_version.py` | 可识别 vs 仅百科判定、版本登记与切换、类别映射 |
| 媒体隐私 | `tests_media_privacy.py` | 私有媒体无签名 403/404、签名 URL 有效、越权与过期 |
| 智能问答 | `tests_agent.py`、`tests_assistant_anchor.py`、`tests_assistant_capability.py`、`tests_assistant_dosage.py`、`tests_assistant_quality.py` | 检索、引用、拒答/边界、用药校验、质量指标；LLM 用 `ScriptedModel` 替身**不打真实端点** |
| 系统助手（运维侧）| `tests_ops_evidence.py`、`tests_ops_failure.py`、`tests_ops_turns.py`、`tests_ops_undo.py` | 只读查询、可逆写确认/撤销、审计留痕、失败与回滚 |
| 知识库 | `tests_load_kb.py`、`tests_load_kb_only.py`、`tests_attach_pest_images.py`、`tests_apply_kb_en_additions.py` | 词条入库幂等、配图挂载/撤下、英文译稿三层校验（完整性/无中文残留/数字对齐）|
| 游客与配额 | `tests_guest.py`、`tests_auth_events.py`、`tests_user_activity.py` | 游客额度原子扣减、登录/注册事件审计、配额重置 |
| 安全与静态检查 | `tests_security_static.py`、`tests_metrics.py`、`tests_quality.py` | 安全响应头/CORS 守卫、指标端点 token、质量回归 |
| 其他 | `tests_hot_pests.py`、`tests_rename_pests.py`、`tests_restore_rehearsal.py`、`tests_training_export.py`、`tests_ros.py` | 热门词条、改名清理、备份恢复演练、训练样本导出、ROS 回传 |

**隔离与可靠性**：
- 测试使用 `MediaIsolatedTestRunner`，整轮 `MEDIA_ROOT` 指向临时目录，**不污染真实 `media/`**；
- LLM 相关测试用脚本化假模型，不消耗外部额度、不依赖网络；
- 检测相关测试用替身权重/桩，不依赖真实 `.pt` 文件；
- 迁移一致性由 CI 的 `makemigrations --check --dry-run` 单独把关。

### 2.2 前端（Vitest）

35 个测试文件 / 290 项，覆盖：API 层错误与参数规范化、媒体 URL 归一化、Store（登录/游客/系统助手确认）、i18n 键与组件接线、工具函数（富文本、内联 Markdown、占位图、模型版本风险、离线队列）、关键视图挂载与空值安全。

`npm run check` 额外执行 6 项一致性检查：ESLint、i18n key 对齐、英文文案无中文残留、i18n 词条一致性、Element 组件注册、文档标题；随后 `npm run build` 做生产构建。

### 2.3 端到端（Playwright，10 个 spec）

真实浏览器跑登录、识别、历史、管理端用户/内容等流程；需要后端 + 前端 + 测试数据（本地联调环境）。**CI 不跑 E2E**，属发布前人工/专项验证；本展示仓库不含 E2E 代码与运行环境。

### 2.4 文档与仓库门禁

- `check_line_endings.py`：全部文本文件 LF（防混合行尾）；
- `check_md_links.py`：README 与 docs 的相对链接/图片必须存在；
- CI 另有：Django `check`、`makemigrations --check --dry-run`、`npm run check`、构建、`pip-audit`、`npm audit --omit=dev --audit-level=high`。

## 三、CI 工作流（`docs/ci-workflow.yml`）

| Job | 步骤 |
|---|---|
| **后端 · Django 检查 + 全量测试 + 覆盖率** | 安装 Python 依赖（torch 走 CPU 索引）→ `pip-audit` → `manage.py check` → `makemigrations --check --dry-run` → `coverage run --source=api manage.py test …` → `coverage report -m` |
| **前端 · 规范 + i18n + 单元测试 + 构建** | `npm ci` → `npm audit --omit=dev --audit-level=high` → `npm run check` → `npx vitest run` → `npm run build` |
| **文档 · 行尾与相对链接** | `check_line_endings.py` → `check_md_links.py` |

CI 在完整主仓库的 Actions 上运行；本仓库节选了该工作流文件，便于阅读质量门禁设计。

## 四、复现方法（完整主仓库）

```bash
# 后端全量测试
cd backend
python manage.py test <全部 api.tests* 模块> --noinput
# 覆盖率（约 2–3 分钟）
pip install coverage
coverage run --source=api manage.py test api.tests --noinput
coverage report -m
# 前端
cd ../frontend
npm ci
npx vitest run
npm run check
npm run build
```

## 五、已知局限（如实说明）

- **1 项 skipped**：为环境相关的条件跳过用例；
- **覆盖率未在本展示环境重算**：完整带覆盖率全量测试较慢；`fail_under=60` 是硬门槛，项目记录约 80%，CI 每次都会输出 `coverage report -m`；
- **识别测试不验证真实模型精度**：单元测试用桩权重/替身；真实精度（分类 mAP50 0.915、检测 mAP50 0.558）来自训练侧独立评估，见 [docs/model.md](docs/model.md)；
- **E2E 不在 CI 内**：依赖浏览器与完整环境，属发布前验证；
- **展示仓库不可直接运行**：缺少权重、迁移、媒体与配置，测试文件为节选，依赖未全部随仓库引入。
