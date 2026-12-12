# 香蕉出全套贴图 + Blender 单面视差 - 抖音

> 源：抖音 RepinSky《是不是可以丢掉 Substance Painter 了？》 https://www.douyin.com/video/7717603651870575898
> 作者 RepinSky｜发布 2026-12-10 19:25（北京时间）｜29 秒
> 分析依据：作者 B 站同名片 https://www.bilibili.com/video/BV1eBCjzYEmV （抖音成片没下载下来）
> 标注约定：【视频】= 视频口播或画面里能看到的；【外部补充】= 视频没讲、从公开资料补的做法，不是视频原话，也没有经过实测。

## 一句话定位

【视频】作者用 Nano Banana 3 一次生成一整套屋顶瓦片贴图（底色、深度、法线、高度），导进 Blender 后，在一个平面上做出视差层次效果。作者的说法是：做快速概念验证、建筑立面或远景道具时，这套流程很快，「基本不用再开 SP」，可以把时间留给真正需要精雕的核心模型。

注意：这是 29 秒的效果展示，不是分步教程。视频没有展示 Nano Banana 的操作界面、提示词、Blender 节点，也没有展示导入设置。评论区有人说「流呢，别只说一半啊」。

## 视频里能确认的流程

1. 【视频】旧流程的痛点：以前做资产纹理，「总得切去 SP 折腾半天烘焙，画遮罩，导通道」。
2. 【视频】用 Nano Banana 3「一次出的全套贴图」。画面拆解页的标题是 `NANO BANANA 3 VISUAL PERCEPTION → 64-STEP PARALLAX OCCLUSION MAPPING`，也就是用 Nano Banana 3 的视觉感知能力出图，再做 64 步的 Parallax Occlusion Mapping（视差遮蔽映射）。
3. 【视频】拆解页依次展示四张图：
   - `01 · BASE COLOR (ALBEDO)`，副标题 `1:1 SEAMLESS WEATHERED CLAY ROOF TILES`：1:1 无缝的风化陶土瓦底色图。
   - `02 · METRIC DEPTH`，副标题 `NANO BANANA 3 · 3D HILBERT RAINBOW DEPTH`：Nano Banana 3 输出的 Hilbert 彩虹编码深度图，画面呈红橙色。
   - `03 · SURFACE NORMALS`，副标题 `NANO BANANA 3 · CAMERA-SPACE 3D NORMALS`：相机空间 3D 法线图，画面呈蓝紫色。
   - `04 · 16-BIT POM HEIGHT`，副标题 `DECODED DISPARITY RELIEF · 64-STEP RAYMARCH`：16 位 POM 高度图，由视差（disparity）解码得到，配合 64 步光线步进。
4. 【视频】导入 Blender，在单面上实现视差层次效果。Blender 视口里左边是瓦片效果面，旁边常放着一张参考平面（开头是齿轮机械贴图，中段是橙色深度样式图）。大纲视图里有 `Plane`、`Plane.001`、`Plane.002`，以及一个名为 `PB3_Parallax` 的集合，另有点光源 `Point`。PB3 大概指 Nano Banana 3，但这是推测，视频没有解释。
5. 【视频】适用场景：快速概念验证、建筑立面、远景道具、轻量化资产。

视频没有交代的环节：提示词原文、在哪个入口调用 Nano Banana 3（Gemini App、AI Studio 还是 API）、输出分辨率、深度图怎样解码成 16 位高度图、Blender 里 POM 节点怎么搭、UV 怎么处理、有没有烘焙。

## 上手顺序（含外部补充，按推断排列）

1. 【外部补充】先准备一张俯视、正交、光照均匀的无缝底色图。视频里的 01 就是这种「1:1 seamless」瓦片图。作者 12-11 在 GitHub 开源了做四方/两方连续贴图和验缝修复的 skill `ortho-tile`（仓库 2606360985/repinsky-gamedev-skills），B 站另有一条《AI生图总出"伪四方"接缝？我开源了一个游戏贴图验缝修复 Skill！》（2026-12-11 21:37 北京时间）。这能回应评论区「AI 出的四方连续是伪四方」的质疑，但它针对的是接缝问题，不是本视频的视差流程。
2. 【外部补充】把底色图交给 Nano Banana 3，分别要一张深度图和一张法线图。依据是 Google 官方文章《Promptable Visual Perception with Nano Banana 3》：Nano Banana 3 能按提示词把深度、法线输出成与原图像素对齐的 RGB 图，再用确定性的方法解码。
3. 【外部补充】把深度图解码成高度图。视频标注写的是「DECODED DISPARITY RELIEF」，即把深度（视差）解码成起伏高度，并输出 16 位。
4. 【外部补充】在 Blender 里把底色、法线、高度接到材质上，用 POM 在单个平面上做出凹凸层次。画面大纲里的 `PB3_Parallax` 集合可能就是这套节点或资产，但视频没有打开节点编辑器，无法确认。
5. 【视频】用在概念验证、建筑立面、远景道具这类轻量化资产上；核心模型仍按原来的精细流程做。

