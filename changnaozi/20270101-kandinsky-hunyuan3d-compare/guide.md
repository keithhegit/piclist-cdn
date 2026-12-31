# Kandinsky3D 与开源混元 3D 对比 - GitHub

> 核对时间：2027-01-01 00:04–00:12（Asia/Shanghai）。本次没有安装或运行任何模型，所有数字都来自公开页面。
> 标注：【官方】是项目方自己的说法或测量；【社区】是网友、第三方的说法或测量；【整理】是本次对比的归纳。

## 比较对象

| 项目 | 仓库 | 星标（2027-01-01 00:05 核对） | 发布时间 |
|---|---|---|---|
| Kandinsky3D | https://github.com/ai-forever/Kandinsky3D | 359 星 / 26 fork（2026-12-31 21:38 时为 337 星） | 2026-12-30 |
| 开源混元 3D（主对比） | https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1 | 4,996 星 / 724 fork | 2025-06-13 |
| 开源混元 3D（旧版，仍有人用） | https://github.com/Tencent-Hunyuan/Hunyuan3D-2 | 16,282 星 | 2025-01-21 |

**为什么主对比用 Hunyuan3D-2.1：**
- 2027-01-01 00:05 查了 Tencent-Hunyuan 组织的全部仓库和 Hugging Face 的 tencent 账号：图生 3D 资产类的开源仓库最新是 Hunyuan3D-2.1。之后的 Hunyuan3D-Omni、Hunyuan3D-Part（2025-09）是基于 2.1 的可控生成和部件拆分，不是新一代通用模型。Hunyuan3D-Buffalo 1.0（2026-07）的仓库只有技术报告和项目页，没有代码和权重。
- 更新的混元 3D 版本没有开源权重。第三方文章称 2.5、3.0、3.1 只在托管平台提供（https://triposr.org/blog/hunyuan3d-versions ，更新于 2026-09-08）；Hy3D 3.6 于 2026-11-27 发布，通过 Tencent Cloud API 和第三方平台提供（https://image3d.io/blog/what-is-hy3d-3-6/ ，2026-12-03）。GitHub 2.1 仓库的 issue #111 在 2025-07 询问 2.5 是否开源，没有看到维护者给出开源承诺。
- Hunyuan3D-2.1 仓库最近一次提交是 2026-12-22 12:03（Asia/Shanghai），内容是加固 API 任务处理、修复形状和贴图推理，说明仍在维护。
- Hunyuan3D-2.0 星标更多，显存门槛更低（README：形状 6 GB，形状加贴图共 16 GB），但它的贴图不是 2.1 的 PBR 流程。下面只在必要时提到 2.0。

## 对比维度表

