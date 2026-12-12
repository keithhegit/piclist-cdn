# 香蕉出全套贴图 + Blender 单面视差 - 抖音

> 源：抖音 RepinSky《是不是可以丢掉 Substance Painter 了？ #Blender#SubstancePainter#3D建模#游戏开发 #独立游戏#AI绘图 #PBR材质 #视差贴图#技术美术#工作流 #宝藏经验分享计划》
> 正式链接：https://www.douyin.com/video/7717603651870575898 （分享短链 https://v.douyin.com/yq_AJLfqz38/）
> 发布时间：2026-12-10 19:25（北京时间）；时长 29 秒（B站同源片 29.95 秒）
> 成片说明：抖音成片未能下载（yt-dlp 403 要新鲜 cookies；手机分享页不带视频数据；桌面页弹登录框和滑块验证，没有登录）。逐字稿依据作者本人在 B 站发布的同名同片：https://www.bilibili.com/video/BV1eBCjzYEmV （同作者 RepinSky，2026-12-10 19:30 北京时间，时长 30 秒，画面带 B 站水印）。
> 校对方式：faster-whisper large-v3 中文 ASR 草稿 + 画面硬字幕逐句核对。硬字幕与口播基本一致，只有第 4 句不同：ASR 听作「实现了」，硬字幕写「实现的」，下文按硬字幕。
> 性质：作者一手演示，不是二次解读。但这是 29 秒的效果展示，没有口播操作步骤。

## 口播逐字稿（按硬字幕校对）

| 时间 | 口播 / 硬字幕 |
|---|---|
| 00:00.0–00:02.4 | 是不是可以丢掉 Substance Painter 了？ |
| 00:02.5–00:03.9 | 以前做资产纹理， |
| 00:03.9–00:06.1 | 总得切去 SP 折腾半天烘焙， |
| 00:06.1–00:07.8 | 画遮罩，导通道 |
| 00:07.8–00:10.0 | 来看看这套 Nano Banana 3， |
| 00:10.0–00:11.4 | 一次出的全套贴图 |
| 00:11.4–00:14.4 | 导入 Blender 实现的单面的视差层次效果 |
| 00:14.8–00:16.0 | 做快速概念验证， |
| 00:16.0–00:18.2 | 建筑立面或者远景道具 |
| 00:18.2–00:21.6 | 这套流确实快到飞起，基本不用再开 SP |
| 00:22.0–00:24.7 | 轻量化资产可以直接跳过繁琐流程 |
| 00:24.7–00:28.0 | 把时间留给真正需要精雕细琢的核心模型 |

连贯版：

是不是可以丢掉 Substance Painter 了？以前做资产纹理，总得切去 SP 折腾半天烘焙，画遮罩，导通道。来看看这套 Nano Banana 3，一次出的全套贴图，导入 Blender 实现的单面的视差层次效果。做快速概念验证，建筑立面或者远景道具，这套流确实快到飞起，基本不用再开 SP。轻量化资产可以直接跳过繁琐流程，把时间留给真正需要精雕细琢的核心模型。

## 屏幕文字原样收录（非口播）

约 00:21–00:27 的「ROOF MATERIAL BREAKDOWN」拆解页，逐张展示贴图：

- 页眉：`ROOF MATERIAL BREAKDOWN` / `NANO BANANA 3 VISUAL PERCEPTION → 64-STEP PARALLAX OCCLUSION MAPPING`
- `01 · BASE COLOR (ALBEDO)` / `1:1 SEAMLESS WEATHERED CLAY ROOF TILES`（风化陶土瓦，俯视）
- `02 · METRIC DEPTH` / `NANO BANANA 3 · 3D HILBERT RAINBOW DEPTH`（红橙色深度图）
- `03 · SURFACE NORMALS` / `NANO BANANA 3 · CAMERA-SPACE 3D NORMALS`（蓝紫色法线图）
- `04 · 16-BIT POM HEIGHT` / `DECODED DISPARITY RELIEF · 64-STEP RAYMARCH`（灰度高度图）
- 约 00:25 起同一页并排四张缩略图：`01 BASE COLOR`、`02 METRIC DEPTH`、`03 SURFACE NORMALS`、`04 16-BIT POM HEIGHT`
- Blender 大纲视图（Outliner）可见：`Scene Collection` 下有 `Camera`、`Cube`、`Light`、`Plane`、`Plane.001`、`Plane.002`，集合 `PB3_Parallax`，以及 `Point`；选中 Point 时属性里是点光源。
- 片尾：「快关注喵！」

提示词：全片没有出现任何提示词文字、参数面板或节点编辑器画面。
