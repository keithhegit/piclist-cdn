# PixRenderer：5B 去 VAE 流式渲染把灰模变成写实视频 - 抖音

> **来源**：抖音 · 智子矩阵（屏上角标「智子矩阵 · 开源实测」）
> **正式链接**：https://www.douyin.com/video/7724252625780133139 （短链 https://v.douyin.com/QC5RNOxrKLU/ ）
> **作品 id**：7724252625780133139 · **发布**：2026-12-28 15:25（Asia/Shanghai） · **时长**：68.35 秒
> **原标题**：传统渲染真要坐不住了？新开源5B工具，灰模每秒25帧变实拍
> **调研时间**：2026-12-29 01:10 左右（Asia/Shanghai）。仓库核对到提交 `f2363cd`（2026-12-28 23:00，Asia/Shanghai）。本次只读文档、论文和页面，没有在 GPU 上实际运行。

## 一句话定位

**PixRenderer** 是新加坡国立大学（NUS）等团队开源的 5B「生成式参考渲染」模型：输入一段结构视频（灰模、语义图、深度、线稿、线框、点云、骨骼、人体网格、火柴人等），再给一段英文提示词和可选的首帧/参考图，它就按 12 帧一块流式输出 1280×704、24 fps 的成品视频。推理时完全不用 3D VAE。它不是传统渲染器的替代品，而是把引擎或白模动画「翻译」成写实或风格化画面的视频生成模型。

## 视频口径 vs 仓库一手核验

