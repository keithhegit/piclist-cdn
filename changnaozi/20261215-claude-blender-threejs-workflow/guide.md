# Claude Code + Blender 六步工作流：复杂 3D 资产建模并迁入 Three.js 网页 - 抖音

> 源：抖音「马丁没有早晨」https://www.douyin.com/video/7716370564348202290 （15:06，2026-12-08）。内容是 Chase AI 原片《The Secret Workflow That Makes Claude a 3D Genius》（https://www.youtube.com/watch?v=H5YzNSF2j0U ）的中文字幕译制搬运。逐字稿见同目录 `transcript.md`。
> 配套开源技能仓库（视频简介与画面均给出）：https://github.com/cth9191/blender-to-web （MIT；含 `blender-by-parts` 与 `blender-to-web` 两个技能）。

## 一句话定位

用 Claude Code 做「多智能体分工 + 数字零件表 + 盲审返工」，在 Blender 里做出 252 个零件级别的复杂 3D 资产，再减面、烘焙后迁进 Three.js 网页做可交互展示；核心观点是复杂 3D 不能指望一句话直出。

## 上手顺序（视频里的步骤）

**第零步 · 必备工具（01:43）**
1. Claude Code（总控和建模子智能体）。
2. Blender 5.2（开源免费，由 Python 驱动）。
3. Blender Skill 技能包（视频说仓库链接放在简介栏；原片简介给的是 `cth9191/blender-to-web`）。
4. Three.js（网页端）。
5. Higgsfield MCP，两个用途：① 生成参考图（Claude 原生不能画图）；② 本机算力不够时在云端租 GPU，甚至租整套 Blender Studio。安装：去 Higgsfield 官网点顶部 MCP 链接，按指引装进 Claude Code；也可以直接把链接丢给 Claude Code 让它自己装（画面：`Install the Higgsfield MCP for me: https://higgsfield.ai/mcp`）。

**第一步 · 找灵感并搭参考图库（02:46）**
1. 先定灵感：作者在 YouTube 刷到 DemNikoArt 的「Jet Engine Test - made in Blender」，想让 Claude 做出来，并加自己的改动（单发改双发、装到机身骨架上、做成品牌网页概念）。灵感不必来自现成 Blender 作品。
2. 用 Higgsfield MCP 批量生成写实概念图（视频里是 8 张），并追问「哪一版最容易按可测量零件拆解建造、为什么」。
3. 选出单发概念图（画面：concept 5，六边形框架、六根管、推力滑台），再让它生成一批双发方案，最终定为片头的「镂空骨架」（open spine）造型。
4. 完成标准：有清晰的灵感来源，以及后续每一步都能对照的参考图。这一步定下视觉品质标杆。

**第二步 · 平面视图 + parts.json 零件表（04:23）**
1. 定稿图是 3D 透视图，直接拿去让 Claude 写几百万三角面的零件效果会打折扣，所以先把概念图拆成无透视的平面视图。
2. 让它写出 `parts.json`：按发动机分区逐条登记，记录轴向位置、半径与米制尺寸、材质、数量、连接关系；每个分区给一个必须待在里面的包络边界；不同视图尺寸冲突时选定一个并写明。
3. 再开一个独立子智能体，只按算术审查 `parts.json`：每个零件是否在包络内、相邻零件是否重叠/干涉、该接触的是否接触。画面显示这一步在任何零件开建前就找出了问题（`finding 1 of 14`：喷口承载环在转向时撞到固定零件）。
4. `parts.json` 定稿并经核验放行后，才进入第三步。

**第三步 · 多智能体团队在 Blender 建模（05:49）**
1. 两条路线：接 Blender MCP，或让 Claude 写 Python 脚本、以无头（headless）方式在后台跑。作者几乎一律用 Python 脚本，实测更快更稳；不特别交代时默认走脚本路线。
2. 本机算力不够（轻薄本、低配台式机）时，从这一步起可以让 Higgsfield MCP 调 GPU 选配器，把重活放到云端。
3. 分工：Fable 5.2 当总控编排官（写任务单，不亲自建模），下面 6 个 Opus 5.5 子智能体各负责一个分区（画面：10 core、15 internals、20 frame、30 tubes、40 systems、50 nozzle），每个分区对应一份独立 Python 构建脚本，严格按 `parts.json` 里的尺寸、材质来做。
4. 给子智能体的任务单由总控自动拆分下发，不是作者手写；各工位并行开建。