| 维度 | Kandinsky3D | 开源混元 3D（Hunyuan3D-2.1） | 对比结论 |
|---|---|---|---|
| **1. GPU 算力转化比** | 【官方·README】本地跑几何至少 16 GB 显存 + 32 GB 内存，需开 CPU 卸载；16 GB“不保证每个输入都能跑”。H100 单次测量：几何全驻留峰值 29.47–30.17 GiB、90.5–124.7 秒；几何开模型卸载 13.43–14.13 GiB、103.7–138.2 秒；贴图全驻留约 22.9 GiB、70–74 秒；贴图顺序卸载约 10.3 GiB、127–138 秒。数据集基准（H100）：几何中位 105.6 秒，峰值 37.4 GiB，8.77B 参数。权重：几何约 14.68 GB + 贴图约 27.11 GB，另有 DINOv3 约 3.36 GB。【社区】visualbruno 的 ComfyUI 节点在 RTX 3080 Laptop 16 GB 上，几何默认设置 7 分 24 秒，INT8 + 较少 token 时 3 分 46 秒。 | 【官方·README】形状 10 GB 显存，贴图 21 GB，形状加贴图共 29 GB；形状模型 3.3B，贴图模型 2B。官方没有给出生成耗时。HF 仓库文件合计约 14.9 GB。【社区】r/ROCm 用户在 RX 9060 XT 16 GB 上只跑形状：octree 384 约 141 秒、峰值 7.7 GB，512 约 245 秒、峰值 8.7 GB；贴图约需 21 GB。X 用户 @coolthor 称 RTX 5090 上端到端 209 秒。@umb_c 称在 RTX 5070 12 GB 上本地跑通 2.1 的 PBR 贴图流程（未说明设置）。 | 【整理】**算不出一个转化比。** 两边没有同一硬件、同一输入、同一输出规格的公开对照：Kandinsky 的耗时和显存主要是 H100 官方数据，混元 2.1 官方只给显存、不给耗时，社区耗时来自不同显卡。能并列看出的是：混元 2.1 官方完整流程显存 29 GB，高于 Kandinsky 官方的 16 GB 起步线，但 Kandinsky 官方也说 16 GB 不保证；Kandinsky 权重合计约 42 GB（加 DINOv3 约 45 GB），混元 2.1 约 15 GB；Kandinsky 几何参数量 8.77B，混元形状 3.3B。速度谁快没有可比数据。 |
| **2. 效果（网友评论为主）** | 【社区】正面：@holairs 在 4080 Super 16 GB 上“got a great result”；@GabeAI0 对比 Direct3D-V3、VecShape、Pixal3D、StdGEN 后说“Kandinsky3D Geo + Tex work great in a hybrid workflow”；@Den_Kochetov 单独用贴图模型给游戏猫换皮肤，“the quality is pretty good”；@yucheng59 称“精度和效果基本是闭源级了”。负面或保留：GitHub issue #8 中社区节点作者 visualbruno 说几何“quality is very good”，但官方贴图模型“the quality was very bad”；@foudre_tempete 说动漫输入效果不好，TRELLIS 的面部结构可能更好，其他细节 Kandi3D 更好（作者回复说没有专门针对动漫角色调优）；@mbmal 与 Pixal3D 对比时，Kandinsky 把中指和无名指粘在一起。【官方】几何偏好对比中 Kandi3D 对 Hunyuan3D 2.1 为 56.8% 对 20.3%；贴图偏好对比中对 Hunyuan3D Paint 为 39.4% 对 34.1%。Habr 承认透明表面可能整块缺失，小字浮雕读不出来。 | 【社区】r/ROCm 用户（做游戏资产）：“Faces and fine detail such as scale edges come out soft, and anything with clothes or hair gets fused into one surface”，整体身体和生物效果最好。@ryuv2astra 用自己画的插图生成，“細かい部分がまだ粗い”。@FelisArtificus 说 TRELLIS.2 和 Hunyuan3D 2.1 在 furry 图上都会出“teleporter-accident geometry”，并说闭源模型领先开源权重很多。GitHub issue #191 报告生成结果底部多出一块台面。也有正常用于生产的例子：@techeretic 用 2.1 在本地做可打印模型。 | 【整理】**没有找到网友把两者放在同一输入上直接对比的帖子**（X 搜索“Kandinsky + Hunyuan”只命中一条无关日报）。社区对 Kandinsky 几何的评价偏正面，贴图评价分裂（有人称好，节点作者称很差）。社区对混元 2.1 的抱怨集中在细节偏软、衣物头发粘连。唯一的直接数字是 Kandinsky 官方偏好测试，属于官方自评，且贴图一项只领先约 5 个百分点。结论：几何上官方和部分社区反馈偏向 Kandinsky，但缺少独立的同题对比，不能下定论；贴图优劣不确定。 |
| **3. ComfyUI 易用性与部署 / 规模上线** | 【官方】仓库自带 ComfyUI 节点，但**只出网格，不做贴图**；安装要用 ComfyUI 的 Python 运行 install.py 并编译 CUDA 扩展，需要 nvcc 和 C++ 编译器；启动要加特定参数；已在 ComfyUI v0.49.2、RTX 5080 16 GB 和 H100 上测试。【社区】visualbruno/ComfyUI-Kandinsky3D（2 星）提供预编译 wheel、自动下载权重、INT8，去背景改用 BiRefNet，上色建议接 Direct3D-V3 贴图节点。部署：命令行脚本 generate.py / generate_texture.py；贴图依赖 Blender 4.1.1；仓库里没有 Docker 或 HTTP API；DINOv3 需申请访问。 | 【官方】ComfyUI 原生支持 2.0、2mv 和 2.1 的**形状**生成，官方文档写明“does not yet support texture and material generation”，2.1 单文件权重约 7.4 GB。【社区】visualbruno/ComfyUI-Hunyuan3d-2-1（408 星）支持带贴图生成，提供 Windows 预编译 wheel；kijai/ComfyUI-Hunyuan3DWrapper（1,068 星）面向 2.0。部署：官方有 Gradio、带 bearer key 的 HTTP API（并发固定为 1，多卡需每卡一个进程）和 Docker（文档说构建可能超过一小时，镜像可能超过 70 GB）；贴图需编译两个 C++ 扩展，GLB 转换用 bpy 4.0；含训练代码。 | 【整理】ComfyUI 里两者的官方节点都只做几何。混元的优势是 ComfyUI 原生支持和更成熟的社区节点（含贴图），以及官方 Docker 和 HTTP API，便于做成服务；Kandinsky 发布才两天，只有命令行和几何节点，社区节点刚出现。安装难度两者都有编译扩展这一步。规模上线时，混元的许可证对托管服务和地区有限制（见第 4 行）。 |
| **4. 商业化授权** | 【官方】代码 Apache-2.0（NVIDIA 的一个头文件除外）；Kandinsky3D-geo 和 Kandinsky3D-tex 权重都标 Apache-2.0，不需申请。依赖：DINOv3 ViT-H+ 需人工审批，适用 DINOv3 License（可免版税使用、复制、修改和分发，受贸易管制和军事等用途限制，没有禁止商业用途的条款）；可选去背景模型 BRIA RMBG-2.0 的许可链接指向 CC BY-NC 4.0，属于非商业。自己提供透明背景 PNG 就不调用 RMBG。 | 【官方·许可证原文】Tencent Hunyuan 3D 2.1 Community License Agreement，代码和 HF 权重相同。授权地域“worldwide territory, excluding the territory of the European Union, United Kingdom and South Korea”；在地域外使用模型或输出“unlicensed and unauthorized”。第 4 条：如果在 2.1 版本发布日，被许可方所有产品或服务的月活超过 100 万，必须向腾讯申请许可。不得用模型或输出改进其他 AI 模型（2.1 及其衍生除外）。向第三方提供服务时要显著披露实际提供方，并声明与腾讯无关联。腾讯不主张输出的权利。依赖：DINOv2-giant 为 Apache-2.0；Notice 列出 Stable Diffusion（MIT 和 CreativeML Open RAIL++-M）。 | 【整理】商业化授权上 Kandinsky3D 更宽松：Apache-2.0 没有地区限制，但要注意 DINOv3 的条款，商业用途不要用 RMBG-2.0 自动去背景。混元 2.1 可以商用，但**欧盟、英国、韩国不在授权范围内**，大月活需另行申请，并且不能用输出训练其他模型。以上是许可证文字的整理，不是法律意见。 |

