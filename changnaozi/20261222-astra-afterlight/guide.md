# GPT-6.3 Astra 做照片级浏览器游戏 Afterlight - OpenAI

## 一句话定位

OpenAI 官方开发者博文：作者用 **GPT-6.3 Astra（Codex Persistent mode）** 从零写自定义浏览器引擎（Three.js + 自研全局光照），做出可在网页里第一人称走动的照片级废弃市政泳池游戏 **Afterlight**；抖音「马特奥」片是对该文的中文解说，不是另一套流程。

## 这篇文章讲什么

1. **目标**：浏览器里照片级第一人称场景；全局光照从第一性原理实现（直射 + 反弹）。
2. **场景演进**：空项目 → 废弃车间 → 抽干的市政泳池 → 第二个「还在营业」的泳池 → 大理石彩窗泳池（Bassin des Iris）。
3. **引擎取舍**：太阳固定 → 漫反射反弹可 **烘焙**（原泳池约 41 分钟一次；lightmap 每像素约 768 样本、最多 5 跳）；水坑倒影与手电筒 → **实时**；网格/相机用 Three.js，烘焙用 C++ path tracer，浏览器侧 GLSL。
4. **工作方式**：Persistent mode 长跑；先概念图再建模；边玩边截图反馈；修 bug 时写明站位/朝向并让 Astra 存视角复测。
5. **速度**：第一条提示词后约 **28 分钟**拿到可走车间；要泳池后 **不到 1 小时**已在 4K 测试。

## 上手顺序（可照做）

1. 打开 Codex，选 **GPT-6.3 Astra**，用官方推荐的 **Persistent mode** 跑长任务。
2. 用文末「示例提示词」或「第一条提示词」要一个**能本地打开走动**的最小版本（先别写满需求）。
3. 自己走进去玩；不对的地方发**截图**，并写清「我站在哪、朝哪看、怎么进出」。
4. 需要大改空间（例如车间改泳池）直接说，不必推倒项目；用「Lighting brief」把目标钉成 tech demo（自定义 GI）。
5. 固定太阳、复杂间接光 → 让它烘焙；随视角/手电筒变的 → 明确要求实时。
6. 加第二区域前，可先要求「一间一间讲过渡与声画，先别实现」。
7. 戴耳机打开 ChatGPT Sites 演示，按 `G` 开关反弹光、`F` 试手电筒，对照文章理解烘焙 vs 实时。

## 关键提示词（英文原文可复制；说明见全译）

### 起步 / 第一条

```text
Build a photorealistic first-person scene in the browser with global illumination and high dynamic range (HDR). I'd like an abandoned building with graffiti and signs that people have been living there. It's golden hour outside. Sunlight comes through broken walls and windows and lights up parts of the interior.

It should feel like walking around with a body camera. Start in an empty project and leave the neighboring projects alone. Use reference images, inspect what you render, and split up the work among agents where it helps.
```

### 光照定位

```text
This is a tech demo for a custom implementation of global illumination. Use whatever other techniques help make the scene more photorealistic.
```

### 后续打磨（合并版）

```text
Put as much detail into modeling the yard I can see through the hole in the wall as you put into the pool. It should be just as cluttered out there.

The wall textures are too repetitive. We need a lot more variation. And can we give the tiles a proper glossy finish? I want to see how they reflect the light as I walk past.

Can we have 100 times as much clutter and rubble?
```

### 第二泳池（先叙述、后实现）

```text
Walk me through the transition and what I'd see and hear room by room. I want it pristine, full of pool toys, and increasingly eerie. Don't implement it yet.

Rework the sound in both areas. No music, and nothing physically hunting the player. I want to hear the pool, the machinery, and once in a while a strange cracking sound.
```

### 作者今天会用的综合示例

```text
Build me the most photorealistic first-person experience you can get running in a browser. I want to see how far we can push a custom game engine with HDR and a global illumination system built from first principles.

I’m imagining an abandoned municipal swimming pool. It’s been empty for years. Broken tiles, graffiti, a little water left in the deep end, traces of people who’ve been living there. It’s filthy. But outside it’s a beautiful sunny day, late in the afternoon. Low sunlight comes through the broken windows and holes in the roof. I want to see it hit the wet tiles and light up a wall the sun never touches.

I want to feel like I’m walking through this place with a body camera. Let me walk right up to things, look down at my feet, and turn around. The view back into the room should be just as convincing as the opening shot.

Study real photos for scale, materials, and light. Build the scene in code. Work out what you can bake ahead of time and what needs to react as I move.
```

其余提示词（本地预览、画质与瓷砖、走廊闪烁、大理石泳池、Astra 生成贴图时的「no shine」节选）见下方「中文全译」。

## 坑

| 坑 | 说明 |
|---|---|
| 把抖音当一手流程 | 马特奥片是解说；提示词与技术细节以 OpenAI 博文为准。 |
| 一口气压满需求 | 作者建议先要可玩版，玩出问题再提。 |
| 把 z-fighting 当光照 bug | 湿地「方格」其实是地基与地板同高；降低地基即好。 |
| 截图不写走位 | 闪烁类问题截图里可能看不出；要写进/出方向，并让 Astra 存视角复测。 |
| 乱改开口/太阳却不重烘焙 | 新开门洞或改太阳角需要重新 bake 日光。 |
| 与飞@FlY 流程混用 | 飞的抖音是 **Codex + BlenderMCP** 做二次元角色；本文是 **自定义浏览器引擎 + GI**，不是 Blender 角色管线。 |

## 适合谁

- 想用 GPT-6.3 Astra / Codex 做 **Web 实时 3D / 技术向 demo** 的人
- 关心全局光照、烘焙 vs 实时、PBR 材质、HDR 的开发者
- 需要「如何跟 Astra 迭代长任务」的工作法，而不只是抄一条提示词

## 和抖音作品的关系

| | 抖音马特奥 | OpenAI 官方文 |
|---|---|---|
| 角色 | 中文解说 / 结构卡片（五章）+ 实机录屏 | 一手长文 + 完整提示词 + 技术札记 |
| 是否官方 | 否（第三方） | 是（developers.openai.com） |
| 对应关系 | 画面多次出示该博文 URL 与 Thomas Ricouard 署名；章节内容（28 分钟、41 分钟烘焙、240 万碎石、G 键反弹光、z-fighting）均可在原文找到依据 | 本文翻译与攻略对象 |

## 中文全译

官方文章中文全译见下方「中文全译」一节（Notion 正文），或弱网副本 [article-zh.md](https://cdn.jsdelivr.net/gh/keithhegit/piclist-cdn@master/changnaozi/20261222-astra-afterlight/article-zh.md)（提示词/代码保留英文并附中文说明）。