| 视频说法 | 一手来源核对 | 结论 |
|---|---|---|
| 新加坡国立团队 / Show Lab 开源 | 论文作者单位为 NUS、LIGHTSPEED、CUHK(SZ)、SLAI、HKUST(GZ)，通讯作者 Mike Zheng Shou（NUS） | 基本一致。「Show Lab」是视频的说法，论文署名里没有写实验室名 |
| 5B 实时渲染器 | README：基于 Wan2.2-TI2V-5B 的 5B 模型，推理不用 VAE，每 12 帧 4 步 | 一致 |
| 代码、权重和数据集全都免费开放商用 | 代码和权重是 Apache-2.0，可以商用。公开的 [PixRenderer-Data](https://huggingface.co/datasets/Enderfga/PixRenderer-Data) 是 CC BY 4.0 的体型基准（256 条），不是完整训练集。HF 模型卡写明：约一半训练片段来自公开的 SolarRenderer 数据集，其余来自「条款限制为非商业研究或不允许再分发」的来源，没有放出 | **部分不符**。代码和权重可商用；训练数据没有全部公开，公开部分里 UnrealZoo 片段是 CC BY-NC 4.0（非商用） |
| 每 12 帧流式输出，长时显存恒定 | docs/streaming.md：首块 9 帧，之后每块 12 帧；流记住参考图、首块和最近 9 个潜帧（36 帧），显存一次分配、不随长度增长 | 一致 |
| 头身比误差降 61% | README：比同为 5B 的流式 EdenLive 低 61%（项目页 0.0733 对 0.1861） | 一致，比较对象是 EdenLive |
| 草图偏色率从 44.5% 降到 39.0% | README：颜色泄漏 39.0%，同模型加 3D VAE 为 44.5% | 一致 |
| 同等画质下单卡提速 2.1 倍、首帧响应快 2.3 倍、峰值显存省 46% | 对比对象是「同一个模型加上 3D VAE」。论文表 4：单卡 2.79 → 5.83 FPS；峰值显存 39.27 → 21.34 GiB；响应延迟 3.94 → 1.71 秒 | 一致，但这是相对提速，不是绝对帧率 |
| 双工作站显卡上最高每秒 25.65 帧实时出片 | 项目页：「25.65 FPS at 1280×704 on two workstation GPUs」「Deployment setting: 8-bit weights, three steps per block after the first」。论文只写「two workstation GPUs」，没有写具体显卡型号 | 数字和条件一致。**但 README 明确写：论文 25.65 FPS 背后的双卡 8-bit 引擎还不在本次发布里** |
| 单卡本地跑需要 24G 显存；离线全帧版需 32GB；双卡 25 帧引擎后续放出 | README / docs：流式模型需要 24 GB 显存的 CUDA 显卡，离线模型 32 GB；双卡 8-bit 引擎「not part of this release yet」 | 一致，视频这部分说得比较老实 |
| 首次运行下载 10GB 权重 + 11GB 文本编码器 | README 原文一致 | 一致 |
| 两行命令、ComfyUI 三节点、--upscale 4K、Hugging Face 网页版 | 仓库有 `scripts/render.py`、`comfyui/`（Loader / Render / 4K 三个节点）、`--upscale` 输出 3840×2112、HF Space | 一致。注意「两行命令」指 clone + 安装，真正渲染还要第三条命令 |

## 核心原理与能力

| 项目 | 内容（来源） |
|---|---|
| 底座 | Wan2.2-TI2V-5B 微调；蒸馏用 AnyFlow 2.0；4K 精修用 FlashVSR-v1.1 加自研 readout（README） |
| 输入端 | 5.5M 因果结构编码器代替输入 3D VAE；训练时随机旋转色相，减少草稿颜色渗入成片（README、论文） |
| 主干 | 5B 因果 transformer，每块 4 步去噪；结构只读一次并缓存 KV（docs/streaming.md） |
| 输出端 | 26.7M readout（论文称 feature-coupled streaming decoder）直接把隐藏状态变成像素，代替 555M 的 Wan 3D VAE 解码器；论文称解码比 Wan 3D VAE 快 25.7 倍 |
| 输入类型 | 灰模、语义图、深度、线稿、线框、点云、物体遮罩加骨骼、人体网格、3D 框、火柴人；不用指定类型，也没有固定调色板（docs/inference.md） |
| 风格控制 | 提示词（英文一段，描述成品画面）；首帧图（控制最强，会成为第 0 帧，必须和结构第 0 帧对齐）；或参考图（只给风格，不是视频中的一帧） |
| 跟随强度 | `--strength`：1 保留布局、镜头、动作和细边缘；0.6 细边缘跟得松一些；0.25 最松（骨骼、框、火柴人用 0.35） |
| 角色替身 | 方块、球或火柴人可以只提供动作；角色以首帧给出，成片保留角色自己的头身比例 |
| 输出 | 1280×704、24 fps（论文称 720p）；`--upscale` 二次精修到 3840×2112 |
| 两个模型 | 流式（默认）：先 9 帧再每次 12 帧，适合交互和长视频；离线 PixRenderer-Bi（`--variant offline`）：整段一起算，短片质量更好，长片按 161 帧窗口拼接 |
| 快速档 | `--fast`：首块之后每块 3 步，记忆缩短到 4 个潜帧；这是论文部署设置的步数安排，但论文帧率还依赖双卡和 8-bit 权重 |
| 接入方式 | 命令行、Python API（`renderer.stream()` 可边从引擎取帧边渲染）、ComfyUI 三节点加浏览器页面、HF Space；另附给 coding agent 写提示词的 `skills/pixrenderer/SKILL.md`。仓库没有 Blender / UE / Three.js 插件 |
| 训练 | 提供全部训练阶段代码；配置按单机 8 卡，阶段 1 每卡最多 62 GB、阶段 2 最多 71 GB（docs/training.md），不适合消费级显卡 |

## 速度、硬件与 3060 可行性

| 场景 | 数字 | 条件与来源 |
|---|---|---|
| 单卡流式 | 5.83 FPS | 论文表 4，1280×704，BF16，单张「workstation GPU」（未写型号）；同模型加 3D VAE 为 2.79 FPS |
| 单卡峰值显存 | 21.34 GiB（带 3D VAE 为 39.27 GiB） | 论文表 4 |
| 单卡块延迟 | 2.06 秒（带 3D VAE 为 4.30 秒） | 论文图 1 表格，一个 12 帧块 |
| 双卡实时 | 25.65 FPS | 两张工作站 GPU 流水线，8-bit 权重，首块后每块 3 步，1280×704；**该引擎未随本次发布** |
| 官方最低显存 | 流式 24 GB；离线 32 GB；4K 精修 24 GB 显存加 36 GB 内存 | README、docs/inference.md、comfyui/README.md |
| Mac 社区移植 | Q4 峰值 14.45 GiB 统一内存，M3 Max 上约 0.23–0.38 FPS | [mlx-pixrenderer](https://github.com/vanch007/mlx-pixrenderer)（第三方，Apache-2.0），只支持 Apple Silicon |

**RTX 3060（Developer Win11）评估**：官方 CUDA 版本要求 24 GB 显存，3060 桌面版显存为 12 GB（笔记本版更低），差距一半左右。官方仓库没有提供 CUDA 量化权重或低显存卸载选项；HF 上的两个量化版本是 MLX 格式，只能在 Mac 上用。仓库唯一的 issue 和文档里也没有 3060 或 12 GB 的实测。**结论：按现有官方发布，3060 跑不了本地版**；本次没有实机测试。可行的替代是免安装的 [Hugging Face Space](https://huggingface.co/spaces/Enderfga/PixRenderer)（ZeroGPU，只渲染结构视频的前 10 秒，不提供离线模型和 4K）。

## 上手顺序

1. **先在线试**：打开 [PixRenderer Space](https://huggingface.co/spaces/Enderfga/PixRenderer)，上传结构视频，填提示词，可选首帧或参考图，调 strength，可勾 Fast。作者在 [issue #1](https://github.com/Enderfga/PixRenderer/issues/1) 回复：这个 Space 以速度为主，要更高质量可以看 [SolarRenderer Space](https://huggingface.co/spaces/Enderfga/SolarRenderer)。
2. **准备结构视频**：任意长度，会被统一成 24 fps、1280×704；比例不是 20:11 时默认拉伸，加 `--crop` 改为裁边。
3. **写提示词**：一段英文，描述成品画面（整体画面 → 光线、材质、颜色 → 动作顺序和镜头运动）。不要提结构视频、灰模或深度图；要说清每个形状是什么。提示词截断在 512 token。
4. **做首帧（可选但影响最大）**：取结构视频第 0 帧，交给图像编辑模型，要求「keep the layout, the camera and the outline of every object exactly」，再检查是否对齐；没对齐会在开头一秒跳变。只有角色或风格图时改用 `--reference-image`。
5. **本地渲染（需 24 GB CUDA 显卡）**：

```bash
git clone https://github.com/Enderfga/PixRenderer && cd PixRenderer
pip install -e .
python scripts/render.py --structure examples/coast/structure.mp4 \
    --first-frame examples/coast/morning.jpg --prompt examples/coast/morning.txt --seed 13 --out render.mp4
```

   首次运行自动下载 PixRenderer 权重（10 GB）和 Wan2.2-TI2V-5B 文本编码器（11 GB）。常用参数：`--fast`、`--variant offline`、`--strength 0.6`、`--max-frames 121`（先渲前 5 秒）、`--side-by-side`、`--upscale`。
6. **ComfyUI**：把仓库 clone 到 `ComfyUI/custom_nodes`，用 ComfyUI 的 Python 执行 `pip install -e PixRenderer`，重启后打开 `http://127.0.0.1:8188/api/pixrenderer`，或拖入 `comfyui/workflows/` 里的两个工作流。
7. **接自己的引擎**：用 `renderer.stream()`，首块送 9 帧，之后每次送 `stream.next_frames`（12）帧；一个流约占 11 GB，24 GB 显存只放得下一个流。中途换提示词或强度要新开一个流。

### 官方示例提示词（coast / morning）

> A restored classic camper van, cream above and turquoise below, with a chrome bumper, round red tail lights and two surfboards on the roof rack, drives along a winding coast road. On the left, behind a white railing, a wide clean beach of smooth pale golden sand with blue parasols runs beside the road all the way, then the turquoise sea with sailing boats. On the right, palm trees, round green bushes along a low white wall and a green hillside. Photorealistic, brilliant clear summer morning, deep blue sky with small white clouds, light grey asphalt. The camera follows the van from behind.

## 避坑

- **25.65 FPS 现在下载不到**：这是论文里双卡 + 8-bit 权重 + 首块后 3 步的部署设置，README 写明尚未包含在本次发布中。当前公开的单卡流式在论文里是 5.83 FPS（单张工作站 GPU，BF16），低于 24 fps 播放速度，所以「实时」目前只对应未发布的双卡引擎。
- **「实时渲染器」不等于替代传统渲染**：输出是 1280×704 的生成视频，细节由模型生成；它依赖结构视频、提示词和首帧，不能直接当引擎的最终出图管线。
- **数据集并非全部开放商用**：见上表。商用前按 Apache-2.0 看代码和权重即可，但不要把「数据集全部可商用」当作事实引用。
- **显存门槛高**：流式 24 GB、离线 32 GB；3060 这类 12 GB 卡不满足。4K 精修虽然 24 GB 显存够，但还要 36 GB 内存，而且比渲染本身更慢。
- **分辨率固定**：输入统一到 1280×704，比例不同会被拉伸或裁边。
- **首帧不对齐会跳**：首帧和结构第 0 帧的边缘必须重合。
- **草稿颜色可能渗入**：提示词要求的颜色和草稿差别大时，草稿的强色仍可能出现；官方建议草稿画成灰色，并在提示词里写明想要的颜色。
- **种子不跨显卡复现**：同一 seed 只在同一型号 GPU 上得到相同视频。
- **长视频内存**：脚本会把整段结构视频放进内存，一分钟约 4 GB，加载时翻倍；长视频应改用流式接口。
- **PyTorch 版本**：docs 建议用较新的 PyTorch，官方测得 2.16 比 2.8 快一倍以上（readout 和 transformer）。

## 适合谁

- 有 Blender / 引擎白模、灰模或动作预演，想快速得到写实或风格化预览片的 3D 和动画作者。
- 想把游戏引擎或 agent 输出的结构画面实时「上色」成视频的研究者和开发者（需要 24 GB 以上显卡，或等双卡引擎发布）。
- 只有 12 GB 级显卡（如 3060）的用户：先用 HF Space 试前 10 秒效果，不建议现在投入本地部署。

## 相关链接

- 本条抖音：https://www.douyin.com/video/7724252625780133139
- GitHub：https://github.com/Enderfga/PixRenderer
- 项目页：https://enderfga.cn/PixRenderer
- 论文：https://arxiv.org/abs/2612.41443 （v1，2026-12-25 02:59 Asia/Shanghai 提交）
- 权重：https://huggingface.co/Enderfga/PixRenderer
- 在线 Demo：https://huggingface.co/spaces/Enderfga/PixRenderer
- 数据（体型基准）：https://huggingface.co/datasets/Enderfga/PixRenderer-Data
- 数据生成代码：https://github.com/Enderfga/PixRenderer/tree/data
- 训练数据来源之一：https://huggingface.co/datasets/Enderfga/SolarRenderer-Data
- 社区 Mac 移植：https://github.com/vanch007/mlx-pixrenderer
- 已有相关记录：Notion「程序化材质把 4K 石板贴图压到 85KB - 抖音」（白马合集第 3 段简记了 PixRenderer）https://www.notion.so/443b35b6a57f816fbd2bc24bc9101873
