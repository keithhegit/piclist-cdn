# 四个开源 3D 项目核对：WebGPU 水体、视频生成头发、Blender 物理与游戏特效馆

> 来源：Keith 提供的截图，文案署名「老阮实测」。原始帖子没有找到，截图文字见 transcript.md。
> 仓库核对时间：2026-12-31 12:51（Asia/Shanghai）。星标是当时 GitHub 的数字。
> 本次没有实测运行任何一个项目，性能和效果数字都来自各仓库自己的文档或作者的公开发帖。

## 一句话定位

这是一份「四个开源 3D 项目」的清单式推荐。四个仓库都真实存在，源码也都公开，但截图里的几个宣传说法要么有前提条件，要么说得太满：「16ms 跑满 60 帧」只在一台 Apple M5 Max 上测过，「一键」不符合 hair-from-video 的实际流程，「最高快 28 倍」是单个场景的上限，典型值约 1.6 倍，「100% 全开源」对 Physika 要打折扣，因为它的 Blender 插件是 GPL-3.0。

## 四个项目分别是什么

| 项目 | 仓库 | 作者 / 组织 | 许可证 | 星标（12-31 12:51） | 实际做什么 |
| --- | --- | --- | --- | --- | --- |
| Three Waterworks | https://github.com/voyager-so/three-waterworks | Voyager（voyager-so），作者在 X 上是 @ravisparikh | MIT 或 Apache-2.0，二选一 | 93 | Three.js r188 的实时水体库，覆盖海洋、海岸碎浪、河流洪水、水池、粒子水、船只浮力与尾流、水下光照 |
| hair-from-video | https://github.com/tonakaitaberu/hair-from-video | tonakaitaberu | MIT-0 | 31 | Claude Code 技能：从人物转一圈的 360° 视频生成只有头发的 GLB（娃娃风），附带对比查看器 |
| Physika | https://github.com/voyager-so/physika | Voyager（voyager-so） | 引擎和 Python 包是 MIT 或 Apache-2.0；Blender 插件是 GPL-3.0-or-later | 972 | 面向 AI Agent 的物理引擎，从 Blender 起步。支持布料、软体、刚体、破碎、粒子，烟雾、火焰、液体、毛发为预览功能 |
| GameDev-AI | https://github.com/csdjk/GameDev-AI | csdjk（GitHub 显示名「长生但酒狂」，资料写 Netease、深圳，Technical Artist） | MIT（移植的着色器和素材沿用各自原许可） | 168 | 开源游戏开发案例库：交互式着色器、特效、工具，在线调参后可复制提示词或下载复现包 |

## 截图说法 vs 仓库核实

### 1. Three Waterworks：「16ms 跑满 60 帧 WebGPU 水体」

- **部分成立，但有条件。** README 写的是：在 Apple M5 Max 上测 28 个场景，1080p High 画质下，GPU 帧耗时的 95 分位在 **3.6 到 14.9 ms** 之间。docs/PROFILE.md 说明测试日期是 2026-12-29，用的是 headless Chrome，并且注明当时有其他程序在运行。
- 仓库里**没有「16ms」这个数字**。16.7 ms 是 60 Hz 下一帧的总预算，而且这个预算要留给整个游戏，不只是水。
- 最慢的几个场景：surf 14.87 ms、galleon 14.70 ms、coast 13.80 ms。这些只是 GPU 时间，CPU 时间和游戏其他部分还要另算。
- 官方明确说：只在一台 M5 Max 上测过，另外在一台较新的 iPhone 上以 High 画质跑过；Android、桌面版 Safari、Firefox 都还没测。所以不能推广成「都能跑满 60 帧」。
- 模拟部分需要 WebGPU。WebGL 2 只能走单独的简化海洋入口（解析涌浪、天空、泡沫），尾流、碎浪和计算着色器求解都要 WebGPU。

### 2. hair-from-video：「360° 视频一键出初音风 3D 头发」

- **输入是 360° 视频：成立。** 要求相机固定、人物转一整圈、至少 192 帧；中途姿势或头发有动的视频不能用。
- **「一键」：不成立。** SKILL.md 写了 8 步：整理视频、定头发范围、测相机和深度、由 AI 从放大图里读出毛束的边缘和发梢并写进 reading.json、生成、检查、做对比查看器、出说明资料。README 也说成品取决于 config.json 和 reading.json 这两份人工或 AI 的判读。
- **「初音风」：仓库没有这个说法。** 仓库自称「ドール風」（娃娃风）头发。示例图是青绿色双马尾，外观接近初音的配色和发型，但这是截图作者的形容，不是项目的定位。仓库全文没有出现初音、Miku 或 Hatsune。
- **验证范围很窄。** 只在一段双马尾视频（720×1280，192 帧）上从头跑到尾，与视频的重合度（IoU）为 92.5%，没参与轮廓拟合的角度上是 92.4%。长发、短发、单马尾都还没验证。
- 只生成头发，不生成脸和身体。

