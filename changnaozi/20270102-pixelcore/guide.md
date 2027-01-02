# pixelcore：让 Agent 做带光照的像素画 - GitHub

> 来源：GitHub 仓库 [xikhar/pixelcore](https://github.com/xikhar/pixelcore)（仓库原文：`README.md`、`skills/pixelcore/SKILL.md`、`CHANGELOG.md`、各脚本 `--help`）。
> 核对日期：2027-01-02（上海时间）。这是代码仓库，不是视频，没有口播逐字稿。
> 版本：0.4.0（`skills/pixelcore/SKILL.md` 的 `metadata.version`）。最新提交 `d136d71`「pixelcore 0.4.0」，2026-12-27 08:44（上海时间）；v0.4.0 Release 发布于 2026-12-27 09:39（上海时间）。
> 许可证：MIT（Copyright (c) 2026 Shikhar）。主语言：JavaScript。核对时 GitHub 显示 4,132 stars、329 forks、10 个 open issues。仓库创建于 2026-12-04。

## 一句话定位

pixelcore 是一个 **Agent Skill**：你用一句话、一张照片、一幅画、一张草图或自己游戏的截图说明想要什么，Agent 在它自带的小型 WebGL2 引擎上规划、搭建、逐轮看图改进，最后交付一个网页、PNG、MP4 或 GIF。能做的东西包括：游戏、短片和无缝循环动画、静帧、海报、UI 界面、动画角色。题材和画面尺寸不限。

仓库自己划的边界：**不用于矢量、3D 或照片写实风格**（`SKILL.md` 的 description 原文：Not for vector, 3D or photoreal art）。

## 它和普通像素素材的区别（README 原意）

- **不用精灵图（sprite sheet）**。每一帧由深度平面、带形状/形体/材质的表面，以及运动组合而成。
- **光是算出来的，不是画上去的**。太阳、灯、光束、霓虹、反弹光、投影和接触阴影、雾气、反射、泛光都会作用到每个像素，最后再吸附到为这一帧挑选的调色板。
- **画面是活的**。同一阵风带动草、布、烟和雨；人群、动物和水会有反应；循环动画能做到逐字节闭合。
- **会自检**。Agent 每次改动后都看图、测量，结束时说明哪里还不够。

README 展示的五张示例（夜雪中过桥的蒸汽火车、铁匠、沙尘暴前的骆驼队、俯视池塘小游戏、GLASSWING 标题卡）都是「一个 Agent + 图下那一句话 + 这个 Skill」做出来的，每张用时一到两小时，而且都会动。

## 适合谁

- 想让 Claude Code 等支持 Agent Skills 的编程 Agent 直接产出像素风游戏画面、循环动画、海报或角色设定图的人。
- 做 2D 横版/俯视小游戏原型、像素 GIF、像素壁纸、像素菜单或 HUD 的人。
- 不适合：要矢量图、3D 模型或写实图的需求。

## 环境要求

| 用途 | 要求 |
|---|---|
| 看作品 | 任何支持 WebGL2 的浏览器 |
| 跑脚本 | Node.js 22 或更新（无头驱动用 Node 内置 WebSocket），加 Chrome 或 Chromium。会自动查找；可用 `CHROME=/path/to/chrome` 指定 |
| 可选 | `ffmpeg`，用来输出 MP4 和 GIF。在 PATH 或常见安装目录里查找，`PX_FFMPEG` 可覆盖。没有它时 `record` 只写 PNG 帧序列 |
| 依赖 | 不需要安装任何 npm 包、打包器或 CDN |

本机自检：`node skills/pixelcore/scripts/selftest.mjs`。
（本次在整理用的 Linux 机器上跑过：Node 22.20.0、Chrome、ffmpeg 7.1.6 都通过，结果 PASS，只有一条「软件 WebGL2 正确但慢，帧耗时数字没有意义」的警告。）

## 安装

```sh
npx skills add xikhar/pixelcore            # 装到当前项目
npx skills add xikhar/pixelcore -g         # 装到用户级，所有项目可用
npx skills add xikhar/pixelcore -a claude-code
```

手动安装：把 `skills/pixelcore/` 整个文件夹复制到 `~/.claude/skills/pixelcore/`（Claude Code），或其他 Agent 的 skills 目录（例如 `.agents/skills/pixelcore/`）。

升级：用同样方式再装一次，或替换该文件夹。**用旧版本做的项目自带一份引擎副本，不会自动变**。要换成新引擎，按 `CHANGELOG.md` 的「Upgrading」操作：复制哪些文件夹、旧调用现在叫什么、哪些地方画出来会不一样。已知限制也写在 CHANGELOG 里。

## 怎么开始：直接对 Agent 说

Skill 会在这些话题上触发：像素画、复古画面、2D 游戏、平台跳跃、像素动画、视差、2D 光照。说清楚你在意的（题材、氛围、尺寸、时长、愿意花多少时间），其余交给 Agent。README 给的说法示例：

- 「A 480×270 side-scrolling platformer screen: a hillside lumber camp at noon with hard shadows, one controllable character, and a single HTML file I can share.」
- 「A 6-second seamless pixel loop of a cable-car station at dusk, its cars moving and its lamps coming on. Give me an MP4 and a GIF.」
- 「A 270×480 pixel-art poster of a quarry lift in fog at night, lit by its work lamps.」
- 「Design a small fox-like wanderer in pixel art: a sheet with front, three-quarter, side and back views, plus idle and walk loops as GIFs.」
- 「Here is a photo of my street. Build a still of it at dawn in pixel art.」／「Here is my sketch of the layout.」
- 「Here is a screenshot of my game (256×224, top-down). Add a boiler room in exactly this style.」

时间预算：你没说的话，Skill 自己定，静帧或 UI 约 45 分钟，循环、短片或小游戏约 90 分钟。README 说时间越多效果越好。

## 交付类型（`new-project.mjs --kind`）

| kind | 含义 | 备注 |
|---|---|---|
| `still` | 静帧、海报 | poster 等同 still |
| `loop` | 无缝循环动画 | |
| `film` | 短片 | 从 `loop.js` 起步 |
| `game` | 横版游戏 | `--view above` 改成俯视游戏 |
| `toy` | 可以戳一戳的互动画面 | 等同 game |
| `character` | 角色设定图 | sheet 等同 character |
| `ui` | UI 界面 | |

其他选项：`--example chime|pressing|tipping` 用一个小的完整示例起步；`--team far,mid,life` 让多个构建者分文件夹做一个场景；`--size` 任意 WxH，预设有 640x360、480x270、320x180、480x360、360x360、360x640、840x360，默认 640x360。不写 `--kind` 时得到一个灰色的横版演示场景。

（本次实测：`new-project.mjs demo --kind loop --size 480x270` 成功，复制了 258 个引擎文件，生成 `DECISIONS.md`、`index.html`、`main.js`、`plan.json`、`rows/`，并分配端口 8384；随后 `preview.mjs main.js --at 0,1.5` 不用浏览器就画出了两个时刻的帧。）

## Agent 实际走的流程（`SKILL.md`）

顺序是：定方案 → 搭大形 → 打光 → 加运动 → 看图。大形或光不对的帧不要先去精修。

1. **开时钟**：`round.mjs --start --kind <kind>`，在做任何事之前。
2. **拆解输入，写规格和计划**：先把需求里的东西拆成机制（`ref.mjs apart 1`），再给每个可见物体写一行 `PLANE | SHAPE | FORM | MATERIAL | LIGHT | MOTION` 并选套件。规格写进项目里的 `DECISIONS.md`，写代码前每一行都要填数字。计划检查 `plan-check` 要干净。
3. **第一版**：该类型的首页把计划以打光后的样子显示出来；在 1× 下大块、明暗次序和主光要吻合。
4. **测试条**（场景类）：看这一帧的 `albedo`、`normal`、`light`、`occluder` 视图，问题在这里修，后面的表面都会继承。
5. **形体和材质**：从最大的区域开始。
6. **打光，一次只加一个算子**：主光 → 补光 → 灯 → 投影和接触阴影 → 空气 → 反射 → 泛光 → 调色板吸附。光站稳后用 `tone.mjs fit` 配调色板。
7. **运动**（循环、短片、游戏）：每个平面至少一个会动的东西，全场共用一阵风。
8. **看图轮次**：按区域看，直到 `round.mjs` 给出 `CAPTURE NOW`。
9. **交付**：只截一次图、跑检查、执行 `round.mjs --handover`，然后写诚实的说明：先放 handover 那一行，再写做了什么、关键数字、哪里不够、哪些没验证。

时间分配：前 15% 完成第一次看图、规格和计划；35–45% 前做出第一个能跑的版本；之后按区域看图，每 3–8 分钟一轮，直到 80%；最后 20% 截图、检查、写说明。

## 常用命令

```sh
S=<skill 文件夹的绝对路径>

# 开工
node $S/scripts/round.mjs --start --kind still      # 时钟；只有用户说了时长才加 --budget <分钟>
node $S/scripts/selftest.mjs                       # 每台机器跑一次
node $S/scripts/new-project.mjs my-work --kind still --size 480x270
cd my-work && export PX_PORT=<它打印的端口>          # 之后每个脚本都读 PX_PORT；round.mjs 在项目目录里运行
node $S/scripts/serve.mjs --port $PX_PORT --detach  # 后台起本地服务，浏览器打开 http://localhost:$PX_PORT/

# 计划
node $S/scripts/refkit.mjs plan ref/input.png --size 480x270 --out plan.json --sheet shots/plan.png   # 有参考图
node $S/scripts/refkit.mjs plan --template > brief.json   # 只有文字：填好 brief.json 再 plan --brief brief.json --out plan.json

# 看图与对比
node $S/scripts/preview.mjs main.js --at 0,1.5,3 --out shots/now.png   # 不用浏览器，每个时刻约一秒
node $S/scripts/refkit.mjs compare ref/input.png shots/one.png --beside shots/both.png --worst 8
node $S/scripts/tone.mjs fit main.js --out palette.js
node $S/scripts/shot.mjs index.html --out shots/first.png --view final,prelut,albedo,normal,light,occluder --scale 2
node $S/scripts/shot.mjs index.html --probe 120,88      # 查一个像素为什么是这个颜色

# 轮次与交付
node $S/scripts/round.mjs                              # 每改 2–3 次跑一次，最后给一个 == NEXT (verdict) ==
node $S/scripts/round.mjs --complete
node $S/scripts/round.mjs --handover                   # 唯一的交付方式

# 检查与导出
node $S/scripts/shot.mjs index.html --out shots/boot.png --t 0 --strict   # 查控制台、异常、请求、GL 错误
node $S/scripts/record.mjs index.html --out shots/chk.mp4 --seconds 8 --check   # 查接缝和节奏，不保留视频
node $S/scripts/record.mjs index.html --out out/loop.mp4 --seconds 8 --fps 25 --gif --twice --motion   # CAPTURE NOW 后只录一次
node $S/scripts/build-single.mjs index.html --out dist/game.html   # 打包成一个可分享的 HTML 文件
```

查资料：`ref.mjs --route <kind>` 给出该类型的阅读路线；`ref.mjs api <调用名>` 打印某个调用的卡片（`--all` 看完整手册）；`ref.mjs --find <词>` 按东西找调用；`ref.mjs rows` 列出可直接复制的现成参数。每个脚本都有 `--help`，失败时退出码非 0（3 表示页面抛错）。

`round.mjs` 的结论：`NOT DONE`（列出未完成项）→ `CAPTURE NOW`（到 80%，长录制会更早）或 `OVER BUDGET`。到截图节点后 handover 才回答 `HAND OVER: OK`；之前会 `REFUSED`。「能跑」「检查通过」都不算交付理由。确实要提前停：`--handover --early "原因"`。

## 画面的六个组成（理解引擎用）

| 组成 | 是什么 | 代表调用 |
|---|---|---|
| PLANE 平面 | 一层：深度带、视差、明度范围、雾气占比 | `layerStack`、`bakeScene` |
| SHAPE 形状 | 轮廓遮罩 | `shapePoly`、`shapeCurve`、`shapeBlob` 等 |
| FORM 形体 | 每个像素朝哪、在表面的位置 | `formFlat`、`formPlane`、`formRound` 等 |
| MATERIAL 材质 | 色阶、图案、磨损、发光、对光的反应 | `patternOf`、`paintSurface`、`stampSet` 等 |
| LIGHT 光算子 | 打光后画面里的一个光源或效果 | `keyLight`、`addLight`、`bakeOcclusion`、`bakeReflection` |
| MOTION 运动算子 | 画好的形状随时间变化的方式 | `createPart`、`createWarp`、`createField`、`motionOf` |

套件（机制）：绳线 `createThreads`、分枝 `growPlant`、软团/烟 `createLobes`、火焰、液面 `createMedium`、颗粒 `createMatter`、碎裂 `createFracture`、粒子标记 `createMarks`、射击 `createShots`、群体 `createMembers`、身体 `createBody`/`createHero`、载具 `createVehicle`、风 `createWind`、灯 `addLight`、闪电 `createLightning`、反射 `createReflection`、横版 `createPlatformer`、俯视 `createTopdown`、种子生成关卡 `genCave`/`genRooms`/`wfc`、文字 `createLetters`、声音 `createAudio`/`createScore` 等。

## 十条规则（`SKILL.md`「The laws」，摘要）

1. 一个美术像素等于一个内部像素，只按整数倍放大；重采样会糊。
2. 不用精灵图，不用预先画好的位图。参考图只用来测量，不当贴图。
3. 光是算出来的，不画上去。画上去的阴影会被照两次，也不受灯影响。
4. 每个表面都要有形状、形体和材质，纯色平涂会像剪纸。
5. 深度靠平面分层：大约 70% 安静、30% 细节，安静不等于空。
6. 要么用自己的色阶（材质设 `light: { ramp: true }`），要么让调色板容纳光照产生的颜色（`tone.mjs fit`）。不要为了保住风格改成 `unlit`。
7. 用色块，不用噪点。标记至少 2 像素。
8. 发光点要少、要小、要是真光源；光晕来自泛光，不画光圈。
9. 运动按整像素、按停留的步进来，来自共同的原因，固定 1/60 秒一帧；循环是时间的纯函数，逐字节闭合。
10. 任意尺寸、结果可复现。用带种子的随机数，不用 `Math.random`。

## 坑和已知限制

来自 `SKILL.md`「Gotchas」：

- 深度 z ≥ 0.97 是不打光的天空。`env.frame` 会把比 z 0.18 更近的东西压成一个颜色：近处形状放在 z 0.18–0.28 作为受光形体，或用 `ink*` 画成 2–3 个不打光的色调。
- 烘焙时更近的笔触胜出，与先后无关；`fieldOn` 会画在已有内容之上（先铺它）。笔刷材质是「粘」的：`paintSurface` 会重置，自己调 `pb.brush({ mat })` 不会。
- 在模块顶层创建套件的场景模块，要先调用 `setFrame(w, h)`。
- 每页最多 256 个调色板颜色、63 个材质，超出加载时抛错。`plan.json` 里的颜色是数字；灯的 `color` 是线性 rgb（`hexToLinear(0x…)`）。
- 画上去的部件和扭曲会改图层像素：重建世界（跳转时间、切场景）前要对每个调用 `.remove()`。
- `lit: true` 的特效在暗处会消失；必须看清的标记用 `lit: false`。
- 录制默认不带 UI，需要时加 `--hud`。页面卡住时用 `node $S/scripts/node-run.mjs main.js`。

来自 CHANGELOG 0.4.0「Known limits」（节选）：

- `createStitch`：堆积或耗尽的东西每个循环会跳回一次，分摊在 `blend` 秒里。
- `createLobes` 的 `air` 不投影，也不挡灯光；循环里稳定的烟柱需要 `createStitch({ blend })` 至少 4 秒。
- 灯、聚光和灯管只照游戏平面和它前面的东西；远处图层上的灯（`env.lamps`）没有光束。
- 俯视水面只在一个深度的地面上，不倒映周围立着的东西；斜视水面只适合静止视角。
- `createFracture` 只在游戏平面，每个套件一个烘焙层。
- `createMembers` 的人物会互相穿过，除非在网上设 `rules: { apart }`。
- 实体身体适合画面里一两个超过 80 像素的人物，每次换姿势 1–2 毫秒。
- `createTopdown` 只有一个地面高度；没有墙跳、游泳、移动平台或可破坏砖块。
- 整段混音只有一个房间，声音不能和听者处在不同房间。
- 暗角、扫描线和闪光会吸附到最近的调色板颜色；扫描线需要整数放大 2 倍以上。

导出注意（`record.mjs --help`）：

- MP4 默认 yuv420p，每 2×2 输出像素只存一个颜色样本，奇数倍放大（×1、×3）会糊掉 1 像素的颜色细节，record 会警告。原尺寸文件用 GIF 或 PNG 帧。
- GIF 延迟是整百分之一秒：20、25、50 fps 每帧时长相同，30 fps 会在 3 和 4 百分之一秒之间交替。循环 GIF 建议 25 fps。
- GIF 放大会让文件迅速变大：繁忙的 640×360、6 秒循环放大 2 倍约 5–10 MB。
- 从 0.3.0 升级时，0.3.0 会默默忽略的错误选项现在会直接抛错并提示正确名字。

## 仓库结构

```text
README.md                 说明
CHANGELOG.md              各版本变化、升级说明、已知限制
LICENSE                   MIT
skills/pixelcore/         要安装的 Skill 本体
  SKILL.md                入口：画面由什么组成、规则、方法、该读哪份参考
  references/             分主题参考（light、motion、characters、formats、checks 等）
  assets/engine/          引擎（入口 pixelcore.js），约 260 个无依赖 ES 模块，WebGL2 + Web Audio
  assets/rows/            套件的现成参数
  assets/pages/           每种交付物的首页
  assets/starter/         index.html + main.js + DECISIONS.md；team/ 多人分工模板
  assets/examples/        三个小的完整示例
  assets/gallery/         用 Skill 做的作品、套件效果图
  scripts/                Node 工具
```
