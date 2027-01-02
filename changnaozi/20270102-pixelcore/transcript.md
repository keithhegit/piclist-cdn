# pixelcore：让 Agent 做带光照的像素画 - GitHub

## 仓库原文

本条没有口播逐字稿，因为来源是 GitHub 仓库 [xikhar/pixelcore](https://github.com/xikhar/pixelcore)，不是视频。以下是攻略所依据的仓库英文原文摘录，固定在提交 `d136d71`（2026-12-27），许可证为 MIT。

**介绍**：[`README.md`](https://github.com/xikhar/pixelcore/blob/d136d716ee02b6f2df9df9ccdcaea386108ba0e3/README.md#L3-L6)，第 3–6 行

```text
An Agent Skill for making lit, layered, living pixel art: games, films and seamless loops, stills, posters, UI screens and
animated characters, for any subject and any frame size. You say what you want, in words or with a photo, a painting, a
sketch or a screenshot of your own game. Your agent plans it, builds it on a small WebGL2 engine that comes with the skill,
looks at it, improves it round by round and hands over a page, a PNG, an MP4 or a GIF.
```

**示例**：[`README.md`](https://github.com/xikhar/pixelcore/blob/d136d716ee02b6f2df9df9ccdcaea386108ba0e3/README.md#L16-L17)，第 16–17 行

```text
Each was made by one agent that had the sentence under it and this skill, in one to two hours. All of them move. What carries each
picture, and where it falls short: [`references/gallery.md`](skills/pixelcore/references/gallery.md) §4.
```

**特点**：[`README.md`](https://github.com/xikhar/pixelcore/blob/d136d716ee02b6f2df9df9ccdcaea386108ba0e3/README.md#L21-L25)，第 21–25 行

```text
- **Nothing is a sprite sheet.** Every frame is composed from depth planes, surfaces with a shape, a form and a material, and motion.
- **Light is computed, never painted in.** Sun, lamps, beams, neon, bounce, cast and contact shadow, haze, reflections and bloom act on
  every px, and the lit frame is snapped to a palette chosen for it.
- **It is alive.** One wind moves grass, cloth, smoke and rain; crowds, animals and water react; a loop closes to the byte.
- **It is checked.** The agent looks at the frame after every change, measures it, and says at the end what falls short.
```

**手动安装与升级**：[`README.md`](https://github.com/xikhar/pixelcore/blob/d136d716ee02b6f2df9df9ccdcaea386108ba0e3/README.md#L35-L40)，第 35–40 行

```text
Manual install: copy the folder `skills/pixelcore/` to `~/.claude/skills/pixelcore/` (Claude Code) or to your
agent's skills folder (for example `.agents/skills/pixelcore/`).

Upgrading: install it again the same way, or replace that folder. A project made with an earlier version holds its
own copy of the engine and stays as it is. To give it the new one, follow "Upgrading" in [CHANGELOG.md](CHANGELOG.md):
which folders to copy, what each old call is today, what draws differently. The known limits stand there too.
```

**时间预算**：[`README.md`](https://github.com/xikhar/pixelcore/blob/d136d716ee02b6f2df9df9ccdcaea386108ba0e3/README.md#L60-L61)，第 60–61 行

```text
Without a budget from you it takes its own: about 45 minutes for a still or a UI screen, 90 for a
loop, a film or a small game. More time shows: the pictures above took one to two hours each.
```

**环境要求**：[`README.md`](https://github.com/xikhar/pixelcore/blob/d136d716ee02b6f2df9df9ccdcaea386108ba0e3/README.md#L77-L82)，第 77–82 行

```text
- To view the work: any browser with WebGL2.
- To run the scripts: Node.js 22 or newer (the headless driver uses Node's built-in WebSocket) and Chrome or
  Chromium. They are found automatically; set `CHROME=/path/to/chrome` to override.
- Optional: `ffmpeg` for MP4 and GIF output, found on `PATH` or in the usual install folders (`PX_FFMPEG` overrides;
  without it, `record` writes PNG frames).
- Nothing to install: no npm packages, bundlers or CDNs. `node skills/pixelcore/scripts/selftest.mjs` checks a machine.
```

**适用范围**：[`skills/pixelcore/SKILL.md`](https://github.com/xikhar/pixelcore/blob/d136d716ee02b6f2df9df9ccdcaea386108ba0e3/skills/pixelcore/SKILL.md#L3)，第 3 行

```text
Not for vector, 3D or photoreal art.
```

**许可证与版本**：[`skills/pixelcore/SKILL.md`](https://github.com/xikhar/pixelcore/blob/d136d716ee02b6f2df9df9ccdcaea386108ba0e3/skills/pixelcore/SKILL.md#L4-L6)，第 4–6 行

```text
license: MIT
metadata:
  version: "0.4.0"
```

**画面组成**：[`skills/pixelcore/SKILL.md`](https://github.com/xikhar/pixelcore/blob/d136d716ee02b6f2df9df9ccdcaea386108ba0e3/skills/pixelcore/SKILL.md#L18-L22)，第 18–22 行

```text
A frame is a **stack of planes**. Each plane holds **surfaces**. A surface is three independent choices: a **shape**
(which px), a **form** (which way each px faces, and its place on the surface) and a **material** (what it is made of,
how it answers light). **Light operators** run over the stack and read only bytes, never what a thing is. **Motion
operators** move shapes over time. The lit frame is **snapped to a palette**. Every subject, at every size, from any
input, is a composition of these six families.
```

**规则（节选）**：[`skills/pixelcore/SKILL.md`](https://github.com/xikhar/pixelcore/blob/d136d716ee02b6f2df9df9ccdcaea386108ba0e3/skills/pixelcore/SKILL.md#L38)，第 38 行

```text
1. **One art pixel = one internal pixel**, shown at whole-number scales. Resampling makes unequal px: a blurry upscale.
```

**规则（节选）**：[`skills/pixelcore/SKILL.md`](https://github.com/xikhar/pixelcore/blob/d136d716ee02b6f2df9df9ccdcaea386108ba0e3/skills/pixelcore/SKILL.md#L39)，第 39 行

```text
2. **No sprite sheets, no pre-drawn bitmaps.** A pasted image has its light painted in and no normals or depth: a sticker. References are measured, never used as textures.
```

**规则（节选）**：[`skills/pixelcore/SKILL.md`](https://github.com/xikhar/pixelcore/blob/d136d716ee02b6f2df9df9ccdcaea386108ba0e3/skills/pixelcore/SKILL.md#L40)，第 40 行

```text
3. **Light is computed, never painted.** Albedo is unlit mid-tone material in whole ramp steps. Painted shade is lit twice and ignores every lamp.
```

**规则（节选）**：[`skills/pixelcore/SKILL.md`](https://github.com/xikhar/pixelcore/blob/d136d716ee02b6f2df9df9ccdcaea386108ba0e3/skills/pixelcore/SKILL.md#L45-L47)，第 45–47 行

```text
8. **Emissive accents are few, small and real lights**, each with something to land on; glow comes from bloom, never from a drawn halo.
9. **Motion in whole px, in held steps, from shared causes**, on a fixed 1/60 s tick; loops are pure functions of time and close to the byte: every period divides the loop, and a turning part takes whole frames per step. Sub-px motion shimmers; per-frame noise boils; uneven holds stutter; private sines read as machinery.
10. **Any size, deterministic.** Sizes are fractions of the frame or go through the Scale (`S.px(n)`: n as at a 360 px short side); line weights and the smallest marks stay whole px. Every person, animal and named prop, however incidental, reads by silhouette at 1×: a body plan at its size floor (14 px or more of THIS frame), acting, moving 2 px or more. Give each a row in the page's `boxes()`: without one no check measures it. Seeded rng, never `Math.random`.
```

**拆解输入**：[`skills/pixelcore/SKILL.md`](https://github.com/xikhar/pixelcore/blob/d136d716ee02b6f2df9df9ccdcaea386108ba0e3/skills/pixelcore/SKILL.md#L51-L53)，第 51–53 行

```text
First **take apart what the brief names**: `ref.mjs apart 1` leads from what a thing does to the mechanisms that do it, `apart 2` and
`3` say what makes it good and what went wrong before. Then one pass for any input (`references/translate.md`; what each kind of
input decides: `ref.mjs translate 2`): one row per visible thing, `PLANE | SHAPE | FORM | MATERIAL | LIGHT | MOTION`, and its kit.
```

**规格**：[`skills/pixelcore/SKILL.md`](https://github.com/xikhar/pixelcore/blob/d136d716ee02b6f2df9df9ccdcaea386108ba0e3/skills/pixelcore/SKILL.md#L103-L105)，第 103–105 行

```text
`new-project.mjs` puts it into the project as `DECISIONS.md`. Fill every line with numbers before code: FRAME, OPENING VIEW,
INPUT, HERO, PLANES, SHAPES, FORMS, MATERIALS, LIGHT, MOTION (a still: `none: still`), CALLS (a mover, a glow → its kit; by hand: why),
PALETTE, 3–8 regions to check, what stays out;
```

**交付类型**：[`skills/pixelcore/SKILL.md`](https://github.com/xikhar/pixelcore/blob/d136d716ee02b6f2df9df9ccdcaea386108ba0e3/skills/pixelcore/SKILL.md#L125-L127)，第 125–127 行

```text
`new-project.mjs --kind` copies the kind's page with `DECISIONS.md` and, where the page reads one, a template
`plan.json`: `main.js` runs at once (no `--kind`: a grey demo; `--team sky,town,life`: one folder per builder).
Keep the user's brief file untouched. The kinds: still (poster), loop, film, game (toy), character (sheet), ui.
```

**工作流程**：[`skills/pixelcore/SKILL.md`](https://github.com/xikhar/pixelcore/blob/d136d716ee02b6f2df9df9ccdcaea386108ba0e3/skills/pixelcore/SKILL.md#L135-L142)，第 135–142 行

```text
Decide, block out, light, move, then look. Never polish a frame whose big shapes or light are wrong.

1. **Clock** (`round.mjs --start`). 2. **Decompose** the input and write the **spec** and the **plan** (`plan-check` clean; its `PLAN:` lines are the frame's first faults).
3. **First version**: the kind's page shows the plan lit; masses, value order and key match at 1× (masses are judged on `prelut`).
4. **Test strip** (a scene): that frame in the `albedo`, `normal`, `light` and `occluder` views (`shot.mjs` below). Fix here; every later surface inherits it.
5. **Forms and materials**, biggest region first. 6. **Light, one operator at a time**: key → fill → lamps → cast and contact → air → reflections → bloom → snap.
7. **Motion** (loop, film, game): at least one mover per plane, one wind. 8. **Look rounds** with `regions` until `CAPTURE NOW`.
9. **Capture once, check, `round.mjs --handover`, then honest notes**: its line first, then what was made, the numbers that matter, what falls short and what was not verified.
```

**轮次**：[`skills/pixelcore/SKILL.md`](https://github.com/xikhar/pixelcore/blob/d136d716ee02b6f2df9df9ccdcaea386108ba0e3/skills/pixelcore/SKILL.md#L159-L161)，第 159–161 行

```text
`round.mjs` (2 s) sheets the frame and its views with 4× crops, measures them, ends with ONE block `== NEXT (verdict) ==`. Read
it whole, do it; a warning ending in `[advice]` holds nothing open. Verdicts: `NOT DONE` (it names what is open), then
`CAPTURE NOW` (80 %, earlier for a long capture; time one with `record.mjs … --dry-estimate`) or `OVER BUDGET`.
```

**交付条件**：[`skills/pixelcore/SKILL.md`](https://github.com/xikhar/pixelcore/blob/d136d716ee02b6f2df9df9ccdcaea386108ba0e3/skills/pixelcore/SKILL.md#L162)，第 162 行

```text
**Hand over only through `round.mjs --handover`.** From the capture mark on it answers `HAND OVER: OK`; before it, `REFUSED`, with the minutes unspent and what is open: "it works" and "the checks pass" release nothing.
```

**提前交付**：[`skills/pixelcore/SKILL.md`](https://github.com/xikhar/pixelcore/blob/d136d716ee02b6f2df9df9ccdcaea386108ba0e3/skills/pixelcore/SKILL.md#L162)，第 162 行

```text
To stop early all the same: `--handover --early "why"`.
```

**时间分配**：[`skills/pixelcore/SKILL.md`](https://github.com/xikhar/pixelcore/blob/d136d716ee02b6f2df9df9ccdcaea386108ba0e3/skills/pixelcore/SKILL.md#L163-L164)，第 163–164 行

```text
Shares: the first look, spec and plan by 15 %; a first working version by 35–45 %; look rounds by region, one every 3–8 min, until
80 %; capture, checks and notes in the last 20 % (in minutes: `ref.mjs process 1`).
```

**注意事项**：[`skills/pixelcore/SKILL.md`](https://github.com/xikhar/pixelcore/blob/d136d716ee02b6f2df9df9ccdcaea386108ba0e3/skills/pixelcore/SKILL.md#L212-L218)，第 212–218 行

```text
- Depth z ≥ 0.97 is unlit sky. `env.frame` flattens everything nearer than z 0.18 to one colour: near shapes are lit form at z 0.18–0.28, or ink in 2–3 unlit tones (the `ink*` painters).
- Inside a bake the nearer paint wins whatever the order; `fieldOn` paints OVER what is there (lay it first). A brush's material is sticky: `paintSurface` resets it, your own `pb.brush({ mat })` does not.
- A scene module that builds kits at top level calls `setFrame(w, h)` first; a number you pass is px of YOUR frame.
- 256 palette colours and 63 materials per page: past either it throws when it loads. A colour in `plan.json` is a NUMBER; a light's `color` is linear rgb (`hexToLinear(0x…)`).
- Painted parts and warps change layer px: call `.remove()` on each before a world is rebuilt (a seek, a scene switch).
- fx drawn with `lit: true` vanish in the dark; a mark that must read takes `lit: false`.
- A recording has no UI without `--hud`. A page that hangs: `node $S/scripts/node-run.mjs main.js`.
```
