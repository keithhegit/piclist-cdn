# 四视图叠层假三维像素技能 Sprite Stacking（开源） - GitHub

**BLOCKED：无 ASR，本条不写口播逐字稿。**

用户本轮只给了仓库名 `danielwh2/sprite-stacking`，没有视频、字幕或口播成片。作者 @dwhitedesign 在 X 上发过大量演示视频，本包未下载这些成片、也未做 ASR。下面只收录官方 README 全文，以及检索到的作者首条公开介绍帖（及其后一条明确说出「已开源」的高互动帖）原文，均标为非口播，不是听写。

## 用户提供原文

danielwh2/sprite-stacking

对应仓库：https://github.com/danielwh2/sprite-stacking

## 非口播 · 仓库 README 原文（2026-12-05 从 main 读取）

````text
# sprite-stacking

An agent skill that turns four pixel art views into fake-3D sprites you can spin. By Daniel White.

![MIT](https://img.shields.io/badge/licence-MIT-111?style=flat-square)
![Agent skill](https://img.shields.io/badge/agent-skill-111?style=flat-square)
![Python 3 + Pillow + NumPy](https://img.shields.io/badge/Python%203-Pillow%20%2B%20NumPy-111?style=flat-square)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20Cursor%20%C2%B7%20OpenCode%20%C2%B7%20Gemini%20CLI%20%C2%B7%20Pi-111?style=flat-square)

![Six sprite-stacked assets spinning](media/showcase.gif)

## Install

```bash
npx skills add danielwh2/sprite-stacking
```

Installs to the current project. Add `-g` for every project, `-a claude-code` (or `codex`, `cursor`, ...) to pick an agent. Uses the [skills CLI](https://github.com/vercel-labs/skills), Node 22.20 or later.

Or copy `skills/sprite-stacking` into your agent's skills folder:

| Agent | Folder |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| Codex, Cursor, OpenCode, Gemini CLI, Pi | `~/.agents/skills/` |

## Use

Ask your agent:

- "Make a rotatable pixel art car."
- "Sprite stack this 4-view sheet and give me a turntable."
- "Add a fake 3D pixel art tree to my Godot game."

No image generator? The agent draws the views itself in a short Python script.

## How it works

![Sheet to slices to render](media/pipeline.png)

1. **Views:** top, side, front and back, orthographic, one row.
2. **Carve:** a voxel survives only where all four views cover it.
3. **Slices:** the volume is cut into a strip of flat layers, ground first.
4. **Render:** each layer is rotated, squashed for pitch and lifted 1 px.

## Slicer CLI

```bash
python3 skills/sprite-stacking/scripts/views_to_slices.py views.png slices.png \
  --slices 36 --preview check.png --html viewer.html
```

- `--slices N`: layer count. 15-20 chunky, 32-48 detailed.
- `--order reading`: force TOP, SIDE, FRONT, BACK. Default matches views by proportion.
- `--round`: towers, balloons, pots carve round, not square.
- `--side-nose right`: the side view faces right.
- `--colours N`: shared palette size, `0` keeps every colour.
- `--normals path.png`: save a matching 3D normal-map slice strip.
- `--emissive path.png`: save an auto-detected emissive mask strip (headlights, windows, neon).

## Viewer

`--html` writes a standalone page:
- **Modes:** Turntable, **Scene** (Living Diorama with **Neon Street** and **Meadow Island** procedural stacked props, unified Y-sorting, and multi-PNG drop / `+ Add Prop`), Slice scan, Exploded view, and **Play** mode (**Drive** with WASD/arrows + drift across infinite Street/Meadow/Grid worlds, **Wind** sway, **Shatter** & rebuild).
- **Lighting & Weather:** Live **Time of Day** (Day → Sunset → Night with auto-emissive glow and ground light pools), draggable sun (`Shift+drag`) with projected 3D shadows, and **Weather** (**Rain** with pixel streaks, ground ripples, and wavy upside-down wet reflections; **Snow** with real-time snow cap accumulation on upward-facing voxels via `normZ`).
- **Performance:** Vectorized NumPy carving, zero-allocation typed-array software rasterizer, and angle/lighting-keyed prop sprite caching (~0.2–1.5 ms/frame in Chrome).
- **Export:** 16-direction baked PNG sprite sheet export. `skills/sprite-stacking/scripts/viewer.html` also opens on its own and accepts dropped slice strips.

## Requirements

Python 3 with Pillow and NumPy (`pip install pillow numpy`).

## Contributing

```bash
python3 tests/check.py
```

Prints `ok`.

## Prior art

Sprite stacking is a long-standing indie game technique, not invented here. This skill adds the four-view carving and the agent workflow.

## Licence

MIT
````

### 非口播 · README 中文译文（对照用，不是口播）

这是一个 agent skill，能把四张像素视图变成可以转的假三维精灵。作者 Daniel White。MIT 许可；需要 Python 3、Pillow 和 NumPy；可用于 Claude Code、Codex、Cursor、OpenCode、Gemini CLI、Pi。

安装：在当前项目执行 `npx skills add danielwh2/sprite-stacking`。加 `-g` 装到所有项目，加 `-a claude-code`（或 `codex`、`cursor` 等）指定代理。需要 skills CLI，以及 Node 22.20 或更新。也可以把 `skills/sprite-stacking` 拷进代理的 skills 目录：Claude Code 用 `~/.claude/skills/`，其余上述代理用 `~/.agents/skills/`。

用法：对代理说「做一辆可旋转的像素车」「把这张四视图做成叠层并给我转盘」「给 Godot 游戏加一棵假三维像素树」。没有图像生成器时，代理会用一段短 Python 脚本自己画视图。

原理：1. 视图：顶、侧、前、后，正交，排成一行。2. 雕刻：只有四个视图都覆盖到的体素才保留。3. 切片：把体积切成一层层平面条带，地面在先。4. 渲染：每层旋转、按俯仰压扁、再抬高 1 像素。

切片命令与参数、查看器模式、测试命令见上面英文原文，此处不改写成步骤清单。

先前技术：Sprite stacking 是长期存在的独立游戏技法，不是在这里发明的。本技能补上的是四视图雕刻和 agent 工作流。许可：MIT。

## 非口播 · 作者首条公开介绍帖

检索范围：作者 @dwhitedesign，2026-11-19 至 2026-12-05，含仓库名或「sprite stacking / stacked 2D」等表述。时间均为帖子 `created_at` 转亚洲/上海。

第一条公开帖先发了一版（07:54:02），约 38 秒后改成下面这一条（同一对话，带仓库链接）。以改定稿为准。

- 时间：2026-11-21 07:54（亚洲/上海）
- 链接：https://x.com/dwhitedesign/status/2123928042711958000
- 原文：

No Blender, no Three.js, no 3D engine

Just 11 flat pixel strips stacked layer by layer in code, rendered at 60 fps with acoustic audio synthesised from scratch

Built by combining two open-source agent skills (film coming soon + sprite-stacking)

https://github.com/danielwh2/sprite-stacking

（原帖附视频。）

- 译文：没有 Blender，没有 Three.js，没有 3D 引擎。只是 11 条平面像素条在代码里一层层叠起来，60 fps 渲染，声学音效是从头合成的。由两个开源 agent skill 合在一起做成（film 即将发布 + sprite-stacking）。

## 非口播 · 其后一条明确写「已开源」的高互动帖

- 时间：2026-11-23 04:03（亚洲/上海）
- 链接：https://x.com/dwhitedesign/status/2124594744693338273
- 原文（长文以 X 返回的 note_tweet 全文为准）：

still blows my mind there is zero 3D engine in this video

it's literally just 28 flat 2D pixel layers stacked on top of each other, flying through a tiny pixel city with real helicopter physics and night lighting

open sourced the skill so any coding agent can build stuff like this

https://github.com/danielwh2/sprite-stacking

（原帖附视频。）

- 译文：还是觉得不可思议，这段视频里没有任何 3D 引擎。就是 28 层平面二维像素叠在一起，带着真实直升机物理和夜景灯光飞过一座微缩像素城。已经把这个 skill 开源了，好让任何编程代理也能做这类东西。

作者后来还发过灯塔、座舱、拆成 44 张平面图、G63、2007 iPhone、直升机、雪夜纽约追逐、Vice City 港口追逐、B-2 夜航等演示，均链回同一仓库；未做口播听写，也不在此逐条抄成攻略。2026-12-02 22:53（亚洲/上海）另有一条说明向的帖：https://x.com/dwhitedesign/status/2128140619071561750 （「I taught my agent how to make rotatable pixel art…」）。
