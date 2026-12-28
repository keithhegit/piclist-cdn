# 3D Vibecoding 游戏案例集与评测展示站汇总 - 网页

<callout icon="🗂️" color="gray_bg">
	**调研日期**：2026-12-28（Asia/Shanghai）
	**来源**：Keith 常用的四个 3D vibecoding 案例集站（threejs.cc、aicookd.com、artificialanalysis.ai/3d/、patch.gg），加上当天用 curl 实测核验的补充站点
	**说明**：这是多站点汇总，URL 属性留空；本条为站点调研，不是视频或口播，因此没有逐字稿
	**Keith 已部署案例**：patch.gg 的 Small Magic 改编版「小T魔法师」 https://modeling.keithhe.com/labs/little-t-mage/
</callout>

## 攻略摘要

> 调研日期：2026-12-28（Asia/Shanghai）。所有站点均在当天用 curl 实测状态码与页面内容；数量、排名、播放量等数字均为当天页面显示值，会随时间变化。

## 一句话定位

一份面向 Fable / Opus / Astra 等模型做 3D 游戏与交互场景 vibecoding 的「去哪找案例、去哪对比模型、去哪试玩和看源码」站点清单：Keith 常用的 4 个站 + 6 个核心补充站 + 4 个延伸参考站。

## 总览对比表

| 分组 | 站点 | URL | 实测 | 核心定位 | 在线试玩 | 源码 / Prompt | 按模型筛选 |
|---|---|---|---|---|---|---|---|
| 常用 | Three.js 作品库 | https://threejs.cc/ | 200 | 中文 Three.js / WebGL 3D 作品库，按模型设专区 | 多数可直接体验 | 开源专题 271 个；详情页标注制作模型与作者来源 | 有（GPT-6.3 Astra、GPT-6.2 Astra、Claude Fable 5.2、Gemini 4 Neon 等专题） |
| 常用 | aicookd | https://aicookd.com/ | 200 | 从 X 抓取的 AI 创作目录，每 2 小时更新 | 站内不内嵌，跳转 X 原帖（「Try it / view on X」） | 未见 Prompt / 源码入口 | 有（按 category / model / creator） |
| 常用 | Artificial Analysis AA-3D | Keith 给的 https://artificialanalysis.ai/3d/ 现为 **404**；可用入口：https://artificialanalysis.ai/3d/explorer 与 https://artificialanalysis.ai/evaluations/aa-3d | 404 / 200 / 200 | 同一任务书下各模型生成的交互式 three.js 场景盲评 Elo 榜 + 场景浏览器 | 可在浏览器里操作各模型生成的场景 | 可查看任务 Prompt | 有（按任务 × 模型对比） |
| 常用 | patch | https://patch.gg/ | 200 | 面向 coding agent 的浏览器游戏构建、发布、试玩与 Remix 平台 | 可直接玩 | 多数游戏开放源码（由作者决定）；Blog 附 Prompt | 不按模型分，按热度 / 货架 |
| 核心补充 | Astra 3D Atlas | https://carpentry-liu.github.io/awesome-astra-3d/ | 200 | 中英双语 AI 3D 案例库，覆盖 Astra 全系列、Opus 5.6、Sonnet 5.6、Fable 5.2、GPT-Ada | 有「演示入口」276 个 | 源码 / 工程 283 个；原始提示词 68 个 | 有 |
| 核心补充 | ThreeJS AI · Vibe Coding Examples | https://threejsai.com/vibe-coding-examples/ | 200 | Three.js / WebGL / WebGPU 案例站中的 AI vibe coding 专区 | 有 live demo | 部分开源 | 条目标注所用模型 |
| 核心补充 | VibeGamer | https://vibegamer.io/ | 200 | 从 X 搜集的 vibe-coded 浏览器游戏平台，可站内开始游戏 | 可（Start Game） | 未见统一源码入口；有 GitHub list 链接 | 有（按模型 / 类型） |
| 核心补充 | Awesome Fable 5.2 / Fable List | https://awesomeclaude.ai/awesome-fable-5-2 | 200 | Claude Fable 5.2 作品索引（游戏、3D 世界、网页、视频） | 「Playable now」309 | 开源 75；作者 Prompt 37 | 专注 Fable 5.2 |
| 核心补充 | GamesByAI | https://gamesbyai.win/ | 200 | 人工审核的 AI 制作游戏目录，多数可浏览器直接玩 | 多数可 | 未核实 | 有（AI providers / model versions / tools / engines） |
| 核心补充 | Spawn | https://www.spawn.co/ | 200 | 与 patch 同类的 AI 多人游戏制作与游玩平台 | 可 | 页面称「you own the code」 | 否 |
| 延伸参考 | AIGameShare · Vibe Coded Games | https://www.aigameshare.com/vibe-coded-games | 200 | 按模型分组的 vibe coded 游戏合集（1160+） | 可 | 未核实 | 有 |
| 延伸参考 | NeonGameWall · GPT-6.3 Astra Games | https://neongamewall.com/gpt-6-3-astra-games | 200 | 编辑实测的 59 款 Astra 6.3 浏览器游戏榜单 | 可 | 记录各游戏的制作说明 | 专注 Astra |
| 延伸参考 | astra3d.app Showcase | https://astra3d.app/showcase | 200 | Astra / Fable 3D 提示词与案例目录（自称「OpenAI Official」，页脚声明与 OpenAI 无关联） | 有 LIVE DEMO 链接 | 以 Prompt 为主 | 有 Fable 5.2 3D 分区 |
| 延伸参考 | Tripo · Astra 3D 提示词 | https://www.tripo3d.ai/zh/3d-prompts/models/gpt-6-astra | 200 | Blender 与 Three.js 3D 案例 + 可复制创作说明 | 部分「可试玩」 | 有 Prompt；部分 GitHub | 有 |