## 可复制提示词

**视频里没有出现任何提示词。** 下面两段来自公开整理的 Nano Banana 3 视觉感知提示词（GitHub smixs/visual-skills 的 `image/references/visual-perception.md`，内容与 Google 官方文章一致），【外部补充】，不是作者在视频里用的原文。

深度图（对应画面「3D HILBERT RAINBOW DEPTH」）：

```text
[TASK: MONOCULAR_METRIC_DEPTH] Produce a pixel-aligned metric depth map registered 1:1 to this image, using a continuous rainbow color gradient for true distance in meters (do not use any other colormap): black at 0m, dark red at 0.38m, red at 0.80m, orange at 1.28m, yellow at 1.83m, yellow-green at 2.47m, green at 3.23m, aquamarine at 4.14m, cyan at 5.28m, sky blue at 6.73m, blue at 8.71m, violet at 11.6m, magenta at 16.5m, pink at 27.4m, pale pink at 50m, and white at infinity. Calibrate foreground ground distance to camera geometry (close-ups ~0.5-2m, indoor rooms ~1.5-8m, large halls ~2.5-20m, outdoor streets starting around ~5-7m cyan/sky blue at the bottom border and receding to 30-80m+ pale pink and white sky) with sharp silhouettes and smooth planar gradients, zero textures, original colors, or shadows.
```

法线图（对应画面「CAMERA-SPACE 3D NORMALS」）：

```text
[TASK: SURFACE_NORMAL_ESTIMATION] Generate a camera-space 3D surface normal map aligned 1:1 with every pixel of this image (+x right, +y up, +z toward viewer; R = (1 - nx)/2 * 255, G = (1 + ny)/2 * 255, B = (1 + nz)/2 * 255): camera-facing (+Z) is light blue (128, 128, 255), left-facing (-X) is pinkish red (255, 128, 128), right-facing (+X) is teal (0, 128, 128), upward-facing (+Y) is light green (128, 255, 128), downward-facing (-Y) is purple (128, 0, 128), tilted up+camera is pale cyan (128, 218, 218), tilted down+camera is indigo-violet (128, 37, 218), tilted left+camera is orchid pink (218, 128, 218), and tilted right+camera is medium blue (37, 128, 218). Preserve flat planes, smooth curved surfaces, thin structures, and sharp orientation boundaries. Surfaces facing directly toward the camera (+Z) must be solid, uniform light blue (128, 128, 255), not pink, purple, violet, or magenta. Strip away all lighting, shadows, and textures.
```

【外部补充】同一份资料提醒：输出要用 PNG（`mime_type="image/png"`），JPEG 压缩会破坏深度图的 RGB 值；官方建议 2K 分辨率、thinking 设为 high。屋顶这类平面的深度范围很小，上面深度提示词里的距离标定是按场景写的，用在贴图上可能需要改写，这一点没有实测。

作者的无缝瓦片提示词（【外部补充】，出自作者开源的 ortho-tile 示例「古建灰陶瓦」，原文注明用内置 ImageGen 生成，不是 Nano Banana 3，也不是本视频）：

