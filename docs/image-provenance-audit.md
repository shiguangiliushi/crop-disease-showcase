# 词条配图授权核对（2026-12-16 · 第 629 批）

> 背景：`backend/media/pest_images/` 里原本跟踪着 **38 张**旧词条配图（第 109 批遗留）。
> `image-provenance.md` 只覆盖第 605–606 批的 27 张新图，这 38 张从来没有来源/授权记录。
> 本表把它们逐条对到词条，并给出核对结论与处理方式。

## 一、结论

| 项 | 结果 |
|---|---|
| 数量 | 38 张（`image_<序号>_<随机>.JPG` 匿名命名），对应 DB 里 38 条旧词条（`PestInfo.image`）|
| 是否在用 | **是** —— 线上 38 条旧词条正在引用（`SELECT count(*) ... image like 'pest_images/image_%'` = 38）|
| 来源记录 | **无**：docs、git 历史、词条字段里都没有作者/原始页面/授权说明 |
| 授权状态 | **未取得逐张授权**（与 27 张新图同口径；只能视为"公开资料仅作识别对照"）|
| 本轮处理 | **从 git 出库**（`git rm -r --cached`，服务器/本地文件保留、线上页面不受影响）—— 与 27 张"图片不进 git"一致 |
| 仓库状态 | 仓库已转 private（2026-12-16），公开再分发风险已降低；但对外经营/再公开前仍建议替换 |

## 二、38 张清单

| # | 词条 | 英文标识符 | 图片文件 | 来源记录 | 授权状态 |
|---|---|---|---|---|---|
| 1 | 苹果黑星病 | `apple_scab` | `image_8_oUH1IcM.JPG` | 无 | 未取得 |
| 2 | 苹果黑腐病 | `apple_black_rot` | `image_5_sFHkNsH.JPG` | 无 | 未取得 |
| 3 | 苹果雪松锈病 | `apple_cedar_apple_rust` | `image_11_XI7eiRM.JPG` | 无 | 未取得 |
| 4 | 健康苹果 | `apple_healthy` | `image_1_IJCmiQ3.JPG` | 无 | 未取得 |
| 5 | 健康蓝莓 | `blueberry_healthy` | `image_6_tcMZDbg.JPG` | 无 | 未取得 |
| 6 | 健康樱桃 | `cherry_healthy` | `image_2_QGx7RDn.JPG` | 无 | 未取得 |
| 7 | 樱桃白粉病 | `cherry_powdery_mildew` | `image_8_cPkanaf.JPG` | 无 | 未取得 |
| 8 | 玉米灰斑病（尾孢叶斑病） | `corn_gray_leaf_spot` | `image_3_cUs8EFn.JPG` | 无 | 未取得 |
| 9 | 玉米普通锈病 | `corn_common_rust` | `image_3_CGYverv.JPG` | 无 | 未取得 |
| 10 | 健康玉米 | `corn_healthy` | `image_2_i8i8oel.jpg` | 无 | 未取得 |
| 11 | 玉米北方叶枯病 | `corn_northern_leaf_blight` | `image_3_2jYa8wF.JPG` | 无 | 未取得 |
| 12 | 葡萄黑腐病 | `grape_black_rot` | `image_1_74zf7yb.JPG` | 无 | 未取得 |
| 13 | 葡萄衰枯病（黑麻疹） | `grape_black_measles` | `image_7_U4M3ZhS.JPG` | 无 | 未取得 |
| 14 | 健康葡萄 | `grape_healthy` | `image_1_mrLpRZb.JPG` | 无 | 未取得 |
| 15 | 葡萄大褐斑病 | `grape_leaf_blight` | `image_7_lAUMALB.JPG` | 无 | 未取得 |
| 16 | 柑橘黄龙病 | `citrus_greening` | `image_3_Dgtsc5l.JPG` | 无 | 未取得 |
| 17 | 桃细菌性斑点病 | `peach_bacterial_spot` | `image_8_zCj6ELj.JPG` | 无 | 未取得 |
| 18 | 健康桃 | `peach_healthy` | `image_7_BBidL15.JPG` | 无 | 未取得 |
| 19 | 甜椒细菌性疮痂病 | `pepper_bacterial_spot` | `image_7_pGVh2RB.JPG` | 无 | 未取得 |
| 20 | 健康甜椒 | `pepper_healthy` | `image_5_faDSuwW.JPG` | 无 | 未取得 |
| 21 | 马铃薯早疫病 | `potato_early_blight` | `image_6_3CXW3Vh.JPG` | 无 | 未取得 |
| 22 | 健康马铃薯 | `potato_healthy` | `image_6_ohrfSSo.JPG` | 无 | 未取得 |
| 23 | 马铃薯晚疫病 | `potato_late_blight` | `image_2_BT93L7e.JPG` | 无 | 未取得 |
| 24 | 健康树莓 | `raspberry_healthy` | `image_2_k2PqGwI.JPG` | 无 | 未取得 |
| 25 | 健康大豆 | `soybean_healthy` | `image_7_QfsBuFK.JPG` | 无 | 未取得 |
| 26 | 南瓜白粉病 | `pumpkin_powdery_mildew` | `image_6_yHPSkKZ.JPG` | 无 | 未取得 |
| 27 | 健康草莓 | `strawberry_healthy` | `image_7_LM17Dz8.JPG` | 无 | 未取得 |
| 28 | 草莓叶焦病 | `strawberry_leaf_scorch` | `image_7_OPbGdkx.JPG` | 无 | 未取得 |
| 29 | 番茄细菌性斑点病 | `tomato_bacterial_spot` | `image_6_rxS08T8.JPG` | 无 | 未取得 |
| 30 | 番茄早疫病 | `tomato_early_blight` | `image_6_e9QBVnu.JPG` | 无 | 未取得 |
| 31 | 健康番茄 | `tomato_healthy` | `image_1_QlwuqJS.JPG` | 无 | 未取得 |
| 32 | 番茄晚疫病 | `tomato_late_blight` | `image_5_pXzUh5S.JPG` | 无 | 未取得 |
| 33 | 番茄叶霉病 | `tomato_leaf_mold` | `image_6_qPy0iep.JPG` | 无 | 未取得 |
| 34 | 番茄斑枯病 | `tomato_septoria_leaf_spot` | `image_7_lXu0a7C.JPG` | 无 | 未取得 |
| 35 | 番茄二斑叶螨（白蜘蛛） | `tomato_two_spotted_spider_mite` | `image_7_uaSXWFa.JPG` | 无 | 未取得 |
| 36 | 番茄靶斑病 | `tomato_target_spot` | `image_2_mxlV7so.JPG` | 无 | 未取得 |
| 37 | 番茄花叶病毒 | `tomato_mosaic_virus` | `image_3_D3jcHQ1.JPG` | 无 | 未取得 |
| 38 | 番茄黄化曲叶病毒 | `tomato_yellow_leaf_curl_virus` | `image_3_is5VJzh.JPG` | 无 | 未取得 |

