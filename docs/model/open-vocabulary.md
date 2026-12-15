# 开放词汇检测/分类接入方案（含实测）

> 2026-12-13。对应第 620 批：先量再改。
> 结论先行：**不建议直接替换**现有 39 类闭集模型；开放词汇适合做"辅助兜底"，
> 真正补覆盖的性价比最高路径是**给现有检测器补训练数据**。

## 一、现状（为什么会有这个需求）

| 项 | 值 |
|---|---|
| 现有检测器 | YOLOv8，`api/newmodels/best.pt`（6 MB），**39 类**（含背景） |
| 知识库词条 | **65 条** |
| 拍照能认 | **38 / 65** |
| 拍照认不出 | **27 / 65**（百科可查，识别给不出结果） |
| 推理硬件 | 2 vCPU / 3.6 GB RAM，**无 GPU**（生产容器） |

27 条缺口里有黄瓜四病、白菜两病、茄子两病、豆类两病、西瓜甜瓜两病、
虫害六条、缺素/肥害/日灼/嫁接/设施/采后/病毒媒介/品种/结露等。

## 二、候选技术（按"能不能在这台机器上跑"筛）

| 方案 | 权重/内存 | CPU 单张 | 许可 | 本机可获取 | 备注 |
|---|---|---|---|---|---|
| **YOLO-World**（ultralytics） | ~25–50 MB | 0.5–2 s | AGPL-3.0（项目已用 ultralytics） | ❌ GitHub Releases 被墙，hf-mirror 无该路径 | 与现有 `YOLO()` 代码同源，接入成本最低 |
| **OWLv2**（HF） | ~600 MB | 2–5 s | Apache-2.0 | ✅ hf-mirror 可达 | 3.6 GB 内存下偏紧，需 fp32 常驻 |
| **Grounding DINO** | ~700 MB + BERT | 5–15 s | Apache-2.0 | ✅ hf-mirror 可达 | CPU 太慢，不适合在线接口 |
| **CLIP 零样本分类** | ~600 MB | **0.34 s（实测）** | MIT | ✅ 已实测 | 不是"检测"，但配合已有叶片框选足够 |

> 实测环境：本机 CPU（与生产同量级），CLIP ViT-B/32。

## 三、实测：CLIP 零样本在 27 条缺口上的表现

脚本：`backend/scripts/clip_zeroshot_spike.py`
数据：百科 27 张配图（文件名 = `english_identifier`），每条词条两条英文提示取平均。

```
词条 27 条｜文本提示 54 条｜模型 openai/clip-vit-base-patch32
模型加载 7.6s
结果：top1 11/27（41%）｜top3 18/27（67%）｜平均 344 ms/张（CPU）
```

**怎么读这个数**：

- 41% top1 对"百科演示"够用，对"农户照一张就下结论"远远不够；
- 大量样本的概率都挤在 0.04 附近（27 类近似均匀），说明 CLIP 的文本嵌入
  区分不了这些细粒度症状；
- 更根本的问题：27 条里有一半**不是视觉对象**——"品种抗病性查询口径"、
  "天气结露与病害发生"、"采后贮藏保鲜"根本不是能拍出来的东西。
  开放词汇检测对这类词条**天然无能为力**，不该指望它。

## 四、建议路线（按性价比排序）

### 路线 A（首选）：给现有检测器补数据，而不是换模型

- 27 条里真正**可拍**的大约 12 条（黄瓜 4、白菜 2、茄子 2、豆类 2、西瓜甜瓜 2）；
- 每条 80–200 张标注图，用现有 `crop-disease-training` 流程重训，
  检测器从 39 类扩到 ~51 类；
- 优点：精度与现有模型同级、推理仍是 6 MB/CPU 毫秒级、无需新依赖；
- 缺点：要标注工作量（这是唯一真实成本）。

### 路线 B（辅助）：开放词汇做"候选提示"，不做最终结论

只用于**可拍的病害/虫害**，且只输出"可能是这几条，请核对"：

1. 用 `leaf_model` 先裁叶片（已有能力，不重复造）；
2. 开放词汇模型（YOLO-World 或 OWLv2）对叶片区出多个候选；
3. 候选词条 top-3 返回，前端标注**低置信/仅参考**；
4. 用户点击"是这条"即落一条弱标注，反哺路线 A 的训练数据（闭环）。

这条路线**依赖路线 A 的标注积累**才有价值，不能单独作为识别能力。

### 路线 C（不推荐）：直接换开放词汇模型