## 一、Keith 常用的 4 个站

### 1. Three.js 作品库 — https://threejs.cc/

- **定位**：中文为主（另有 English / 日本語 / 한국어）的 Three.js 3D 作品库，收录网页游戏、科学模拟和 WebGL 互动场景。
- **规模与更新**：首页显示「1,470 个作品」「更新于 2026年12月28日」。
- **模型专区**（全部专题页）：GPT-6.3 Astra（97）、Claude Fable 5.2（188）、GPT-6.2 Astra（29）、Gemini 4 Neon 3D（30）、Rez 的单 Html 体验作品（40，页面说明为 @RezAIT00 用 Claude Sonnet 5.6 生成的单文件 HTML 三维作品，全部开源）、开源专题（271）、AI 3D 制作（26），以及科学教育、太阳系模拟、在线驾驶模拟等题材专题。
- **内容形态**：每个作品有中文详情页，写明作者、技术栈、制作模型、作者原帖依据、操作方式、是否需要登录 / WebGPU，并给出「立即体验」和源码链接。例：Manhattan 详情页记录 Blendi 原帖「I built an open-world Manhattan with 45,167 buildings using 6.3 Astra, and it's fully open source (MIT)」，体验地址在 patch.gg。
- **附加**：3D 素材导航（games.threejs.cc/resources/…，如 Kenney、Poly Haven、Quixel 等）、「AI 3D 制作指南」（/topic/ai-3d/，含可直接试用的提示词和 Three.js Skill）、提交作品入口。
- **站长**：X 用户 @rockeymen 多次发帖称自己在做 threejs.cc 这个 3D 案例网站。
- **适合怎么用**：中文阅读体验最好的综合入口；按模型专区横向比较 Astra / Fable / Gemini 的 3D 效果，找开源可复用的实现。

### 2. aicookd — https://aicookd.com/

- **定位**：页面自述「A curated directory of AI-made games, 3D worlds, toys and tools built with Grok, Claude, ChatGPT, Gemini and more, with creator credit and the model used. Updated every 2 hours.」由 @ronmillar 创建。
- **规模**：首页显示 1609 个 creations；分类页：Other AI-made experiments 1077、AI-made 3D worlds & scenes 245、AI-made games 187、apps & tools 44、art & visuals 34、music & audio toys 22。
- **按模型**（model 页）：Claude 646、ChatGPT / OpenAI 623、Astra 136、Gemini / Google 63、Fable 34、DeepSeek 28 等。
- **内容形态**：列表按批次展示，附作者、X 账号、所用模型、X 点赞数（observed）和发布时间；详情页链接到 X 原帖，站内没有看到内嵌试玩。
- **适合怎么用**：追最新（每 2 小时更新）的 X 上 AI 游戏 / 3D 作品，按模型或点赞找热门案例；想玩需要再跳到原帖找试玩链接。