### 3. Physika：「Blender 布料软体物理最高快 28 倍」

- **「最高」这个限定词是关键。** 作者 Ravi Parikh 在 2026-12-29 03:49（上海时间）的发布帖里说「up to 28x faster than Blender's native bake」：https://x.com/ravisparikh/status/2137637143711531039
- 仓库 docs/benchmarks.md 的布料测试共 61 个场景，其中 40 个能拿来比速度。结论是：40 个里有 34 个 Physika 更快，**中间那个场景约快 1.6 倍**。
- 单场景的上限：布料落在尖刺上是 27.8 倍，宽袍是 30.8 倍（文档注明这个场景在 Blender 里只烘了一次，而且效果不对）。
- 小而接触少的布料反而更慢：一块 300 个点的方巾，Blender 快约 4 倍。
- 测试条件不对等：Physika 跑在一块 NVIDIA L4 上，Blender 5.2.1 用同一台机器上 AMD EPYC 7R13 的 8 个线程。文档自己推算，如果 Blender 换成更快的 Apple M2 Pro，中间场景大约打平。
- 软体部分，文档写明**没有测过可以比较的耗时**，只比较了效果。
- 质量方面：同样的文件各按一次，Physika 有 58/61 个场景干净，Blender 是 17/61；Blender 仔细调参后是 42/61。

### 4. GameDev-AI：「华人开源鬼灭水之呼吸特效馆」

- **开源特效馆：成立。** 在线效果馆 https://csdjk.github.io/GameDev-AI/ 可以打开（本次返回 200）。作者的 GitHub 资料写的是深圳、Netease，README 有简体中文版，「华人」这个说法与资料相符。
- **「水之呼吸」：部分对应。** 作者 2026-12-30 13:08（上海时间）在 X 上发过「鬼灭之刃！水之呼吸·拾之型·生生流转！！」：https://x.com/lichanglong6/status/2138140076525965631 ，链接指向效果馆首页和这个仓库。
- 仓库里和「水之呼吸」直接相关的是技能 `skills/tide-cut`（中文名「水面斩」），它的中文别名里有「水之呼吸」。在线页 https://csdjk.github.io/GameDev-AI/tide-cut/ 本次返回 200。
- 仓库文本里没有出现「生生流转」或「拾之型」，所以不能确认作者那条视频就是 tide-cut，只能说最接近的是它。
- 规模：仓库 `skills/` 下有 51 个技能目录；预览媒体索引里有 222 条（Unity 130、URP 49、skills 43）。作者 12-20 的帖子说「已收录 200+」。

### 5. 「100% 全开源」

- 四个仓库的源码都公开，也都有许可证文件。
- Three Waterworks：MIT 或 Apache-2.0。hair-from-video：MIT-0。GameDev-AI：MIT，但移植的着色器、模型和贴图沿用各自原作者的许可和署名。
- **Physika 不是单一的宽松许可**：引擎和 Python 包是 MIT 或 Apache-2.0，**Blender 插件是 GPL-3.0-or-later**。自己用没问题，但如果要把插件部分并进闭源产品再分发，就要看 GPL 的要求。
- 所以「全开源」大体成立，「100%」和「随便商用」不能一概而论。

## 上手方式

### Three Waterworks
- 在线演示：https://voyager-so.github.io/three-waterworks/ ，另有 Playground 和教程页。
- 安装：`npm i three@0.188 three-waterworks`（npm 最新版 0.4.1）。要用支持 WebGPU 的浏览器，页面需在 localhost 或 HTTPS 下打开。
- 最小用法：用 `three/webgpu` 的 `WebGPURenderer`，调用 `createOcean(scene)`，每帧执行 `ocean.step(renderer, dt)`。也支持 React Three Fiber 9。
- 仓库自带 Agent 技能 `skills/three-waterworks/SKILL.md`，README 里有一段可以直接贴给编程 Agent 的提示词。

### hair-from-video
- 官方只写了 Windows + GPU + Google Chrome，加上 Python（numpy、scipy、opencv-python）、Node.js 22 以上和 Claude Code。
- 安装（PowerShell）：
  ```powershell
  git clone https://github.com/tonakaitaberu/hair-from-video.git "$HOME\.claude\skills\hair-from-video"
  pip install -r "$HOME\.claude\skills\hair-from-video\requirements.txt"
  ```