## 分维度证据

### 1. GPU 算力转化比

定义：本次把“算力转化比”拆成可核对的公开指标并列比较：最低/推荐显存、几何和贴图耗时、输出规模、权重体积。没有自造比值。

Kandinsky3D：
- README 与 Habr：本地几何至少 16 GB 显存 + 32 GB 内存，并使用 model_offload / sequential_offload。https://github.com/ai-forever/Kandinsky3D ；https://habr.com/ru/companies/sberbank/articles/1126662/
- H100 单次测量表（README “Runtime and GPU memory on NVIDIA H100”）：见上表数字。README 说明 allocated/reserved 不含全部 CUDA 分配，也不含单独的 Blender 进程。
- 数据集基准：H100 几何中位 105.6 秒、峰值 37.4 GiB、8.77B 参数；同一表中 TRELLIS.2 为 24.8 秒。表中没有混元。
- 权重体积：HF API 文件大小合计，geo 14.68 GB，tex 27.11 GB，DINOv3 3.36 GB（2027-01-01 00:05 读取）。
- 社区节点耗时：https://github.com/visualbruno/ComfyUI-Kandinsky3D README，RTX 3080 Laptop 16 GB。

Hunyuan3D-2.1：
- README “Models Zoo”：“It takes 10 GB VRAM for shape generation, 21GB for texture generation and 29GB for shape and texture generation in total.” https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1
- HF 仓库 tencent/Hunyuan3D-2.1 文件合计约 14.91 GB（2027-01-01 00:05 读取）。
- 技术报告 https://arxiv.org/abs/2506.15442 中没有找到推理耗时。
- 社区：https://www.reddit.com/r/ROCm/comments/1ypxi4n/hunyuan3d_21_image_to_3d_runs_on_an_rx_9060_xt/ （页面显示 11 天前）；https://x.com/coolthor/status/2129382969735369167 （2026-12-06 09:10，Asia/Shanghai）；https://x.com/umb_c/status/2133887189843128750 （2026-12-18 19:28，Asia/Shanghai）。

Hunyuan3D-2.0（旧版参考）：README 写形状 6 GB、形状加贴图共 16 GB。

### 2. 效果

社区评论（时间均为 Asia/Shanghai）：