**第四步 · 数字核查 + 盲审（07:50）**
1. 前后累计引入 28 个独立子智能体轮番审校。
2. 第一关查代码里的几何算术：对照 `parts.json` 和实际坐标尺寸，看零件是否互撞穿模、是否悬空；不过关就打回重做。
3. 第二关看渲染截图：截取建模预览，和第一步的灵感原图对比，画面上两段素材只标 A、B。盲审要回答：哪一张像专业 3D 师做的、凭什么这么判断、哪三个细节暴露了较弱的一方。
4. 盲审意见会分发给对应的建造者（画面例子：「The plumes are glowing rods, not fire.」「Looks like placeholder geometry.」「The fire does not own the room.」），逼各分区返工。
5. 两条心法：① 检验智能体必须全程隔离上下文、盲审，有自己独立的对话窗口；② 必须给它明确的对标依据，要么是代码/坐标算术，要么是高清对标图，最好两者都有。

**第五步 · 打光与渲染（09:09）**
1. 加片场级打光、火焰喷射和特效，然后渲染成片。
2. 仍然看本机算力；不够就用 Higgsfield MCP 的 GPU 选配器，平台列出可选显卡和对应点数。
3. 作者这次花了将近 700 点数，租 8 台云端主机并行跑了一个多小时（画面：66 min，528 帧全部校验）。作者本机有 RTX 5090，仍然觉得上云提速很值。

**第六步 · 迁到 Three.js 网页（09:52）**
1. 不把超高模 Blender 文件直接塞进浏览器，而是减面、烘焙后迁进 Three.js。
2. 核心取舍是网页版保留多少精度：单引擎约 300 万三角面，浏览器硬扛会卡。画面对比三版：完整 Blender 原模、约 200 万面的高精 Three.js 版、大幅瘦身的轻量版。
3. 用迁移提示词起手，同时配合专用 Skill 和开源仓库。
4. 之后是网页创意：成品站设定为「刚造出这台推进器的研发公司」的展示 + 招募页。首屏有视差滚动，嵌入 Blender 渲染成片，点按钮可点火并有声音；往下滚动时从 Blender 静态渲染图无缝转成可交互的 Three.js 实景，可拖拽旋转、推近；可切换「总成拆解」「线框蓝图」「单件视图」；再往下可把双发引擎爆炸拆解，点部件弹出参数说明；后面还有项目介绍、工程数据展板和虚构的公司时间轴。
5. 作者强调：不先在 Blender 打好底子，只靠一句话让 Three.js 做出这种网页，难度会指数级上升。

**数据与成本（13:07）**
- 单台引擎 252 个独立零件，约 300 万三角面；整幕双发场景 670 万面片、650 个对象、109 套材质。
- 若全部按 API 计费，约 776 美元；作者用 Claude Max 20 订阅，整个项目约占当周配额的 20%。
- Higgsfield 一侧前后约 2,900 点数，用于把建模渲染放到云端 GPU。

## 能力表

| 环节 | 谁来做 | 产出 / 检查点 |
|---|---|---|
| 概念图库 | Claude Code + Higgsfield MCP 生图 | 多版写实概念图，选出最易按可测量零件拆解的一版 |
| 平面视图 | Blender skill 第 2 步 + Higgsfield 生图 | 前/侧/顶/后及细节特写，正交、无透视、同比例 |
| 零件表 | Claude Code | `parts.json`：位置、尺寸、材质、数量、连接、包络 |
| 算术核验 | 新开的独立子智能体 | 包络、重叠、接触检查，开建前发现问题 |
| 建模 | Fable 5.2 总控 + 6 个 Opus 5.5 建造者 | 每个分区一份 Python 脚本，无头运行 Blender |
| 盲审 | 累计 28 个隔离子智能体 | 数字核查 + A/B 对比，打回返工 |
| 渲染 | 本机或 Higgsfield 云端 GPU / Blender Studio | 打光、火焰、特效成片 |
| 上网页 | Claude Code + blender-to-web 技能 | 减面、烘焙、Three.js 交互页面 |