### 3. Artificial Analysis AA-3D — 入口需更新

- **链接状态**：Keith 给的 https://artificialanalysis.ai/3d/ 在 2026-12-28 实测返回 **404**（/3d 同样 404）。目前可用的是：
  - 场景浏览器 AA-3D Explorer：https://artificialanalysis.ai/3d/explorer （200）
  - 榜单与方法：https://artificialanalysis.ai/evaluations/aa-3d （200）
  - Showcase 轨道：https://artificialanalysis.ai/3d/explorer?track=showcase （200）
  - Wayback 存档显示 2026 年 11 月 /3d/explorer 的带参数链接可访问；/3d/ 本身何时改为 404 未核实。
- **定位**：AA-3D v2「Interactive 3D Experience Benchmark」。模型以 agent 身份（通过其开源 harness Stirrup）在带 GPU 的沙盒里，把一份书面任务书做成一个交互式 three.js 网页；Elo 来自招募评审的盲选两两投票，失败的任务记为负。
- **任务**：15 个公开任务 + 不公开的私有任务；公开任务包括可玩弹球台、罗马斗兽场、章鱼打架子鼓、F-22 / 旧金山飞行模拟、下坡滑雪游戏等。每题任务书为标题 + 一句话目标 + 七行约束（形态、动画、模拟、行为、外观、交互、依据）。
- **当前榜单（AA-3D v2 Elo，页面显示）**：1 GPT-6.3 Astra (Max) 1360；2 GPT-6.2 Sol (Max) 1281；3 Claude Sonnet 5.6 (Max) 1259；4 Claude Opus 5.6 (Max) 1246；5 Gemini 4 Neon (Xhigh) 1219；6 Claude Fable 5.2 (Max) 1208；其后为 Gemini 4 Carbon、Gemini 4 Hydrogen、Claude Opus 5.5 等，共 22 个模型。页面另给出每任务成本与输出 token 对比。
- **Explorer**：按任务和模型加载对应场景，可查看 Prompt、Restart、3D only、Full screen；Showcase 轨道是「在基准之外单独运行生成的场景，不参与投票和排名」。
- **适合怎么用**：选模型时看同一任务下不同模型的实际 3D 产出差异与成本；给自己的 agent 参考任务书写法。

### 4. patch — https://patch.gg/

- **定位**：页面标题「patch · build and play games」，自述「Play free browser games, right in your browser. Build your own with your coding agent and publish them on patch.」
- **面向 agent**：https://patch.gg/agents 提供一段 Prompt，让 coding agent 安装命令行工具 pch，并接入 patch 的 MCP server 与 skill；说明会为 Claude Code、Codex 和 Cursor 做配置。平台提供发布、多人房间、存档与排行榜、云端 Blender（https://patch.gg/blender）、免费封面图、带许可证的素材库、开放仓库。
- **源码与 Remix**：游戏页有「Source & credits」；联创 @BlendiByl 在 X 上说 patch 上的游戏默认开源（由作者决定），社区可以在已有游戏上继续做，并提到 Small Magic 的情况。
- **Blog**：https://patch.gg/blog 有多篇 three.js 技术拆解并附 Prompt，例如「how to make destructible buildings in three.js」（以 Small Magic 为例）、「how to make ai game vfx for three.js」、「how to make a multiplayer browser game with no server」。
- **适合怎么用**：找可玩、可 Remix、多数可看源码的 AI 浏览器 3D 游戏；参考 Blog 的实现拆解与 Prompt；把自己的 agent 接到 patch 发布作品。

#### patch.gg 里的 Small Magic（Keith 已部署过的案例）