| 对象 | 来源 | 时间 | 原话或转述 | 倾向 |
|---|---|---|---|---|
| Kandinsky3D | @holairs https://x.com/holairs/status/2138400008638742867 | 2026-12-31 06:21 | “I own 4080 super, tried it - got a great result. It works!” | 正面 |
| Kandinsky3D | @holairs https://x.com/holairs/status/2138400400432619968 | 2026-12-31 06:22 | “works on 4080 super for me, 16 gb with offload to ram - working fine” | 正面（运行） |
| Kandinsky3D | @GabeAI0 https://x.com/GabeAI0/status/2138407019732447475 | 2026-12-31 06:48 | 与 Direct3D-V3、VecShape、Pixal3D、StdGEN 比较后：“Kandinsky3D Geo + Tex work great in a hybrid workflow for me.” | 正面 |
| Kandinsky3D | @Den_Kochetov https://x.com/Den_Kochetov/status/2138357120282304880 | 2026-12-31 03:30 | 单独用贴图模型给自己的网格上贴图，“the quality is pretty good, which is still rare in open source.” | 正面（贴图） |
| Kandinsky3D | @yucheng59 https://x.com/yucheng59/status/2138460366233612663 | 2026-12-31 10:20 | “精度和效果基本是闭源级了。” | 正面 |
| Kandinsky3D | visualbruno，issue #8 https://github.com/ai-forever/Kandinsky3D/issues/8 | 2026-12-31 05:44 | 几何节点“the quality is very good”；“I tried your texturing model, but the quality was very bad.” | 几何正面，贴图负面 |
| Kandinsky3D | @foudre_tempete https://x.com/foudre_tempete/status/2138380098860712335 | 2026-12-31 05:01 | “It didn't do very well on the anime input, trellis arguably has a better output for the facial structure, however Kandi3D is better for all other details.” | 混合 |
| Kandinsky3D | 作者回复 @Mazurovich https://x.com/Mazurovich/status/2138416583735136537 | 2026-12-31 07:26 | “Sorry, not finetuned exactly on anime characters.” | 官方承认 |
| Kandinsky3D | @mbmal https://x.com/mbmal/status/2138500674568470561 | 2026-12-31 13:01 | 与 Pixal3D 对比：Kandinsky 在 5090 上把中指和无名指粘在一起，手部 Pixal3D 更好（俄语原帖，转述） | 负面（手部） |
| Kandinsky3D | @ultimaniacx4 https://x.com/ultimaniacx4/status/2138522406549614981 | 2026-12-31 14:27 | 泛指这类对比图：实际跑起来“they all look like crap.” | 怀疑 |
| Kandinsky3D | issue #1 https://github.com/ai-forever/Kandinsky3D/issues/1 | 2026-12-30 22:49 | “Geometry, the ComfyUI nodes and texturing all gave good results for me on an H100.” 同时报告 UV 展开超时。 | 正面 |
| Hunyuan3D-2.1 | r/ROCm 帖（同上链接） | 约 2026-12-21 | 面部和鳞片边缘等细节偏软，衣服或头发会融成一个表面；整体身体和生物最好。 | 负面（细节） |
| Hunyuan3D-2.1 | @ryuv2astra https://x.com/ryuv2astra/status/2133167362069373147 | 2026-12-16 19:48 | “細かい部分がまだ粗い。” | 负面（细节） |
| Hunyuan3D-2.1 | @FelisArtificus https://x.com/FelisArtificus/status/2136267008505254153 | 2026-12-25 09:05 | TRELLIS.2 和 Hunyuan3D 2.1 在 furry 图上都出“teleporter-accident geometry”；闭源模型领先开源权重很多。 | 负面 |
| Hunyuan3D-2.1 | issue #191 https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1/issues/191 | 2026-01-06 20:34 | 生成的形状总是带一块底部台面。 | 负面（瑕疵） |
| Hunyuan3D-2.1 | @techeretic https://x.com/techeretic/status/2130510275807944872 | 2026-12-09 11:50 | 在 RTX 5090 上本地用 FLUX.2 klein + Hunyuan3D 2.1 做可打印模型。 | 使用案例，未评价质量 |

官方自评（补充，不是网友评论）：
- Kandinsky3D README 几何偏好：对 Hunyuan3D 2.1，Kandi3D 56.8%，Hunyuan3D 2.1 20.3%，都好 19.2%，都差 3.7%。
- Kandinsky3D-tex 模型卡与 Habr 贴图偏好：对 Hunyuan3D-Paint 2.1，Kandinsky3D 39.4%，Hunyuan3D Paint 34.1%，都好 23.2%，都差 3.3%。Habr 说明比较时使用同一份由 Kandinsky3D 生成的几何。
- 这些是 Kandinsky 团队自己组织的标注，不是第三方盲测。

### 3. ComfyUI 与部署