## 可复制提示词（画面原文）

**1. 概念图库（03:39）**
```text
Make 8 photoreal concept images of an original,
fictional jet engine on a test stand in a dark
hangar. Keep the camera, light and level of detail
the same in all eight. Change one big idea per
image (the frame, the stand, how the tubes run).
No text, no logos.

Then tell me which one is easiest to build
from measurable parts, and why.
```

**2. 平面视图（04:50）**
```text
Front, side, top and rear of the pick, plus
close-ups of the busiest areas, generated from
the picked concept image: ask for orthographic,
flat-on views with no perspective, the whole
object in frame, a plain background, all at the
same scale.
```

**3. 写 parts.json（04:56）**
```text
From these flat views, write parts.json: one entry per section of the engine.
For each part give its position along the axis, radii or sizes in metres,
material, count, and what it attaches to. Give each section an envelope it
must stay inside. Where the views disagree, pick one and say so.
```

**4. 算术核验（05:26）**
```text
You built nothing here. Check parts.json by
arithmetic only: does every part fit inside its
envelope, do neighbours overlap, does everything
that should touch actually touch? List every
problem with the numbers.
```

**5. 总控下发给建造者的任务单示例（缩短版，07:28）**
```text
Build parts/30_tubes.py from parts.json. Six bypass
tubes at 60-degree steps: each starts on its manifold
stub, runs straight from x 0.565 to 1.385 at radius
0.065, has two bolted flanges, a six-fold bellows joint
and three clamps. Make each tube slightly different: six
identical tubes look fake. Stay inside your envelope and
clear of the frame braces above. Render a preview,
compare it with the reference, fix it, three rounds at
most, then report your counts.
```

**6. 盲审裁判（08:32）**
```text
Two artists each made a 22-second shot of a jet engine
test. One is an established professional; you are not
told which. Here is every second of both, side by side,
as A and B. Which is the professional's, how sure
are you, and what three things give the weaker one away?
```

**7. 迁到浏览器（10:51）**
```text
Cut this engine down for a browser, but hold the look:
remove only what can't be seen, bake each section's real
materials into textures, keep one named piece per section,
and render the original and the web version side by side
from the same camera so I can see what was lost.
```

## 坑与提醒

- 不要指望一句提示词「一把过」做出复杂 3D；作者说这在当下基本不可能，除非网上正好有针对某一款很具体造型的定制 Skill。
- 透视图不能直接当建模依据，要先拆成正交平面视图，再落成带数字的 `parts.json`。
- `parts.json` 写完要另开独立智能体只按算术核验，别等建完才发现尺寸冲突。
- 建模者不能自己给自己打分：盲审智能体必须隔离上下文，并且要有明确对标（数字或截图，最好都有）。
- 建模和渲染都很吃算力；本机不够时才需要云端 GPU，这会产生点数成本。
- 原版高模不能直接放进网页，要减面和烘焙；网页版面数大约砍半，细节会少一些。
- 成本不低：API 折算约 776 美元，或 Max 20 当周配额约 20%，另加约 2,900 Higgsfield 点数。
- 参考灵感来自他人作品（DemNikoArt），仓库 README 也提醒只把它当完成度标杆，不要照搬设计。

## 适合谁

- 想用 Claude Code 做复杂 Blender 资产、并且要放到网页里交互展示的人。
- 做网页设计、想给页面加高品质 3D 资产的人。
- 已经在研究多智能体分工、验收/盲审机制的人。
- 不太适合：只想一句话生成简单模型、或不愿承担订阅与云端点数成本的人。

## 章节导航（按原片时间）

| 时间 | 章节 |
|---|---|
| 00:00 | 开场 |
| 00:52 | 六步总览 |
| 01:43 | 第零步：必备工具 |
| 02:46 | 第一步：灵感与图库 |
| 04:23 | 第二步：平面视图与零件表 |
| 05:49 | 第三步：多智能体在 Blender 建模 |
| 07:50 | 第四步：按数字核查 + 盲审 |
| 09:09 | 第五步：打光与云端渲染 |
| 09:52 | 第六步：迁到网页 |
| 13:07 | 数据与成本 |
| 13:45 | 总结 |