```text
[1. Projection] Generate exactly one square top-down game texture of historic Chinese gray earthenware roof tiles, seen straight down perpendicular to the plane of the roof surface: orthographic elevation, perfectly straight horizontal courses, no perspective or changing scale. A 1.2 m square sampled from the uninterrupted middle of an old roof.

[2. Lighting] Flat diffuse overcast light, even exposure across all rows and all corners. Subtle natural contact darkening just underneath individual overlapping ceramic lips. No hard directional light.

[3. Style] Photorealistic environment material, quiet weathered charcoal and slate-gray clay tones, granular matte fired clay with fine pitting, subtle scuffs and understated uneven edges. Broad flat field of tile faces and short lightly curved lower lips. Historically plausible aged unglazed gray clay shingles, no modern metal or colored glaze.

[4. Exact geometry] A running-bond shingle layout of precisely SIX evenly spaced horizontal courses and FOUR tile periods across each course, with a 30 cm horizontal pitch and 20 cm exposed vertical pitch. The six courses in order from top to bottom are A-B-A-B-A-B. Every A course has vertical butt joints at x=0%,25%,50%,75%,100%, creating four whole tiles. Every B course has vertical butt joints at x=12.5%,37.5%,62.5%,87.5%, creating three whole central tiles plus two matching half tiles at the left and right edges. This is an exact half-tile offset. Every tile has the same width, and the same exposed height. Course boundaries are straight, unbroken, and located at y=0%,16.67%,33.33%,50%,66.67%,83.33%,100%. The horizontal overlap lips should be shallow and follow these courses as an ordinary repeating roof pattern.

[5. Tiling and surface variation] The image is a seamless texture swatch cut out of a larger infinite roof field. At left/right, each A row joins its counterpart along a normal narrow vertical joint and each B row's split faces join into one standard-width tile, with the same exposure and edge curve. At top/bottom, the last B course is followed by the first A course of the next swatch, with the identical pitch, overlap direction, and alternate placement. At all four edges use ordinary repeated tiles. Vary surface grain and gray tones a little within tiles, and keep large marks, moss clumps, or distinctive one-off details out of the image.

[6. Exclusions] No ridge, eaves, roof outline, decorative end caps, cylindrical ridges running down the roof, architectural scenery, sky, perspective view, text, border, vignette, wind-blown debris, major damage, highlighted center, or watermark. Return only the seamless square material image.
```

## 坑与争议

- 【视频】视频只展示结果，没有步骤，照着视频本身复现不了完整流程。
- 评论区（抖音页面公开评论，只作参考）：
  - 「一个做layer一个unique纹理，根本不是一个方向…」：Substance Painter 做的是分层材质，和 AI 生成单张独特贴图不是一回事。
  - 「目前来说，个人项目做着玩了解 AI 技术是可以的，实际工作 90% 都是用不了的，而且一般这种二方四方贴图，同项目基本上都有智能材质球…」
  - 「实际上ai出的四方连续基本上都是伪四方，看着像，实际上连不起来」；也有人求四方连续提示词。
  - 「远景道具用视差贴图的话估计游戏最后都做不完优化」：POM 逐像素光线步进有性能成本。
  - 「能画UV？」「这应该是SD的功能吧」「流呢，别只说一半啊」。
- 【外部补充】Google 官方文章列出的局限：生成结果偶尔偏离约定的颜色编码，或残留原图纹理；深度图在轮廓边缘可能出现错误的「飞点」；绝对尺度不如专用深度模型准；生成比专用视觉模型慢、贵，适合离线使用。

## 适合谁

【视频】做快速概念验证、建筑立面、远景道具、轻量化资产的人，以及想少开 Substance Painter 的独立开发者。按评论区的看法，正式项目里的精细资产、分层材质和性能敏感场景，不宜直接照搬。

## 来源

- 抖音原片：https://www.douyin.com/video/7717603651870575898
- 作者 B 站同名片：https://www.bilibili.com/video/BV1eBCjzYEmV
- 作者 GitHub（ortho-tile）：https://github.com/2606360985/repinsky-gamedev-skills
- Google《Promptable Visual Perception with Nano Banana 3》：https://aistudio.google.com/learn/visual-perception-with-nano-banana-3
- 提示词整理：https://github.com/smixs/visual-skills/blob/main/image/references/visual-perception.md

## 公开提示词汇总

> 汇总时间：2026-12-12（Asia/Shanghai）。范围：作者 RepinSky 公开页面 + 与「Nano Banana 3 出底色/深度/法线/高度 → Blender 单面视差」相关的第三方公开提示词。**只收录公开原文，不改写、不补写。** 攻略正文「可复制提示词」里已有的三段在此再次列出并标明「攻略中已收录」，攻略与逐字稿正文未改动。
>
> 检索说明：Grok CLI 未登录（`~/.grok/auth.json` 不存在），本汇总改用实时网页检索与页面抓取。抖音桌面页/分享页未能稳定抓取正文；B 站评论 API 返回 -352；B 站简介依据本地已抓到的搜索/yt-dlp 元数据与 WebFetch 页面。

### 查过但没找到提示词的地方