- Kandinsky 官方 ComfyUI 说明：https://github.com/ai-forever/Kandinsky3D/blob/main/comfyui/README.md 。只生成网格；需要 CUDA PyTorch、nvcc、C++ 编译器；issue #8 标题即“ComfyUI nodes (only mesh generation, not texturing)”。
- Kandinsky 社区节点：https://github.com/visualbruno/ComfyUI-Kandinsky3D 。
- Kandinsky 贴图依赖 Blender 4.1.1：README “Texture a mesh”。
- Kandinsky 仓库文件列表中没有 Dockerfile 或 API 服务（2027-01-01 查看本地克隆，提交 9e93523）。
- 混元 ComfyUI 官方文档：https://docs.comfy.org/tutorials/3d/hunyuan3D-2 （页面标注最后修改 2026-12-19）。写明原生支持 Hunyuan3D-2mv，“does not yet support texture and material generation”；2.1 工作流“outputs an untextured mesh”，权重文件约 7.4 GB。
- 混元社区节点：https://github.com/visualbruno/ComfyUI-Hunyuan3d-2-1 （408 星，支持带贴图，Windows 预编译 wheel）；https://github.com/kijai/ComfyUI-Hunyuan3DWrapper （1,068 星）。
- 混元部署：README 的 HTTP API 与 Gradio；docker/README.md（构建可能超过一小时，镜像可能超过 70 GB）；API_DOCUMENTATION.md（并发固定 1，队列默认 4，多卡每卡一个进程）。
- 托管限制：混元许可证定义的 Hosted Service 包括 API 和网页访问，分发条款要求向使用这些产品或服务的第三方提供许可证副本。

### 4. 商业化授权

- Kandinsky3D LICENSE 与 THIRD_PARTY_NOTICES.md：https://github.com/ai-forever/Kandinsky3D/blob/main/LICENSE
- HF 模型卡：geo 与 tex 均 apache-2.0，gated=false（2027-01-01 00:05 读取）。
- DINOv3 License（github.com/facebookresearch/dinov3 的 LICENSE.md，更新于 2025-08-19）：授予免版税的使用、复制、分发、修改权利；限制贸易管制对象和军事、核武器、间谍、枪支等用途。HF 上需人工审批。
- BRIA RMBG-2.0：HF API 显示 license_name bria-rmbg-2.0，license_link 指向 CC BY-NC 4.0。
- Hunyuan3D-2.1 LICENSE（仓库根目录、hy3dshape、hy3dpaint 三处相同；HF 权重仓库 LICENSE 开头相同）：https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1/blob/main/LICENSE 。关键条款：
  - 开头：“THIS LICENSE AGREEMENT DOES NOT APPLY IN THE EUROPEAN UNION, UNITED KINGDOM AND SOUTH KOREA”
  - 1.l Territory：“the worldwide territory, excluding the territory of the European Union, United Kingdom and South Korea.”
  - 第 4 条：“If, on the Tencent Hunyuan 3D 2.1 version release date, the monthly active users of all products or services made available by or for Licensee is greater than 1 million monthly active users in the preceding calendar month, You must request a license from Tencent”
  - 5.b：不得用模型或输出改进其他 AI 模型（2.1 及其衍生除外）。
  - 5.c：不得在地域外使用、复制、修改、分发或展示模型、输出或结果。
  - 3.e：向第三方提供服务时披露实际提供方，并声明与腾讯无关联。
  - 6.d：“Tencent claims no rights in Outputs You generate.”
- 社区也注意到地区限制：GitHub issue #231（2026-12-27 22:40，Asia/Shanghai）中，保加利亚用户询问网站生成结果在欧盟能否商用，未见答复。https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1/issues/231

## 证据不足之处

1. 没有任何公开的同硬件、同输入对照，所以“GPU 算力转化比”只能并列指标，不能给出比值。混元 2.1 官方没有公布耗时。
2. 没有找到网友把 Kandinsky3D 和混元 2.1 放在同一输入上比较的帖子。Kandinsky 发布不到两天，社区实测样本少，多数帖子是转述官方介绍。
3. 两边的社区评论来自不同输入和不同用途，不能直接当作同一标准下的排名。
4. Reddit 只能读到帖子正文，评论没有取到；Kandinsky 的 Reddit 帖只有模型卡摘录。
5. 混元 3.x / 3.6 未开源这一点，依据是官方组织仓库和 HF 账号中没有对应权重，以及第三方文章；没有找到腾讯的正式声明。
6. 许可证解读不是法律意见。欧盟用户使用混元网站服务生成的结果是否受限，许可证文字没有直接回答。
7. 本次没有实际运行模型验证显存、速度或效果。