- 细粒度病害上零样本精度远低于训练模型（实测 41% vs 现有模型在其 39 类上的高水平）；
- 推理从毫秒级涨到秒级，2 vCPU 上并发会拖垮识别接口；
- 用户看到的"识别结果"会从"确定但少"变成"多但常错"——对农技建议是负价值。

## 五、若要接入，代码怎么改（路线 B 的最小实现）

### 1. 新增模块 `api/openvocab.py`

```python
class OpenVocabClassifier:
    """叶片裁剪 → 开放词汇打分 → top-k 词条（只做提示，不做结论）"""

    def __init__(self, backend='clip'):
        self.backend = backend          # clip / owlv2 / yolo_world
        self._model = None              # 懒加载，加载失败只降级不报错

    def available(self) -> bool: ...
    def predict(self, image, k=3) -> list[dict]:
        """[{'identifier', 'name', 'score'}, ...]"""
```

要点：

- **懒加载 + 失败降级**：模型缺失/下载失败时 `available()` 返回 False，
  识别接口照旧走闭集路径（绝不因为旁路模型让主流程报错）；
- **词表来自数据库**：只用 `PestInfo.name_en` + `crop_type_en`，
  且**排除非视觉词条**（`kb_variety_resistance_claims`、`kb_leaf_wetness_dew`、
  `kb_postharvest_storage`、`kb_greenhouse_climate` 等）——在 `PestInfo` 上加
  `is_visual` 布尔字段或在配置里列白名单；
- **提示词**：`a close-up photo of {name_en} on a {crop_en} leaf`，一条词条 1–2 条；
- **输出**：`[{'identifier','name','score'}]`，只进 `suggestions` 字段，
  不写 `DetectionHistory.pest`（避免污染训练与统计）。

### 2. 配置（settings / 环境变量）

```python
OPENVOCAB_ENABLED = env_bool('OPENVOCAB_ENABLED', False)
OPENVOCAB_BACKEND = os.getenv('OPENVOCAB_BACKEND', 'clip')
OPENVOCAB_MODEL = os.getenv('OPENVOCAB_MODEL', 'openai/clip-vit-base-patch32')
OPENVOCAB_MIN_SCORE = float(os.getenv('OPENVOCAB_MIN_SCORE', '0.25'))
OPENVOCAB_MAX_CLASSES = int(os.getenv('OPENVOCAB_MAX_CLASSES', '40'))
HF_ENDPOINT = os.getenv('HF_ENDPOINT', 'https://hf-mirror.com')
```

### 3. 识别接口

`api/views.py::DetectView` 返回体加：

```json
{
  "detector": "yolov8-closed",
  "suggestions": [{"identifier": "cucumber_downy_mildew", "name": "Cucumber downy mildew", "score": 0.31}],
  "suggestions_note": "open-vocab assist, reference only"
}
```

前端在结果卡片下方展示"其他可能（仅供核对）"，不改变主结论与置信度语义。

### 4. 上线前必须做的评测

- **27 条缺口集**：`clip_zeroshot_spike.py` / `openvocab_spike.py` 已有；
  接上 OWLv2 / YOLO-World 后同一套数据对比 top1/top3 与延迟；
- **不回归**：现有 38 类的识别结果必须一字不变（`suggestions` 是新增字段）；
- **有真值再看**：27 张百科配图是"教科书图"，真实农户照片会明显更难，
  建议再从线上识别历史里抽 100 张人工标注做二次评估。

## 六、权重获取的现实问题（重要）

- GitHub Releases 在本网络**不可达**（本地与生产容器都试过，`RemoteDisconnected`）；
- `hf-mirror.com` 可用（CLIP 已下载验证），但 ultralytics 的 YOLO-World 权重
  不在 HF 上，需要：
  - 在能上网的机器下载 `yolov8s-worldv2.pt` 后 scp 到服务器
    `backend/api/newmodels/`，并在 `.gitignore` 里排除（项目已有此约定）；
  - 或改用 OWLv2（hf-mirror 可下），但要接受 CPU 上 2–5 s/张与 ~600 MB 常驻内存。

## 七、我的建议（一句话）

**先按路线 A 补 12 条可拍病害的训练数据**——那是唯一能把"认不出"变成"认得出"的办法；
开放词汇（路线 B）值得做，但定位是"低置信提示 + 反哺标注"，不是识别能力的替代品。

如果一定要先看开放词汇的效果，**下一步是**：把 `yolov8s-worldv2.pt` 放进
`backend/api/newmodels/`，跑 `scripts/openvocab_spike.py --only-new`，
与本次 CLIP 的 41% / 67% 对照后再决定是否接入。