- **原作页面**：https://patch.gg/games/blendi/small-magic ；试玩：https://patch.gg/play/blendi/small-magic ；源码：https://patch.gg/games/blendi/small-magic/source ；官方介绍站：https://smallmagic.gg/
- **作者**：@blendi，页面标注 with @rehan、@pmar、@nick。
- **玩法 / 题材**：页面简介「Staff magic in a painted meadow.」玩家是持杖巫师，有三种玩法：Boss fights（首个 Boss 为 Hyperion, the Sun That Walks）、1v1 巫师对决（好友链接、快速匹配、练习）、Sandbox（在草场自由施法，可破坏建筑与地形）。法术包括黑洞 Singularity、时间停止 / 回溯 Time、切开地形的 Cleave、Gather、Zenith、The Shrine（pmar 的法术）等；README 提到还可用摄像头手势施法。分类标注 Sandbox、Action、Simulation，支持 1–4 players。
- **数据（页面显示）**：约 2.2M plays、775 remixes、2.9K likes；页面显示创建于 2026-11-14（UTC），最新提交 907f359「2.26.1: Sync staff designs and equipped staff with Patch」，署名 Codex，Dec 26。
- **所用模型**：patch 官方 Blog 写明「Small Magic was made by @BlendiByl with Claude Fable 5.2」，并引述首版「in 1 day」、七个法术、「about 1800 physics pieces to destroy and zero 3D models or textures」。X 上多条第三方帖子也说 Blendi 用 Claude Fable 5.2 一天做出 Small Magic。
- **技术**：源码 README 头部标注「engine: three.js」，使用 three.js 0.186.1；Blog 说明画面用 WebGL 绘制，破坏物理用 three-avbd 在 WebGPU 上运行，没有 WebGPU 就没有破坏效果。
- **许可**：README 写明游戏采用 Patch licence：任何人可在 Patch 上玩、阅读和 Remix（需署名），未经作者许可不得把游戏或其 Remix 带离 Patch；2.2.1 及以前版本曾以 MIT 发布。**这一点对站外部署 / 二次发布有影响，引用或再分发前需确认授权。**
- **Remix 生态**：衍生作品很多，如 Odd Magic（@oddava）、Small Magic: Grimoire Showdown（@pmar）、Small Magic: Lyra's Realm、Small Jutsu、Small Magic (Webcam Hands) 等。
- **Keith 的部署记录（已核实）**：
  - 线上地址：https://modeling.keithhe.com/labs/little-t-mage/ （实测 200，页面标题「小T魔法师」）
  - 署名页：https://modeling.keithhe.com/labs/little-t-mage/credits-zh.html ，写明「《小T魔法师》改编自 blendi 与 Patch 团队的《Small Magic》。小T的 CRT 造型、材质与动作由 Keith He 创作。」
  - 源文件：GitHub 私有仓库 keithhegit/modeling-pages 的 site/labs/little-t-mage/ ，其中 CREDITS.md 开头为「Small Magic Duel: credits」「Playable Teammate CRT (Little T) and its animation by Keith He.」
  - 提交记录：2026-12-07 11:06（Asia/Shanghai）「Publish Little T Mage solo in MeshAny Labs」，同日还有开屏菜单、战斗光标、杖身与晶体光晕渲染等修改。
  - Notion Linked Resources 中按标题 / URL 检索「Small Magic」「小T」「little-t」「patch」，没有找到专门记录该部署的页面。

## 二、新增热门站点

### 核心推荐补充

#### 1. Astra 3D Atlas — https://carpentry-liu.github.io/awesome-astra-3d/

- **实测**：200；GitHub 仓库 carpentry-liu/awesome-astra-3d 显示 61 stars，最近推送 2026-12-28 09:54（Asia/Shanghai）。
- **定位**：中英双语 AI 3D 案例库，GitHub 描述覆盖 GPT-Ada、GPT-6.3 Astra、Claude Opus 5.6、Claude Sonnet 5.6 与 Fable 5.2，涉及 Blender、Three.js、Unreal Engine 等。
- **规模（首页显示）**：1244 个 Astra 案例；按模型：GPT-6.3 Astra 548、GPT-6 Astra 454、GPT-6.2 Astra 207、Opus 5.6 210、Claude Fable 5.2 70、Sonnet 5.6 18、GPT-Ada 10、GPT-Image-2.6 32。材料：源码 / 工程 283、原始提示词 68、演示入口 276、完整视频 584。
- **类型**：3D 游戏 253、程序化场景 226、角色与动画 157、建筑可视化 98、Blender 建模 96 等。
- **详情页**：每个案例有独立档案页，记录作者、原始来源、演示、提示词 / 过程公开情况、完整录像与核查说明；首页注明「按来源分级收录 · 尚未独立复现」。
- **适合怎么用**：想同时看演示、源码和提示词时的首选中文案例库；用「同题对照」比较不同模型做同一题材的效果。

