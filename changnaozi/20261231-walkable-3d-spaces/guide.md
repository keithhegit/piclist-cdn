# AI 生成可漫游 3D 空间：Blender 住宅重建、Mundus Dev 与 Project Backdoor - 微信公众号

- 微信公众号 AI for Frontend，作者前端设计大神，2026-12-30 17:17（Asia/Shanghai）：[从一张平面图到可漫步的3D世界：两条通往“真实可走”的路径](https://mp.weixin.qq.com/s/GmLkIOhnAMCoWGLw9ZYAQQ)
- X：[Thomas Ricouard（@Dimillian）的帖子](https://x.com/Dimillian/status/2138290616933208204)
- Project Backdoor：[https://project-backdoor.dimillian.chatgpt.site/](https://project-backdoor.dimillian.chatgpt.site/)

下文区分「公众号说法」「X 原帖说法」和本次查到的公开信息。星标来自 GitHub API，核对时间为 **2026-12-31 11:57–11:58（Asia/Shanghai）**；其他页面于同日约 11:52–11:58 查阅。本次没有实际安装或运行这些生成工具，也没有试玩网页项目。

## 一句话定位

想按平面图还原一栋尺寸准确的房子，用 Kevin 的 AI + Blender 流程；只有文字或照片、想快速得到一个可看的 3D 场景，用 Mundus Dev；想直接体验或参考一个大范围、程序化的网页 3D 世界，打开 Project Backdoor。

## 名称核对：公众号

公众号里**唯一直接给出 GitHub 地址的仓库**是 `speridlabs/mundus-dev`。没有提到任何可安装的 Agent 技能（Skill / SKILL.md）。Kevin 的东西是一份 15 页、含 15 条提示词的手册。`fast`、`dev` 是 Mundus 的两个模型变体；"The Critic" 是手册第 10 条提示词；`plan.json`、`STYLE.md`、`NOTES.md` 是工作文件。以下后几项工具是公众号顺带提到的名称，其对应仓库由本次查找补全。

| 名称与准确链接 | 用途 | 许可证 | 星标 | 与公众号对照 |
|---|---|---|---|---|
| [speridlabs/mundus-dev](https://github.com/speridlabs/mundus-dev)；[Hugging Face 演示](https://huggingface.co/spaces/speridlabs/mundus-dev)；[模型权重](https://huggingface.co/speridlabs/mundus-dev) | 从文字、1–4 张照片或 360° 全景生成可探索的高斯泼溅场景 | [Mundus Dev Open Weights License Agreement](https://github.com/speridlabs/mundus-dev/blob/main/LICENSE.md)，自定义许可，有商业限制 | 154 | 输入、耗时、24 GB 显存要求基本一致；许可证和活动范围有重要补充，见下文 |
| Kevin Vaghasiya《From floor plan to a home you can walk through》：[作者手册](https://kevinvaghasiya.com/guide/8b128mla-sunfall-guide/)；[15 页 PDF](https://kevinvaghasiya.com/guide/8b128mla-sunfall-guide/floor-plan-to-3d-guide.pdf)；[Sunfall 示例](https://sunfall.kevinvaghasiya.com/) | AI 代理驱动 Blender，把平面图做成图片、短片和可步行网页 | 手册免费阅读；未找到明确的开放许可证。Sunfall 是成品网站 | 不适用；未找到作者对应的官方 GitHub 仓库 | 一致。公众号给的 [kevinvaghasiya.com/guide/](https://kevinvaghasiya.com/guide/) 是多份手册的目录，应选 "Floor plan to 3D"（15 页） |
| [Blender](https://github.com/blender/blender)（官方 GitHub 镜像；[官网下载](https://www.blender.org/download/)） | 建模、渲染、烘焙 | [GNU GPL](https://github.com/blender/blender/blob/main/COPYING)；Kevin 手册要求 5.2 或更新版本 | 24,666 | 一致 |
| [Three.js：mrdoob/three.js](https://github.com/mrdoob/three.js) | 在网页中显示 3D 场景 | MIT | 123,556 | 一致 |
| [Claude Code：anthropics/claude-code](https://github.com/anthropics/claude-code) | 可在本机写脚本、运行 Blender 的 AI 编码代理 | [专有许可](https://github.com/anthropics/claude-code/blob/main/LICENSE.md)，All rights reserved | 161,038 | Kevin 手册确认使用过 Claude Code 和 ChatGPT Astra |
| ChatGPT Astra：[OpenAI 的 GPT-6.3 Astra 文档](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra.md) | OpenAI 模型；Kevin 手册写明是在 Codex 中选择 GPT-6.3 Astra | 模型本身不是开源技能，未找到独立开源许可证 | 不适用 | 一致。承载它的 Codex 见下方补充项 |
| [Poly Haven](https://polyhaven.com/) | HDRI 天空、纹理和 3D 模型 | [素材为 CC0](https://polyhaven.com/license) | 素材站不适用 | 一致 |
| [ambientCG](https://ambientcg.com/) | PBR 材质、纹理等素材 | [素材为 CC0](https://ambientcg.com/license) | 素材站不适用 | 一致 |
| [Unreal Engine](https://www.unrealengine.com/license) | 接收 Mundus 导出场景的引擎之一 | Epic 专有 [EULA／许可条款](https://www.unrealengine.com/license)，并非 MIT 类开源许可 | 未取得；GitHub API 未返回公开仓库数据 | Mundus 官方文档确认可导入 Unreal；5.9 需启用默认关闭的实验性 Gaussian Splat 插件 |
| [Hugging Face](https://huggingface.co/spaces/speridlabs/mundus-dev) | 托管 Mundus 演示和权重的平台；公众号指的是具体演示空间 | 见 Mundus 许可 | 不是 GitHub 星标；演示空间 6 likes，模型页 128 likes | 有演示，但官方说明该演示运行 `fast`，且生成前需登录 |

补充核对：这些名字**没有直接出现在公众号正文**，来自上述项目的官方文档，不要当成公众号原有清单。

- [openai/codex](https://github.com/openai/codex)：Kevin 手册指定用来运行 GPT-6.3 Astra 的工具；Apache-2.0，140,759 星。代码许可证不等于模型本身的许可证。
- [speridlabs/iris-360](https://github.com/speridlabs/iris-360)：Mundus 生成全景所用的模型；[Iris 360 DEV Noncommercial Open Weights License](https://github.com/speridlabs/iris-360/blob/main/LICENSE.md)，46 星。
- Kevin 手册还提到 Blendkit（原 BlenderKit，需逐个检查模型许可）、Cloudflare（部署网站），以及 gltf-transform、KTX 压缩工具。

## 名称核对：X / Project Backdoor

X 原帖只给出 Project Backdoor 的试玩网址，并说它运行在持续演进的 WebGPU 自研引擎上。原帖没有仓库名或技能名。Infinite Suburbia 和 backrooms 描述的是场景内容，不是已确认的仓库或技能。

| 名称 | 链接 | 许可证 | 星标 | 核对结果 |
|---|---|---|---|---|
| Project Backdoor | [试玩站点](https://project-backdoor.dimillian.chatgpt.site/) | 未找到项目公开许可证，能否复用不确定 | 不适用 | 站点可访问。设定在 1986-10-24，是一个持续延伸的第一人称住宅与街区。需要支持 WebGPU 的浏览器 |
| Three.js（站点内嵌依赖） | [mrdoob/three.js](https://github.com/mrdoob/three.js) | MIT | 123,556 | X 原帖未提及。站点公开加载的脚本带有 Three.js r188 和 MIT 版权声明。这只说明网站使用了该库，不代表 Project Backdoor 本身开源 |
| WebGPU | 浏览器图形接口 | 不适用 | 不适用 | 技术名称，不是仓库或技能 |

排查范围：

- **作者回复**：检索到作者在该帖下的 4 条回复，均未给出仓库或技能名。有人问是否会公开 GitHub 仓库，作者[回复](https://x.com/Dimillian/status/2138296434331918385)这个项目以后可能开源。
- **站点**：检查了首页文字、链接，以及首页加载的两个公开脚本中的仓库和署名信息；未找到 Project Backdoor 的源码仓库或技能。
- **作者 GitHub**：[Dimillian](https://github.com/Dimillian) 的公开仓库中未找到能确认为 Project Backdoor 的仓库。GitHub 上其他同名仓库没有证据表明与本项目有关。作者另有 [Dimillian/Skills](https://github.com/Dimillian/Skills)（MIT，4,081 星，作者的 Codex 技能集），但没有证据表明它用于 Project Backdoor，因此不计入。
- **作者早期帖子**：作者在 [2026-12-26 的帖子](https://x.com/Dimillian/status/2136794220942041255)中也说以后可能开源；[2026-12-29](https://x.com/Dimillian/status/2137862948500771206) 说场景素材很少，其余主要靠数学和程序化几何生成。作者还说明，场景会流式加载并积极卸载。

## 两份来源是否相关

只确认了主题相近：都能在浏览器里漫游 3D 空间。没有发现两份来源互相引用，也没有证据表明 Project Backdoor 使用了 Kevin 的流程或 Mundus Dev。

- Kevin 的网页住宅和 Project Backdoor 都用到 Three.js：前者由 Kevin 手册明确说明，后者见于站点公开脚本中的版权声明。这是共用基础库，不能证明存在项目合作。
- Kevin：人工校验尺寸 → Blender 建模和烘焙 → 压缩 GLB → Three.js。
- Mundus Dev：文字、照片或全景 → 全景与深度估计 → 高斯泼溅 → SOG / PLY。
- Project Backdoor：作者的 WebGPU 自研引擎，以程序化几何为主，持续加载和卸载大范围场景；目前只能作为在线作品体验，未找到可复现它的公开教程。

## 怎么用

### 1. Kevin：从平面图到可步行住宅

**公众号说法：**把平面图交给 Claude Code 或 ChatGPT Astra，依次读图建空壳、定风格和打光、做材质与生活细节、调相机并反复批评、导出网站。作者的三层别墅花了三天。

**官方手册补充及操作：**

1. 安装 Blender 5.2 或更新版本，打开一个能操作本机文件的 Claude Code 或 Codex 项目。粘贴[原文中的启动提示词](https://mp.weixin.qq.com/s/GmLkIOhnAMCoWGLw9ZYAQQ)，先做 Cycles 测试渲染。
2. 给出清晰、正对画面的平面图，以及一个已知尺寸。让 AI 生成 `plan.json`，把重画的平面图叠回原图核对，再进入 3D。
3. 建灰色空房；风格写入 `STYLE.md`，准备约十张真实参考照片。先调 HDRI 和光线，再加 Poly Haven 或 ambientCG 材质。
4. 全景相机保持水平，高度约 1.2–1.6 m。用第 10 条 "The Critic"：渲染图与三张真实照片并排看，列出十个问题，每轮只修最差的三个。
5. 在 Blender 文件副本上烘焙光照，按房间导出压缩 `glb`，用 Three.js 做网页漫游。手册建议先做完一个房间。

### 2. Mundus Dev：从文字或照片生成场景

**公众号说法：**消费级 24 GB NVIDIA 显卡可本地运行；`fast` 约 1 分钟，只生成起始视角可见部分；`dev` 需 11–15 分钟，会补全遮挡区域。

**官方文档中的用法：**

1. 没有合适显卡时，登录 [Hugging Face 演示](https://huggingface.co/spaces/speridlabs/mundus-dev)试用。该演示运行 `fast`；免费账户每天有 5 分钟 GPU 时间。
2. 本地需要 Linux x86-64、24 GB NVIDIA GPU、580 或更新驱动、uv 和 gcc。按官方命令安装：

```bash
git clone https://github.com/speridlabs/mundus-dev.git
cd mundus-dev
uv sync
uv run python -m mundus.sample --variant fast --out lake/ \
  --prompt "a quiet alpine lake at dawn, a wooden pier" --seed 7
```

3. 用自己的照片时，把 `--prompt ...` 换成 `--image street.jpg`，可重复 `--image`，最多四张。用全景时使用 `--panorama`。
4. 概念满意后，用 `dev` 扩展。官方示例会沿用 `fast` 生成的全景和同一提示词：

```bash
uv run python -m mundus.sample --variant dev --out lake-dev/ --panorama lake/panorama.png \
  --prompt "a quiet alpine lake at dawn, a wooden pier"
```

5. 默认输出网页用的 `world.sog`，可在 [SuperSplat editor](https://superspl.at/editor) 查看。要导入 Blender 或 Unreal，加 `--format ply`。官方说明 Blender 5.3 无需插件即可导入；这不代表 Blender 5.2 也能直接导入。

### 3. Project Backdoor：直接体验

**X 原帖说法：**项目尚未完成，但室外已经可以玩；包含无限郊区、衰败街区、大量房屋和层层嵌套的后室。

1. 用支持 WebGPU 的浏览器打开[试玩站点](https://project-backdoor.dimillian.chatgpt.site/)，等待加载。
2. 选择 "Enter the house"；也可选 "Thunderstorm" 雷暴模式。
3. 站点公开脚本中的默认按键：WASD 移动，Shift 奔跑，C 蹲下，E 或空格互动，F 手电筒，V 取景，G 拍照。Esc 打开暂停菜单，可查看地图和修改按键。
4. 站点也提供触屏控件。作者早期帖子说手机上可以玩。无法获取公开源码，因此这里只提供体验步骤。

## 建议上手顺序

1. 先看两个成品：Sunfall 和 Project Backdoor，判断自己需要精确住宅还是大范围氛围场景。
2. 登录 Hugging Face，用一段文字或几张照片试 Mundus 的 `fast`，确认生成效果。
3. 有平面图或装修需求：只用一个房间跑通 Kevin 的完整流程，包括导出网页。
4. 有符合要求的 Linux 和 24 GB NVIDIA 显卡：在本地运行 Mundus `dev`，测试实际漫游范围和导出效果。
5. 最后再尝试组合。公众号提出的组合是：把 Mundus 场景作为 Kevin 住宅窗外景观的参考，或把 Kevin 的室内图片、全景交给 Mundus。这是公众号作者提出的思路，本次未验证两者能自动对接。

## 坑

- **清单可能没有你预期的技能名。**两份来源都没有给出可安装的技能。不要把 Kevin 手册、"The Critic" 或 Project Backdoor 当成现成 Skill 安装。
- **Mundus 的商用限制。**文章称其为开源模型。按官方许可证，年收入低于 500 万美元且在自己控制的系统上运行时，可商用生成结果；把模型托管成服务或 API、嵌入提供给他人的产品、商业分发模型，无论收入多少都需要商业许可。第三方组件还有各自的许可。公众号正文未提及的全景模型 iris-360 采用非商业许可：用它进行商业或生产用途的生成需要另行授权，与收入无关。因此，从文字或照片开始的完整 Mundus 流程不能直接按 500 万美元的门槛视为可商用。
- **Mundus 能走的范围有限。**官方称大多数 `dev` 场景只在起点约 0.5–1.5 m 内保持较好效果，再远会出现空洞和拉伸。被遮挡区域是生成的，不能用来测量真实空间；场景是静态的，也没有碰撞几何体。
- **硬件和下载量。**两个变体都要 24 GB 显存，`dev` 要求没有其他进程占用 GPU。首次下载分别为 20 GB 和 64 GB。`dev` 推荐 64 GB 内存，32 GB 也可用，但耗时约为 1.5 倍。官方说明不能用 pip 安装，需用 uv。
- **全景格式。**自备全景必须是 2:1 等距柱状投影，宽度至少 2048 像素。`dev` 使用全景时还必须附带描述场景的提示词。
- **Kevin 路线耗时。**手册写明第一版通常看起来很假，需要逐步确认。AI 工具通常需付费；手册建议至少 16 GB 内存。免费的 Claude Blender connector 可用于初步尝试。
- **尺寸和光照细节。**公众号写的是“用真实HDRI天空+太阳做纯灰色测试”；原手册更具体：选一个太阳高度合适的 Poly Haven HDRI，只旋转方向，不要再加第二个太阳。普通厚玻璃会挡住 Cycles 中的阳光。网页光照烘焙后太阳位置固定，换时间要重新烘焙。
- **文件大小。**Sunfall 总共 185 MB，首个房间 8 MB。少量首屏数据不代表整个网站只有 8 MB。手册限制首房间小于 10 MB、总量小于 200 MB、单文件不超过 25 MB。
- **相机参数。**公众号只列了 20–28 mm；原手册还给出角落用 35–50 mm，且不建议广于 18 mm。批评循环在官方手册中也有停止条件：新代理挑不出假图，或进行到第十轮。
- **Project Backdoor 尚未完成。**本次网页读取工具未能获取 WebGPU adapter，所以没有进入场景验证。站点提示：生成新布局会清除地图和相机记录。未找到公开源码或许可，不要默认可以复制项目。
- **发布前检查隐私。**Kevin 手册要求使用他人平面图前先询问，并删除姓名、地址和电话。

## 适合谁

- Kevin 流程：室内设计、房产展示、准备装修的人，以及愿意用几天时间逐步校正的新手。
- Mundus Dev：概念设计、游戏背景、虚拟展览和快速视觉探索；本地运行适合有 Linux 和高显存显卡的用户。
- Project Backdoor：想体验网页 3D 游戏，或研究浏览器中大范围程序化场景的开发者。