> 27 张新图（第 605–606 批，`<english_identifier>.jpg` / `kb_*.jpg`）的来源说明见
> [image-provenance.md](image-provenance.md)：来自公开科普与科研页面，未逐张取得商用授权；同样不在 git。

## 三、核对方法（可复跑）

```bash
# 1) 线上哪些词条在用匿名图（应 38 条）
sudo docker compose exec -T backend python manage.py shell -c \
  "from api.models import PestInfo; print(PestInfo.objects.filter(image__contains='pest_images/image_').count())"

# 2) 跟踪的文件清单（出库前 38 个；出库后 0 个）
git ls-files backend/media/pest_images

# 3) 词条 → 图片 映射（本表即由此导出）
sudo docker compose exec -T backend python manage.py shell -c \
  "from api.models import PestInfo; [print(i, n, p) for i,n,p in PestInfo.objects.filter(image__contains='pest_images/image_').values_list('english_identifier','name','image')]"
```

## 四、替换 / 撤下

与 27 张同一套命令（详见 [image-provenance.md](image-provenance.md)）：

```bash
# 撤下某条的配图（文件保留，页面回退到 emoji 占位）
sudo docker compose exec -T backend python manage.py attach_pest_images --detach apple_scab,tomato_late_blight --apply

# 换成授权图（放到服务器 backend/media/pest_images/，命名 <english_identifier>.jpg 后重挂）
sudo docker compose exec -T backend python manage.py attach_pest_images --dir /app/media/pest_images --in-place --dry-run
sudo docker compose exec -T backend python manage.py attach_pest_images --dir /app/media/pest_images --in-place --apply
```

替换清单见 [image-map.csv](image-map.csv)；中文词条名与英文标识符以本表第二列为准。