#### 2. ThreeJS AI · Vibe Coding Examples — https://threejsai.com/vibe-coding-examples/

- **实测**：200；首页 https://threejsai.com/ 也是 200。
- **定位**：Three.js 案例站，首页称收录 838 个 Three.js / WebGL / WebGPU 项目，其中 783 个有 live demo、237 个开源，标注 Updated Dec 27, 2026。
- **Vibe Coding 专区**：页面描述「290+ vibe coding examples in Three.js: AI-generated games, 3D worlds and websites built with Claude, GPT, Gemini, Codex and other models, most-liked first.」条目写明作者与所用模型，例如 Saltline（Fable 5.2）、Nobody（Claude Opus 5.6）、Ravine（Astra 6.3）。
- **附加**：有 prompts 页面做模型对比，如「fable vs opus」系列。
- **适合怎么用**：英文圈 Three.js 案例的补充来源，按点赞找高热度 AI 3D 作品，并顺带看开源实现。

#### 3. VibeGamer — https://vibegamer.io/

- **实测**：200；模型页 https://vibegamer.io/model/gpt-astra-6-3-games 显示「173 games」，Updated December 27, 2026。
- **定位**：首页自述「High quality indie games people built with AI coding tools like Claude and Codex. Hunted from X, playable right in your browser.」
- **内容形态**：游戏详情页有 Start Game、播放 / 游玩次数、点赞比例、评论、运行平台（如 Desktop）、标签（类型 + 模型）和原始 Play URL；首页有实时在玩人数榜，并提供 Claude Opus 5.6、Claude Fable 5.2 游戏合集入口。支持多语言（含简体中文）。
- **相关**：vibegamer.app/games/ 是它的数据库页（156 款，含作者、模型、类型、托管地址、游玩次数）。
- **适合怎么用**：直接在线试玩热门 vibe-coded 3D 游戏，按模型筛选，看玩家反馈。

#### 4. Awesome Fable 5.2 / Fable List — https://awesomeclaude.ai/awesome-fable-5-2

- **实测**：200；对应站点 https://fablelist.000ooo.ooo/ 200；GitHub fengyiqicoder/awesome-fable-5.2 显示 2747 stars。
- **定位**：Claude Fable 5.2 作品索引。页面显示 488 examples：Games 152、3D Worlds & Scenes 65、Web Pages & Tools 70、Animation & Film 22、Video-only Demos 179；筛选标签：Playable now 309、Open source 75、Creator prompt 37。
- **更新**：Fable List 页面显示 Last updated 2026-12-12，并称每 12 小时更新；姊妹站 Opus List https://opuslist.000ooo.ooo/ （Claude Opus 5.5，195 live works，Last updated 2026-12-04）。
- **适合怎么用**：专门找 Fable 5.2 的游戏 / 3D 案例，优先筛「Playable now」「Open source」「Creator prompt」。注意列表更新时间相对较早。

#### 5. GamesByAI — https://gamesbyai.win/

- **实测**：200。
- **定位**：自述「a curated directory of games people built with Claude Code, Cursor, Codex and other AI tools. We review each one before it's listed, and most of them play right in your browser」。
- **筛选维度**：AI providers、model versions、AI tools（Claude Code、Cursor、Codex…）、Engines（Three.js、Phaser、Godot…）、Genres、Game jams（Vibe Jam archives）、Creators、Trending、Multiplayer、Mobile。首页计数显示 Three.js 322、Claude 264、Claude Code 224、GPT 121 等。
- **适合怎么用**：按引擎（Three.js）或工具筛选可玩的 AI 游戏，看玩家评分排序。

#### 6. Spawn — https://www.spawn.co/

