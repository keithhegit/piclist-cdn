# Kandinsky3D 开源图生 3D 与热门 3D 建模攻略 - GitHub

- 仓库：ai-forever/Kandinsky3D（Sber 旗下 ai-forever / Kandinsky Lab）
- 核对时间：2026-12-31 21:38（Asia/Shanghai）
- 源链接：[https://github.com/ai-forever/Kandinsky3D](https://github.com/ai-forever/Kandinsky3D)
- 说明：本主题没有口播，来源为网页和代码仓库；调研时没有实际安装或运行模型。
- 弱网离线版 `.md`：[攻略](https://cdn.jsdelivr.net/gh/keithhegit/piclist-cdn@master/changnaozi/20261231-kandinsky3d/guide.md) · [来源说明](https://cdn.jsdelivr.net/gh/keithhegit/piclist-cdn@master/changnaozi/20261231-kandinsky3d/transcript.md)

## 攻略摘要

标注约定：【来源】是原文或官方页面的说法；【整理】是本次调研的归纳和判断。

### 一句话定位

【整理】Kandinsky3D 是 Sber 旗下 ai-forever（Kandinsky Lab）在 2026-12-30 开源的**单图生成 3D** 模型：先从一张图生成三角网格，再给网格生成 PBR 贴图（albedo + 金属度/粗糙度），导出 GLB。代码和两个权重都是 Apache-2.0。

### 1. 仓库核对结果

| 项目 | 结果 |
|---|---|
| 官方仓库 | [https://github.com/ai-forever/Kandinsky3D](https://github.com/ai-forever/Kandinsky3D) |
| 镜像 | [https://gitverse.ru/ai-forever/Kandinsky3D](https://gitverse.ru/ai-forever/Kandinsky3D) （返回 200） |
| 作者/机构 | ai-forever / Kandinsky Lab，Sber 的 RnD XR 团队（Habr 文章署名） |
| 仓库描述 | "Image-to-3D Generation with PBR Materials" |
| 星标 / Fork | 337 星 / 24 fork（2026-12-31 21:31 与 21:38 两次核对一致，Asia/Shanghai） |
| 建仓 / 最近推送 | 建仓 2026-12-30 07:02；最近推送 2026-12-30 18:10（均换算为 Asia/Shanghai） |
| 代码许可证 | Apache-2.0；其中 `kandinsky3d/ops/libmesh/cutil_math.h` 是 NVIDIA 代码，按 NVIDIA 条款，不在 Apache 授权内 |
| 几何权重 | [https://huggingface.co/ai-forever/Kandinsky3D-geo](https://huggingface.co/ai-forever/Kandinsky3D-geo) ，Apache-2.0，不需申请（gated: false），58 赞，约 14.7 GB |
| 贴图权重 | [https://huggingface.co/ai-forever/Kandinsky3D-tex](https://huggingface.co/ai-forever/Kandinsky3D-tex) ，Apache-2.0，不需申请，27 赞，约 27.1 GB |
| 外部依赖 | DINOv3 ViT-H+（facebook/dinov3-vith16plus-pretrain-lvd1689m）需人工审批访问，许可证标为 other；可选去背景模型 BRIA RMBG-2.0 需同意条款，模型卡称其为非商业用途的 source-available |
| 网页演示 | [https://aistudio.giga.chat/kandinsky-3d](https://aistudio.giga.chat/kandinsky-3d) （返回 200）；另有 [https://developers.sber.ru/portal/products/kandinsky-3d](https://developers.sber.ru/portal/products/kandinsky-3d) |
| 官方技术文章 | Habr（Sber 官方博客）：[https://habr.com/ru/companies/sberbank/articles/1126662/](https://habr.com/ru/companies/sberbank/articles/1126662/) ，2026-12-30 18:33（Asia/Shanghai），页面计数约 9.5K |
| 官方 X 发布 | [https://x.com/kandinskylab_ai/status/2138267374365343890](https://x.com/kandinskylab_ai/status/2138267374365343890) ，2026-12-30 21:34（Asia/Shanghai）：455 赞、48 转发、462 收藏、20,243 浏览（2026-12-31 21:36 左右读取） |
| 论文 | 没有找到 Kandinsky3D 的 arXiv 论文。技术说明在 Habr 文章、README 和模型卡里。arXiv 上的 Kandinsky 3.0 技术报告是文生图模型，不是这个 3D 模型 |
| 训练代码 | 仓库里只有推理、安装和 ComfyUI 代码，没有训练脚本。【整理】属于“开放权重 + 推理代码”，不是完整训练开源 |

#### 能做什么

- 【来源·README】从一张图生成三角网格；再为网格生成 PBR 贴图并导出 GLB。贴图管线输出 albedo 和打包的 metallic-roughness 贴图，并保持输入网格的拓扑。
- 【来源·官方 X 串】Kandinsky3D-tex “generate PBR textures for any mesh”，即可以给任意已有网格上贴图。
- 【来源·Habr】网页端可以“上传图片或用文字描述想要的物体”。【整理】开源仓库和权重只提供图生 3D 和贴图，没有文生 3D 的代码入口；文字输入看起来只在网页服务里。
- 【来源·README】几何分两阶段：第一阶段 DiT 用 DINOv3 图像特征，在 512³ 网格上出粗网格；第二阶段在粗表面上采样 32,768 个点，解码到稀疏 1024³ 特征网格，在 2048³ 分辨率查询 SDF，用稀疏 marching cubes 提取表面，再修补和简化。导出前会补洞、修正面朝向、去掉退化面和小碎片。
- 【来源·README 基准】内部约 900 个物体的数据集上，ULIP-2 0.23046、Uni3D 0.34566，略高于 Direct3D-V3 1.1、Hi3D 1.0、TRELLIS.2 等；H100 上几何生成中位 105.6 秒，TRELLIS.2 是 24.8 秒。用户偏好对比中，Kandi3D 对 TRELLIS.2 为 59.4% 对 19.4%。【整理】这些是官方自评，且 Habr 自己也说 ULIP-2 等指标各模型差距很小。
- 【来源·README】示例龙模型 599,998 个三角形，Bambu Studio 报告 0 条非流形边；同一检查下 Hi3D 9 条、TRELLIS.2 278 条。

#### 是否真的开源

【整理】是。代码公开，Apache-2.0；两个权重在 Hugging Face 公开下载，模型卡标 Apache-2.0，不需要申请。要注意三点：NVIDIA 的一个头文件不在 Apache 授权内；DINOv3 和 RMBG-2.0 这两个上游模型有各自的访问条件和许可证；没有训练代码和训练数据。

### 2. 热门 3D 建模攻略清单

#### 筛选标准

1. 优先 Kandinsky3D 本身的官方文档、安装说明和社区上手帖。
2. 其次是 AI 3D 建模 / 图生 3D 的教程或资源合集，且有可核对的热度（X 点赞、收藏、浏览，或 GitHub 星标）。X 为主要社交来源，Reddit 只作辅助。
3. 不收与 AI 3D 建模无关的传统 Blender 教程。
4. Kandinsky3D 12-30 才发布，相关内容普遍只有一两天，热度数字都偏低，下面逐条注明读取时间。

#### A. Kandinsky3D 直接相关

| # | 标题 | 链接 | 日期 | 热度依据 | 教什么 |
|---|---|---|---|---|---|
| 1 | Kandinsky3D README（官方） | [https://github.com/ai-forever/Kandinsky3D](https://github.com/ai-forever/Kandinsky3D) | 最近更新 2026-12-30 | 仓库 337 星（12-31 21:38） | 架构、基准、Linux/WSL2/Windows 安装（Conda 或 venv）、生成网格、贴图、H100 显存表、许可证 |
| 2 | Kandinsky3D for ComfyUI（官方） | [https://github.com/ai-forever/Kandinsky3D/blob/main/comfyui/README.md](https://github.com/ai-forever/Kandinsky3D/blob/main/comfyui/README.md) | 2026-12-30 | 同上 | ComfyUI 节点安装、启动参数、示例工作流；只做几何，不做贴图 |
| 3 | Kandinsky 3D — новая версия… теперь в Open Source（Habr 官方技术文章，俄语） | [https://habr.com/ru/companies/sberbank/articles/1126662/](https://habr.com/ru/companies/sberbank/articles/1126662/) | 2026-12-30 | 页面计数约 9.5K | 两阶段设计的来由、训练数据筛选、几何与贴图对比、硬件要求、后续计划 |
| 4 | Kandinsky3D：开放图像转3D，支持PBR纹理与ComfyUI节点（ComfyUI Wiki，中文） | [https://comfyui-wiki.com/zh/news/2026-12-30-kandinsky3d](https://comfyui-wiki.com/zh/news/2026-12-30-kandinsky3d) | 2026-12-30 | 未显示互动数 | 中文概述 + ComfyUI 四步安装、模型设置、显存数据 |
| 5 | @qinghaiwu9527 的 Kandinsky3D 要点帖（X，中文） | [https://x.com/qinghaiwu9527/status/2138477052454154337](https://x.com/qinghaiwu9527/status/2138477052454154337) | 2026-12-31 11:27 | 17 赞、22 收藏、1,277 浏览（12-31 读取） | 流程概述；指出 ComfyUI 节点只管形状，贴图要跑仓库脚本并装 Blender |
| 6 | @hzt889 的部署前“3 道门槛”（X，中文） | [https://x.com/hzt889/status/2138553245744103723](https://x.com/hzt889/status/2138553245744103723) | 2026-12-31 16:30 | 3 赞、2 收藏、244 浏览 | 显存门槛、贴图依赖 Blender 4.1.1、DINOv3 / RMBG-2.0 需同意条款 |
| 7 | visualbruno/ComfyUI-Kandinsky3D（社区 ComfyUI 节点） | [https://github.com/visualbruno/ComfyUI-Kandinsky3D](https://github.com/visualbruno/ComfyUI-Kandinsky3D) | 2026-12-30 创建 | 1 星 | 社区节点：预编译 wheel、自动下载权重、INT8 省显存、可接 Direct3D-V3 贴图节点；作者在官方 issue #8 说 1536 分辨率比 2048 快很多、质量几乎一样，并认为官方贴图质量“很差”（个人评价） |
| 8 | Kandinsky 3D 介绍（3dnchu，日文） | [https://3dnchu.com/archives/kandinsky3d/](https://3dnchu.com/archives/kandinsky3d/) | 2026-12-31 | 页面未显示互动数 | 功能、基准、许可证概述 |
| 9 | 单图生成PBR贴图GLB：开源Kandinsky3D实看（TapTap 开源小雷达） | [https://www.taptap.cn/moment/887700256760793577](https://www.taptap.cn/moment/887700256760793577) | 2026-12-31 | 未显示互动数 | 面向游戏资产的亮点；提醒进引擎前要重拓扑、烘法线、整理 UV。文中星标写 239，是较早的数字 |
| 10 | r/StableDiffusion “Kandinsky 3D”（Reddit，辅助） | [https://www.reddit.com/r/StableDiffusion/comments/1yxd109/kandinsky_3d/](https://www.reddit.com/r/StableDiffusion/comments/1yxd109/kandinsky_3d/) | 约 2026-12-30 | 没拿到点赞数（Reddit 接口连接失败） | 转述模型卡介绍和权重链接 |

#### B. 热门 AI 3D 建模攻略（不专门讲 Kandinsky3D）

| # | 标题 | 链接 | 日期 | 热度依据 | 教什么 |
|---|---|---|---|---|---|
| 11 | Adrian Punk：3D 建模的底层架构 / AI+3D 小白教程：从0到1入门3D建模（含提示词） | [https://x.com/AdrianPunk115/status/2137508357301064077](https://x.com/AdrianPunk115/status/2137508357301064077) ；转载 [https://www.waytoagi.com/kb/columns/ai-3d-0-1-3d](https://www.waytoagi.com/kb/columns/ai-3d-0-1-3d) | 2026-12-28 19:18 | 643 赞、88 转发、1,424 收藏、132,397 浏览（12-31 读取） | 3D 软件与引擎分工、常见文件格式、从零到成片的 6 步、易混概念与 11 个术语、先 2D 再 3D 的提示词模板、翻车排查 |
| 12 | Adrian Punk：9 个项目搭建 3D 人物制作工作室 | [https://x.com/AdrianPunk115/status/2137133895728685394](https://x.com/AdrianPunk115/status/2137133895728685394) | 2026-12-27 18:30 | 404 赞、822 收藏、35,427 浏览 | 用 Codex + GPT-6.3 Astra 配合 9 个开源项目做人物建模、五官、头发、服装、绑定、动作、渲染 |
| 13 | @heynexushq：15 GitHub repos… 3D character creation studio | [https://x.com/heynexushq/status/2137624872855429552](https://x.com/heynexushq/status/2137624872855429552) | 2026-12-29 03:00 | 84 赞、154 收藏、11,340 浏览 | 15 个仓库：PBR 材质、绑定、Blender 技能、Hunyuan3D 2.1、Three.js 渲染等 |
| 14 | @RealMarvelX：12 GitHub repos cover the entire 3D pipeline | [https://x.com/RealMarvelX/status/2137121217769279582](https://x.com/RealMarvelX/status/2137121217769279582) | 2026-12-27 17:39 | 26 赞、40 收藏、3,266 浏览 | Blender MCP、TRELLIS、Hunyuan3D-2、重建、材质、渲染的仓库清单 |
| 15 | Blender MCP（现仓库名 mcp-for-blender） | [https://github.com/ahujasid/blender-mcp](https://github.com/ahujasid/blender-mcp) | — | 42,835 星，GPL-3.0（12-31 21:38） | 让 AI 模型在 Blender 里创建和修改 3D 场景，是上面多份合集的共同起点 |

【整理】第 11 条是这批里互动最高的 3D 建模基础教程，适合补概念；第 12–15 条是 AI Agent + Blender 的工具合集。它们和 Kandinsky3D 的衔接点是：Kandinsky3D 导出的 GLB 可以导入 Blender 继续修改（X 用户 @CY160909 也这样说）。

### 3. 上手方式

【整理，步骤来自官方 README / ComfyUI README】

1. **先在网页试效果**：打开 [https://aistudio.giga.chat/kandinsky-3d](https://aistudio.giga.chat/kandinsky-3d) ，上传一张图看结果，不用装环境。
2. **本地准备**：NVIDIA GPU，计算能力 8.0 以上（RTX 30 系及更新）；Git；Python 3.12。官方说本地跑几何管线至少 16 GB 显存 + 32 GB 内存，并要开 CPU 卸载。
3. **申请 DINOv3 访问**：在 Hugging Face 申请 facebook/dinov3-vith16plus-pretrain-lvd1689m，然后 `hf auth login`。RGB 图片要用自动去背景时，还要同意 BRIA RMBG-2.0 的条款；或者自己准备透明背景 PNG。
4. **安装**：Linux/WSL2 用 `bash install.sh`；Windows 在 VS 2022 x64 Native Tools 命令行里运行 `install.cmd`。两者都会编译 CUDA 扩展。
5. **生成网格**：`python generate.py input.png output.glb --model ai-forever/Kandinsky3D-geo --seed 42`。16 GB 显卡上要设置显存分配器：Linux `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`，Windows `backend:cudaMallocAsync`。
6. **生成贴图**：先 `bash scripts/download_blender.sh` 下载 Blender 4.1.1；生成几何时可加 `--max-faces 100000`；再运行 `python generate_texture.py input.png output/geometry.glb output/textured --model ai-forever/Kandinsky3D-tex --remove-background`。
7. **ComfyUI**：在 ComfyUI 目录用它的 Python 运行 `python ../Kandinsky3D/comfyui/install.py`，按说明带参数启动，加载示例工作流。官方节点只出网格，贴图仍要走第 6 步。
8. **后续加工**：把 GLB 导入 Blender，做减面、重拓扑、UV 整理或再编辑。

### 4. 坑

- 【来源·README】16 GB 显卡“不保证每个输入都能跑”，细节多的网格可能需要更多显存。H100 上几何全驻留峰值约 29–30 GiB，开模型 CPU 卸载后约 13–14 GiB；贴图约 23 GiB，顺序卸载约 10.3 GiB。
- 【来源·issue #1】README 贴图示例在 H100 上 UV 展开超时：xatlas 300 秒超时。`--max-faces 100000` 是目标值不是硬上限，实际出来 136,606 面；约 2.5 万面时脚本正常。相关 PR #3 提议加 `--xatlas-timeout`。
- 【来源·issue #2】README 提到的 `tests/` 目录和 `scripts/migrate_kandinsky3d_hub_v2.py` 不在仓库里。
- 【来源·issue #5】Linux Conda 安装失败：TORCH_CUDA_ARCH_LIST 含 sm_50。
- 【来源·ComfyUI README / issue #8】官方 ComfyUI 节点只做网格，不做贴图。
- 【来源·issue #8】社区作者认为官方贴图质量“很差”，这是个人评价，未经验证。
- 【来源·X @mbmal】与 Pixal3D 对比时，Kandinsky3D 把中指和无名指粘在一起，手部 Pixal3D 更好（个人测试）。
- 【来源·Habr】作者承认细小浮雕、尤其是文字仍有问题：字母能做出凸起，但读不出来。
- 【整理】X 帖 @qinghaiwu9527 写贴图要装 “Blender 5.3”，官方 README 写的是 Blender 4.1.1，以官方为准。
- 【整理】权重合计约 42 GB（几何约 14.7 GB + 贴图约 27.1 GB），另有 DINOv3。
- 【整理】速度不是强项：官方基准里几何中位 105.6 秒，TRELLIS.2 为 24.8 秒。

### 5. 适合谁

- 【整理】适合：有 16 GB 以上 NVIDIA 显卡或云 GPU、想本地生成细节较多、带 PBR 贴图、可 3D 打印的单体道具或角色模型的人；已经在用 ComfyUI 做图生 3D 的人。
- 【整理】不太适合：只有 8 GB 显存的机器；需要文字直接生成 3D 的本地流程；需要低模、已绑定骨骼、可直接进手游的资产（生成结果面数高，仍需重拓扑）。
- 【整理】建议：先用网页演示判断效果，再决定是否下载约 42 GB 权重。