- 用法：在 Claude Code 里说「この360度動画からドール風の髪を作って」并附上视频路径。
- 交付物：`keep/<版>.glb`、对比查看器 HTML（可以用滑杆调整后另存 GLB）、做法说明 HTML。
- 没有在线演示。

### Physika
- 要求 Blender 4.5 以上，支持 Apple Silicon（macOS 13 以上）、Linux x64、Windows x64。
- 命令行安装：`uvx physika install-blender`，然后 `uvx physika doctor --json`。也可以从 GitHub Releases 下载对应平台的插件 ZIP（最新是 0.5.0，2026-12-30 11:38 上海时间发布），在 Blender 里用 Install from Disk 安装。
- 在 Blender 里：保留原来的修改器，在对应面板点 **Bake with Physika**（布料、软体、毛发、粒子各有按钮）。
- Agent 技能：`npx skills add voyager-so/physika`。也可以不用 Blender，直接用 Python 建模并导出 USD、Alembic、glTF 或 VAT。

### GameDev-AI
- 直接打开效果馆 https://csdjk.github.io/GameDev-AI/?lang=zh ，找到效果后在线调参，复制提示词交给编程 Agent。
- 本地运行效果馆：Node.js 24，执行 `npm ci` 和 `npm run dev`。
- 复现包：Node.js 22.12 以上，执行 `npm ci` 和 `npm start`。
- 单个技能，例如 tide-cut：在目录里执行 `npm install` 和 `npm run dev`，用 `npm run offline` 生成离线页面，也可以把刀模和挥刀动画导出成 GLB。

## 建议上手顺序

1. **GameDev-AI**：不用安装，打开网页就能看、能调参，最适合先判断这类特效有没有用。
2. **Three Waterworks**：有在线演示；要接进自己的 Three.js 项目，需要 WebGPU 和 Three.js r188。
3. **Physika**：需要装 Blender 插件，而且布料、软体、毛发要用受支持的显卡。适合已经在用 Blender 做动画或物理的人。
4. **hair-from-video**：门槛最高。限定 Windows、GPU、Chrome 和 Claude Code，还要自己拍一段合格的转台视频，而且只验证过双马尾。

## 坑

- Three Waterworks 的性能数字来自 M5 Max，中低端设备不能照搬。WebGL 2 回退只是简化海洋。
- hair-from-video 不是一键完成，要读线、改配置、反复对照。它只做头发，发型覆盖面也没验证。官方只支持 Windows。
- Physika 的「28 倍」是上限，典型约 1.6 倍，小场景可能更慢。毛发、烟雾、火焰、液体仍是预览。0.5.0 发布说明提到：外套可能滑落，长发转头后可能滑脱；和刚体一起烘时，Blender 4.5 和 5.2 有可能崩溃，烘之前要先保存。布料、软体、毛发不支持 AMD 和 Intel 显卡，也不支持 GTX 10 及更早的 NVIDIA 显卡。
- GameDev-AI 的预览会把效果套在归一化的静态网格上，不保留原材质和骨骼动画。导入模型上限是 64 MiB、30 万顶点、50 万三角形，不支持 Draco 压缩。部分素材有各自的许可。
- 截图把四个项目都叫「流体、发丝与特效」，但 Physika 的重点是布料和软体，毛发只是预览；hair-from-video 生成的是静态头发模型，不做毛发物理。

## 和 Blender 人物建模、头发制作的关系

- **hair-from-video 和头发制作直接相关，但和 Blender 没有直接关系。** 它的产出是头发 GLB，仓库里没有提到 Blender。GLB 是通用格式，理论上可以导进 Blender 再装配到角色头上，但这是我的推断，仓库没有写，也没有提供绑定或装配步骤。它适合从真人偶或角色的转台视频里还原娃娃风头发，不负责脸、身体和绑定。
- **Physika 和 Blender 直接相关，也和头发有关，但只是动态模拟。** 它能烘 Blender 的粒子毛发和 Curves 毛发，目前是预览功能，解决的是头发怎么动，不是怎么建模。
- Three Waterworks 和 GameDev-AI 属于网页实时渲染和游戏特效，和 Blender 人物建模没有直接关系。tide-cut 可以导出刀模 GLB，但这不是人物建模。

## 适合谁

- 做 Three.js 网页游戏、需要真实水面的人：Three Waterworks。
- 想从转台视频还原娃娃或手办风格头发、并且用 Windows 和 Claude Code 的人：hair-from-video。
- 在 Blender 里烘布料、软体、破碎，或者让 Agent 自动跑物理的人：Physika。
- 用 AI 做游戏特效、想先看效果再复制提示词的人：GameDev-AI。