| 来源 | 结论 |
|---|---|
| 抖音原片画面/口播（29 秒） | 无任何提示词文字、参数面板或节点画面（逐字稿已核） |
| 抖音简介 | 仅话题标签 + 标题复述；未见提示词 |
| 抖音公开评论（ldjson 抽样） | 有人求提示词（「大大求下提示词」），**未见作者置顶或回复给出提示词原文** |
| B 站同名片 BV1eBCjzYEmV 简介 | 仅话题标签：`#Blender#SubstancePainter#3D建模#游戏开发#独立游戏#AI绘图#PBR材质#视差贴图#技术美术#工作流`，**无提示词** |
| B 站同名片评论区 | 本环境 API 被风控（code -352），**未能核验是否有作者置顶提示词** |
| B 站《AI生图总出“伪四方”接缝？…》BV12YC4z2EbR 简介 | 说明 ortho-tile 工作流并给 GitHub 链接，**简介正文不含提示词原文**（提示词在仓库内） |
| B 站《…Nano Banana3 + Three.js…》BV1Z3CBzhEWX 简介 | 讲法线/深度/粗糙度 + 着色器视差，**简介无提示词原文** |
| 作者 GitHub `ortho-tile/examples/autumn-leaf-grass/` | **无独立 `prompts.md`**；完整示例提示词写在 `references/prompt-framework.md` 第 6 节（见下） |
| 仓库 `game-vn-studio` | 视觉小说切图提示词，**与本贴图/视差流程无关，不收录** |
| 高度图 / Blender POM 节点提示词 | **未找到**作者或第三方公开的「高度图生成提示词」或 Blender POM 节点搭建提示词；视频标注为从深度/视差**解码**得到 16-bit POM height |

### A. 攻略中已收录（再列原文）

#### A1. Nano Banana 3 度量深度图（Hilbert 彩虹）