- **实测**：200（spawn.co 跳转到 www.spawn.co）。
- **定位**：与 patch 同类的游戏制作与游玩平台。页面写「make a multiplayer game for free with Spawn 7」「build with Savi, write your own code or bring any coding agent」「you own the code. Spawn runs the servers for free」「publish once for players on the web, iPhone and Android」。
- **内容**：首页展示热门游戏与在线人数，如 Aftershock（@mattshumer）等；X 上有讨论对比 Patch 与 Spawn 的增长。
- **适合怎么用**：作为 patch 之外的 AI 游戏发布 / 试玩平台对照，找平台上的热门 3D 游戏。

### 延伸参考

- **AIGameShare · Vibe Coded Games** — https://www.aigameshare.com/vibe-coded-games （200）：「1160+ free browser games built by prompting AI coding agents」，按模型分组：Claude Fable 157、Claude Opus 449、GPT-6 Astra 111 等；偏平台自有发布的游戏。
- **NeonGameWall · GPT-6.3 Astra Games** — https://neongamewall.com/gpt-6-3-astra-games （200）：编辑实测 59 款 Astra 6.3 浏览器游戏，Updated December 26, 2026，附按 X 点赞排序的榜单与每款的制作说明。
- **astra3d.app Showcase** — https://astra3d.app/showcase （200）：标题写「OpenAI Official 3D & Spatial Computing Showcase」，但页脚声明「NOT AFFILIATED WITH OPENAI OR TRIPO INC.」，属独立提示词目录；有 Fable 5.2 3D、Hall of Fails 等分区。引用时不要当作 OpenAI 官方站。
- **Tripo · Astra 3D 提示词** — https://www.tripo3d.ai/zh/3d-prompts/models/gpt-6-astra （200）：「浏览 Astra 3D 提示词与真实作品」，页面显示 445 个灵感，可按模型筛选，部分可试玩、部分有 GitHub；对应仓库 TripoGrowthLab/awesome-astra-prompts（470 stars）。其「AI 泔水」打分入口 /zh/3d-ai-slop 本次 curl 返回 403（验证页），未能核实内容。

### 已排除 / 不可用

- https://dailynewgames.com/ ：410，页面显示「DailyNewGames has shut down」（threejs.cc 首页仍有指向它的链接）。
- https://vaibie.com/ ：522，未能访问。
- https://artificialanalysis.ai/3d/ ：404（见上文，改用 /3d/explorer）。
- Player 3（https://player3.gg/ ）：可访问，但是泛 indie 浏览器游戏平台，未体现 AI / 模型维度，暂不列入。
- GitHub hhxpoint/awesome-gpt-6.3astra（5 stars，56 works）：规模较小，作为备选。

## 三、使用建议与避坑

1. **找灵感 / 中文阅读**：先看 threejs.cc 的模型专区，再到 Astra 3D Atlas 查源码与提示词。
2. **追新**：aicookd 每 2 小时更新，适合看 X 上最新作品；但它主要跳转原帖，试玩链接要再找。
3. **选模型**：看 Artificial Analysis AA-3D 的同题盲评榜与 Explorer；注意 Keith 收藏的 /3d/ 已 404，建议改收藏 /3d/explorer 与 /evaluations/aa-3d。
4. **可玩 + 可 Remix + 源码**：patch（以及同类的 Spawn）、VibeGamer、GamesByAI。
5. **Fable 5.2 专项**：Awesome Fable 5.2 / Fable List，以及 threejs.cc 的 Fable 5.2 专题（188）。
6. **避坑**：
   - 模型归属以作者原帖为准。例：NeonGameWall 指出 Starry Nightrider 作者最初说用 Fable 5.2，后来版本标注 Astra 6.3。
   - 各站收录口径不同，数量不可直接比较（例：astragame.org 讨论过 VibeGamer 与其他目录对 Astra 游戏计数差异的原因）。
   - 注意许可证：Small Magic 当前版本为 Patch licence，限制带离 Patch；早期版本曾为 MIT。
   - 部分 3D 作品需要 WebGPU 桌面浏览器（如 threejs.cc 收录的「玉京」「Where Heaven Rests」，以及 Small Magic 的破坏物理）。
   - astra3d.app 标题中的「Official」与其页脚声明矛盾，按第三方目录对待。
