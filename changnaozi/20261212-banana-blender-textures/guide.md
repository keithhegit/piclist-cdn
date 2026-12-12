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