- **适用步骤**：深度（METRIC DEPTH / 3D HILBERT RAINBOW DEPTH）
- **发布方**：第三方整理（smixs/visual-skills；与 Google DeepMind《Promptable Visual Perception with Nano Banana 3》及 cookbook 笔记本一致），**非作者本视频原文**
- **出处**：[smixs visual-perception.md](https://github.com/smixs/visual-skills/blob/main/image/references/visual-perception.md) · [Google 文章](https://aistudio.google.com/learn/visual-perception-with-nano-banana-3) · [cookbook 笔记本](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Promptable_visual_perception.ipynb)
- **原文完整**：是（与 smixs 校准标准提示词一致）
- **攻略中已收录**：是

```text
[TASK: MONOCULAR_METRIC_DEPTH] Produce a pixel-aligned metric depth map registered 1:1 to this image, using a continuous rainbow color gradient for true distance in meters (do not use any other colormap): black at 0m, dark red at 0.38m, red at 0.80m, orange at 1.28m, yellow at 1.83m, yellow-green at 2.47m, green at 3.23m, aquamarine at 4.14m, cyan at 5.28m, sky blue at 6.73m, blue at 8.71m, violet at 11.6m, magenta at 16.5m, pink at 27.4m, pale pink at 50m, and white at infinity. Calibrate foreground ground distance to camera geometry (close-ups ~0.5-2m, indoor rooms ~1.5-8m, large halls ~2.5-20m, outdoor streets starting around ~5-7m cyan/sky blue at the bottom border and receding to 30-80m+ pale pink and white sky) with sharp silhouettes and smooth planar gradients, zero textures, original colors, or shadows.
```

#### A2. Nano Banana 3 相机空间法线

- **适用步骤**：法线（SURFACE NORMALS / CAMERA-SPACE 3D NORMALS）
- **发布方**：第三方整理（同上），**非作者本视频原文**
- **出处**：同上
- **原文完整**：是
- **攻略中已收录**：是

```text
[TASK: SURFACE_NORMAL_ESTIMATION] Generate a camera-space 3D surface normal map aligned 1:1 with every pixel of this image (+x right, +y up, +z toward viewer; R = (1 - nx)/2 * 255, G = (1 + ny)/2 * 255, B = (1 + nz)/2 * 255): camera-facing (+Z) is light blue (128, 128, 255), left-facing (-X) is pinkish red (255, 128, 128), right-facing (+X) is teal (0, 128, 128), upward-facing (+Y) is light green (128, 255, 128), downward-facing (-Y) is purple (128, 0, 128), tilted up+camera is pale cyan (128, 218, 218), tilted down+camera is indigo-violet (128, 37, 218), tilted left+camera is orchid pink (218, 128, 218), and tilted right+camera is medium blue (37, 128, 218). Preserve flat planes, smooth curved surfaces, thin structures, and sharp orientation boundaries. Surfaces facing directly toward the camera (+Z) must be solid, uniform light blue (128, 128, 255), not pink, purple, violet, or magenta. Strip away all lighting, shadows, and textures.
```

#### A3. 古建灰陶瓦 · 六槽生图（无缝底色）

- **适用步骤**：底色 / 无缝贴图（BASE COLOR）
- **发布方**：**作者本人**（GitHub `ortho-tile` 示例；原文注明用**内置 ImageGen**，不是 Nano Banana 3，也不是本 29 秒视频）
- **出处**：[ancient-staggered-roof/prompts.md](https://github.com/2606360985/repinsky-gamedev-skills/blob/main/ortho-tile/examples/ancient-staggered-roof/prompts.md)
- **原文完整**：是
- **攻略中已收录**：是（仅六槽生图段）

```text
[1. Projection] Generate exactly one square top-down game texture of historic Chinese gray earthenware roof tiles, seen straight down perpendicular to the plane of the roof surface: orthographic elevation, perfectly straight horizontal courses, no perspective or changing scale. A 1.2 m square sampled from the uninterrupted middle of an old roof.

[2. Lighting] Flat diffuse overcast light, even exposure across all rows and all corners. Subtle natural contact darkening just underneath individual overlapping ceramic lips. No hard directional light.

[3. Style] Photorealistic environment material, quiet weathered charcoal and slate-gray clay tones, granular matte fired clay with fine pitting, subtle scuffs and understated uneven edges. Broad flat field of tile faces and short lightly curved lower lips. Historically plausible aged unglazed gray clay shingles, no modern metal or colored glaze.

[4. Exact geometry] A running-bond shingle layout of precisely SIX evenly spaced horizontal courses and FOUR tile periods across each course, with a 30 cm horizontal pitch and 20 cm exposed vertical pitch. The six courses in order from top to bottom are A-B-A-B-A-B. Every A course has vertical butt joints at x=0%,25%,50%,75%,100%, creating four whole tiles. Every B course has vertical butt joints at x=12.5%,37.5%,62.5%,87.5%, creating three whole central tiles plus two matching half tiles at the left and right edges. This is an exact half-tile offset. Every tile has the same width, and the same exposed height. Course boundaries are straight, unbroken, and located at y=0%,16.67%,33.33%,50%,66.67%,83.33%,100%. The horizontal overlap lips should be shallow and follow these courses as an ordinary repeating roof pattern.

[5. Tiling and surface variation] The image is a seamless texture swatch cut out of a larger infinite roof field. At left/right, each A row joins its counterpart along a normal narrow vertical joint and each B row's split faces join into one standard-width tile, with the same exposure and edge curve. At top/bottom, the last B course is followed by the first A course of the next swatch, with the identical pitch, overlap direction, and alternate placement. At all four edges use ordinary repeated tiles. Vary surface grain and gray tones a little within tiles, and keep large marks, moss clumps, or distinctive one-off details out of the image.

[6. Exclusions] No ridge, eaves, roof outline, decorative end caps, cylindrical ridges running down the roof, architectural scenery, sky, perspective view, text, border, vignette, wind-blown debris, major damage, highlighted center, or watermark. Return only the seamless square material image.
```

### B. 作者公开 · 此前攻略未全文收录

#### B1. 古建灰陶瓦 · 模式 A 十字修复

- **适用步骤**：无缝贴图修缝（Mode A cross-heal，编辑 `rolled_cross.png`）
- **发布方**：**作者本人**
- **出处**：[ancient-staggered-roof/prompts.md](https://github.com/2606360985/repinsky-gamedev-skills/blob/main/ortho-tile/examples/ancient-staggered-roof/prompts.md)
- **原文完整**：是

```text
Repair only the narrow plus-shaped joins at the exact middle of the provided square roof-tile texture, y=50% and x=50%. Preserve the original six-course staggered shingle layout, charcoal-gray earthenware color, dimensions, framing and positions of every existing tile and left/right joint.

The horizontal join at y=50% falls at an existing row transition, with the upper tile's curved lip and the next row directly underneath it. Make this one normal, continuous, crisp ceramic overlap of the same shallow depth, contrast and downward direction as the other five row edges. Keep the ends of the vertical butt joints on their existing alternate positions above and below it. The vertical join at x=50% alternates between a real thin butt joint in some rows and the middle of a broad tile face in the other rows. Retain the real joints in their exact positions. Smoothly reconnect the uninterrupted ceramic grain in the tile faces where that center line falls inside a face. Preserve fine grain and lip contours rather than softening the contact edge. Work within 1.5% of the canvas size on either side of those lines. Leave the rest of the image as it is. Keep the orthographic top-down view, six rows, half-tile interleave, and matte flat light. No added joints, rows, borders, text, or debris.
```

#### B2. 人行道混凝土 · 六槽生图

- **适用步骤**：底色 / 无缝贴图
- **发布方**：**作者本人**（注明 Codex 内置 ImageGen）
- **出处**：[sidewalk-concrete/prompts.md](https://github.com/2606360985/repinsky-gamedev-skills/blob/main/ortho-tile/examples/sidewalk-concrete/prompts.md)
- **原文完整**：是

```text
Strict 90-degree straight-down orthographic nadir view. One square 1:1 flat 1024 × 1024 game texture covering a 2 m × 2 m area of a pedestrian sidewalk. View perpendicular to the surface, completely flat projection, axes parallel to the image borders, no perspective, no horizon.

Flat shadowless diffuse overcast illumination. Uniform exposure, neutral white balance and brightness across the entire square, including all four corners. Matte base color, no directional shadows or lighting gradients.

Photorealistic concrete base-color texture with clearly readable joints and natural fine-scale detail, suitable for a physically based game material.

Weathered light warm-gray square precast concrete pavers, each nominally 25 cm wide, in a strictly axis-aligned square stack-bond grid. Exactly eight grid periods per axis and eight narrow straight evenly spaced horizontal and eight vertical grout lines. Center the grout lines at 6.25%, 18.75%, 31.25%, 43.75%, 56.25%, 68.75%, 81.25%, and 93.75% along each axis so the outer edges bisect the outermost pavers and there is no perimeter grout line. Grout intersections form simple right angles across the entire image. Narrow matte mid-gray joints about 5–7 mm wide, very slight natural wear to the concrete edges, fine mineral aggregate and tiny pores on paver faces, subtle low-contrast warm and cool gray variation with no isolated standout slab.

Fill the frame edge to edge at the same scale and density. Opposite edges continue the exact same joint positions, straight lines, paver faces and concrete grain; the two matching half-pavers form one full paver upon repetition. Consistent texture, spacing and tone along all four edges, no prominent stains, chips, clusters or focal point.

No frame, perimeter seam, border, margins, curbs, paving transitions, landscaping, vegetation, tactile paving, debris, large cracks, painted markings, text, watermarks, depth of field, glare, vignette, directional highlights, or 3D material display. Output just the one square texture.
```

#### B3. 人行道混凝土 · 简短对照

- **适用步骤**：底色 / 无缝贴图（作者用作对照，实测网格更差）
- **发布方**：**作者本人**
- **出处**：同上
- **原文完整**：是

```text
Generate one square 1024 × 1024 seamless tileable photorealistic base-color texture of a warm-gray concrete pedestrian sidewalk, viewed directly from above. The 2 m × 2 m patch has an axis-aligned 8 × 8 grid of 25 cm square concrete pavers, thin gray grout and subtle weathering. Fill the entire image with the paving.
```

#### B4. 人行道混凝土 · 模式 A 十字修复

- **适用步骤**：无缝贴图修缝
- **发布方**：**作者本人**
- **出处**：同上
- **原文完整**：是

```text
Edit the provided image to seamlessly heal ONLY the visible straight horizontal seam line running across the vertical center (y = 50%) and the straight vertical seam line running down the horizontal center (x = 50%), which form a '+' cross in the middle of the image.

CRITICAL PRESERVATION & HEALING RULES:
1. Keep all four outer corners and outer perimeter regions completely unchanged in layout, color, texture density, and exact pixel placement.
2. Along the central '+' cross band only, naturally blend, complete, and reconnect any cut-off concrete paver faces and thin grout joints so there is zero straight repair line, zero sharp cutoff, and zero blurry smudge. Preserve the existing eight evenly spaced grid periods in each axis and the exact joint centerlines; no additional joints or rerouting. Keep the grout straight and the outer halves of the pavers.
3. Match the exact photorealistic matte warm-gray concrete base-color texture, element scale, color palette, and 100% flat shadowless overcast lighting of the surrounding quadrants.
4. Do NOT add frames, borders, text, or directional shadows. Keep the surface strictly 90-degree orthographic top-down. Return the same square framing.
```

#### B5. 雨后停车位植草砖 · 六槽生图

- **适用步骤**：底色 / 无缝贴图
- **发布方**：**作者本人**（内置 ImageGen）
- **出处**：[parking-grass-pavers/prompts.md](https://github.com/2606360985/repinsky-gamedev-skills/blob/main/ortho-tile/examples/parking-grass-pavers/prompts.md)
- **原文完整**：是

```text
Strict 90-degree straight-down orthographic nadir view. One square 1:1 environment texture, 1024×1024 target, representing a level 1.6 m × 1.6 m patch of parking-bay pavement. The camera is perfectly perpendicular, with no perspective, tilt, or horizon.

Even diffuse light under a uniform gray overcast sky just after rain. No directional sunlight, strong shadow, exposure gradient, or corner darkening. Water shows only a soft subdued gray sky tone.

Photorealistic outdoor parking-lot concrete material. Clear, crisp fabric of weathered fine aggregates, matte damp cement, small worn chamfers and dark moist soil. Natural subdued colors, readable at game camera distance.

A heavy-duty cast-concrete grass-paver lattice of EXACTLY 8 columns by 8 rows of recessed square openings. Openings are the same width and centered at 6.25%, 18.75%, 31.25%, 43.75%, 56.25%, 68.75%, 81.25%, 93.75% along each axis. Grid pitch 20 cm, each opening about 12 cm wide. Straight, even, connected load-bearing gray concrete webs between the openings, aligned with the image edges, with very slight wear and quiet mottling. Openings are actual shallow square cavities with a readable rim. About half contain loose tufts of low muted green weeds and a few broadleaf sprouts rooted in dark earth. Around one fifth contain distinct small shallow rain puddles pooled inside their recesses, with a soft gray-blue water surface, a dark wet margin and a few blades of grass at the edge. Remaining openings show moist compacted soil or fine grit. Let the water, weeds and soil form different silhouettes across the openings, spread naturally and without a large cluster. All vegetation and standing water stay inside individual openings, below or only slightly above the concrete rims.

The tiled lattice fills the entire square. Opposite sides match geometrically. Each image edge passes through the middle of a concrete web between cavity rows, leaving approximately 4 cm of unobstructed concrete from the nearest cavity rim to the edge. No cavity, weed blade, puddle, module outline or distinct chip crosses this band. The concrete continues in tone and grain across all four canvas edges, so the two half-width webs join into one normal-width web when repeated. Distribute the grass and puddles quietly across the full grid including near the edges; no central patch or signature puddle.

No curb, asphalt strip, parking paint, text, vehicle, tire tread, framing outline, vignette, glossy sheen across the concrete, blue sky reflection, puddle outside the holes, tall lawn grass, moss-covered concrete, borders, margins or watermark. Return only a single top-down texture square.
```

#### B6. 雨后停车位植草砖 · 模式 A 十字修复

- **适用步骤**：无缝贴图修缝
- **发布方**：**作者本人**
- **出处**：同上
- **原文完整**：是

```text
Edit this provided square texture only to repair the two fine straight joins at x=50% and y=50%. These two joins make a narrow plus sign and run exclusively down the centers of concrete webs. They are fine discontinuities in the gray concrete grain, not holes or grout.

Repair only the gray concrete within about 1.4% of the canvas width on either side of each join. Carry the same fine aggregate texture and damp concrete tone across the lines without blurring them. Preserve all 64 square recesses exactly where they are, with the same edges, shape, puddles, weeds, soil and natural wear. Keep the 8×8 grid, its exact spacing, all outside content, the crop and the square framing. Do not add holes, puddles, stripes, markings, borders, directional shadows or text. Keep the perpendicular top-down orthographic view.
```

#### B7. 秋叶草地 · 六槽完整示例（无独立 prompts.md）

- **适用步骤**：底色 / 无缝贴图
- **发布方**：**作者本人**（`prompt-framework.md` 第 6 节写明：该原文生成了 `examples/autumn-leaf-grass/` 展示样例）
- **出处**：[prompt-framework.md](https://github.com/2606360985/repinsky-gamedev-skills/blob/main/ortho-tile/references/prompt-framework.md)
- **原文完整**：是

```text
Strict 90-degree straight-down orthographic nadir view, 1:1 square flat game texture tile covering a uniform 2m x 2m meadow ground patch. Camera perfectly perpendicular to the ground plane with zero perspective distortion, zero tilt, and zero horizon.

100% flat, shadowless, diffuse overcast ambient illumination evenly distributed across the entire canvas. Uniform exposure and white balance from center to every corner; zero directional sunlight, zero cast shadows, zero bright hotspot, zero edge darkening or radial vignette.

Hand-painted stylized RPG environment texture (inspired by Genshin Impact and Breath of the Wild painterly terrain art), crisp expressive gouache brushwork, readable layered leaf and grass shapes, clean form definition without muddy photo noise.

Lush muted autumn olive-emerald and sage grass blades interspersed with soft mossy meadow turf, evenly scattered with crisp hand-painted fallen maple, oak, and birch leaves in burnt crimson (#B83A24), warm ochre gold (#D99B26), amber orange (#D66424), and russet brown (#7A4326), plus tiny clover sprigs and occasional subtle matte pebbles. Balanced density (~65% autumn grass turf, ~35% scattered fallen leaves).

Homogeneous, balanced element distribution and consistent small-to-medium leaf scale from the exact center all the way to all four outer edges. Elements near borders maintain natural spacing without shrinking or fading out. NO central focal point, NO big pile of leaves, NO large bald dirt patch, NO sweeping diagonal twigs or branches.

No borders, no frames, no margins, no depth-of-field blur, no lens vignette, no text, no watermarks, no specular glare.
```

#### B8. 六槽主骨架（可复用模板）

- **适用步骤**：底色 / 无缝贴图（组装用骨架，含占位符）
- **发布方**：**作者本人**
- **出处**：[prompt-framework.md](https://github.com/2606360985/repinsky-gamedev-skills/blob/main/ortho-tile/references/prompt-framework.md)
- **原文完整**：是（骨架；`[STYLE_BLOCK]` / `[MATERIAL_BLOCK]` 等需另填）

```text
[1. ORTHOGRAPHIC PROJECTION LOCK]
Strict 90-degree straight-down orthographic nadir view, 1:1 square flat game texture tile covering a uniform [WORLD_SIZE, e.g., 2m x 2m] surface. Camera perfectly perpendicular to the ground plane with zero perspective distortion, zero tilt, and zero horizon.

[2. FLAT OVERCAST LIGHTING LOCK]
100% flat, shadowless, diffuse overcast ambient illumination evenly distributed across the entire canvas. Uniform exposure and white balance from center to every corner; zero directional sunlight, zero long cast shadows, zero bright hotspot, zero edge darkening or radial vignette.

[3. ART STYLE & BRUSHWORK]
[STYLE_BLOCK — pick from Section 2].

[4. MATERIAL SUBJECT & FREQUENCY BALANCE]
[MATERIAL_BLOCK — pick or adapt from Section 3, specifying primary base, secondary accents, micro-grain, and exact palette. For a regular grid, include the period counts, pitch, feature dimensions, and center coordinates from the grid specification].

[5. EDGE CONTINUITY & ANTI-HERO RULES]
Homogeneous, balanced element distribution and consistent feature scale from the exact center all the way to all four outer edges. Elements near borders maintain natural spacing without shrinking, curving inward, or fading out. NO central focal point, NO hero rock/leaf cluster, NO large bald empty patch, and NO sweeping diagonal branch or crack that draws the eye.
[Name the repeating axes. For a regular grid, state the crop phase and describe how joints or rims meet across each repeating edge. For a strip, specify trim or margins on the other axis and keep those edges out of the repetition request].

[6. EXPLICIT EXCLUSIONS]
No borders, no frames, no margins, no depth-of-field blur, no lens vignette, no text, no watermarks, no 3D showcase sphere/cube, no specular glare.
```

#### B9. 通用 Mode A 十字修复模板

- **适用步骤**：无缝贴图修缝（通用模板，含 `[SUBJECT_ELEMENTS]` / `[STYLE_NAME]` 占位）
- **发布方**：**作者本人**
- **出处**：同上
- **原文完整**：是（模板）

```text
Edit the provided image to seamlessly heal ONLY the visible straight horizontal seam line running across the vertical center (y = 50%) and the straight vertical seam line running down the horizontal center (x = 50%), which form a '+' cross in the middle of the image.

CRITICAL PRESERVATION & HEALING RULES:
1. Keep all four outer corners and outer perimeter regions completely unchanged in layout, color, texture density, and exact pixel placement.
2. Along the central '+' cross band only, naturally blend, complete, and reconnect any cut-off [SUBJECT_ELEMENTS, e.g., grass tufts, fallen autumn leaves, moss patches] so there is zero straight line, zero sharp cutoff, and zero blurry smudge.
3. Match the exact [STYLE_NAME, e.g., hand-painted stylized RPG brushwork], element scale, color palette, and 100% flat shadowless overcast lighting of the surrounding quadrants.
4. Do NOT add frames, borders, text, or directional shadows. Keep the surface strictly 90-degree orthographic top-down.
```

### C. 相关链接（便于核验）

- 抖音：https://www.douyin.com/video/7717603651870575898
- B 站同名片：https://www.bilibili.com/video/BV1eBCjzYEmV
- B 站验缝 Skill：https://www.bilibili.com/video/BV12YC4z2EbR
- B 站 Nano Banana3 + Three.js 重光（相关但简介无提示词）：https://www.bilibili.com/video/BV1Z3CBzhEWX
- 作者 ortho-tile：https://github.com/2606360985/repinsky-gamedev-skills/tree/main/ortho-tile

