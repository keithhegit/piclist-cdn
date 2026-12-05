# 四视图叠层假三维像素技能 Sprite Stacking（开源） - GitHub

## 一句话定位

Daniel White 做的开源 agent skill：把一张四视图像素稿（顶、侧、前、后）雕成可旋转的「假三维」叠层精灵，可丢进网页 Canvas、Godot、Unity 或 Phaser；仓库没有官方在线游玩站，本地打开自带演示页就能先转一圈。

## 上手顺序

1. 克隆仓库：[github.com/danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)（默认分支 `main`，MIT 许可）。没有 GitHub Releases / tag；也没有官方 GitHub Pages 站点。
2. 想先看效果、先不跑切片脚本：用浏览器直接打开 `skills/sprite-stacking/scripts/viewer.html`。2026-11-28（提交时间 11-29 03:43，亚洲/上海）起，这份独立页面内置了 Retro Coupe 演示条带，也可把做好的切片 PNG 拖进去。
3. 要自己切片：先装 Python 3，以及 `pip install pillow numpy`。在仓库根目录跑 README 里的命令（路径相对仓库根）：

```sh
python3 skills/sprite-stacking/scripts/views_to_slices.py views.png slices.png \
  --slices 36 --preview check.png --html viewer.html
```

切完先看 `check.png`（抽出的四视图、八方向扫视、1:1 可读性检查、爆炸视图），再打开生成的 `viewer.html`。`SKILL.md` 写明：没渲染、没亲眼看过的叠层不要交付。

4. 想让编程代理来画四视图并切片：项目目录执行 `npx skills add danielwh2/sprite-stacking`（要用 [skills CLI](https://github.com/vercel-labs/skills)，Node 22.20 或更新）。加 `-g` 装到所有项目，加 `-a claude-code`（或 `codex`、`cursor` 等）指定代理。也可把 `skills/sprite-stacking` 拷到 Claude Code 的 `~/.claude/skills/`，或 Codex / Cursor / OpenCode / Gemini CLI / Pi 的 `~/.agents/skills/`。然后对代理说例如：「Make a rotatable pixel art car.」没有图像生成器时，文档说代理会用短 Python 脚本自己画四视图。
5. 自检：`python3 tests/check.py`，通过会打印 `ok`。

视图约定（官方默认）：一张一行四格，顺序 TOP、SIDE、FRONT、BACK，白底、正交、比例一致。TOP 正对向下看、车头朝下；SIDE 默认车头朝左（朝右则加 `--side-nose right`）。

## 能力表

| 项 | 说明 | 依据 |
|---|---|---|
| 作者 | Daniel White；GitHub `@danielwh2`（资料名 Daniel），X [@dwhitedesign](https://x.com/dwhitedesign)，个人站 [danielwhite.uk](https://www.danielwhite.uk/)。GitHub 简介写 Design engineer @attio | 仓库 README / GitHub 用户页 / X 资料 |
| 它是什么 | 把四视图像素稿雕成视觉外壳（visual hull）切片条，再按同一角度旋转、压扁俯仰、每层抬 1px 画出可旋转假三维。作者说明：sprite stacking 是已有独立游戏技法，本仓库新增的是四视图雕刻和 agent 工作流 | README「How it works」「Prior art」 |
| 许可 | MIT；LICENSE 写 Copyright (c) 2026 Daniel White | LICENSE |
| 仓库现状 | 创建于 2026-11-20 22:32（亚洲/上海）；首条提交作者时间 22:08（亚洲/上海），说明为 `Initial release: sprite stacking agent skill`，并有 `Co-Authored-By: Claude Opus 5.5`。2026-12-05 约 19:45（亚洲/上海）用已登录 GitHub API 读到 1472 star、122 fork；无 Releases、无 tag；默认分支 `main` 最后一次推送 2026-11-29 03:43（亚洲/上海）。贡献记录：`danielwh2` 21 次、`devin-ai-integration[bot]` 14 次；语言以 HTML 和 Python 为主 | GitHub API / 提交 |
| 切片 CLI | `--slices N`：15–20 偏厚重，32–48 更细；`--order reading` 强制 TOP, SIDE, FRONT, BACK（默认按比例自动配对）；`--round` 圆塔/气球/罐；`--side-nose right`；`--colours N`（`0` 保留全部颜色）；`--normals` / `--emissive` 输出法线与自发光遮罩条。`SKILL.md` 另有 `--bevel`、`--top-nose`、`--shade` 等，以该文件表格为准 | README；细节见 SKILL.md |
| 查看器 | Turntable；Scene（Neon Street / Meadow Island 程序化叠层道具、统一 Y 排序、可拖入多个 PNG）；Slice scan；Exploded；Play（WASD/方向键开车漂移、Wind、Shatter 再重建）；昼夜与可拖太阳（`Shift+drag`）投影阴影；雨雪天气；可导出 16 方向烘烤 PNG。`SKILL.md` 与 11-28 提交还写了一键录 360° WebM，README 正文未写这一条 | README；SKILL.md |
| 关节件 | 开门、掀盖、转轮等用 `scripts/articulate.py` + `rig.json`，并可生成独立的 `rig_viewer.html` | SKILL.md；11-28 提交 |
| 接入引擎 | `references/engines.md` 给了 Canvas 2D、Godot 4、Unity、Phaser 等同一套循环（旋转、squash、每层上抬、最近邻） | SKILL.md / engines.md |
| 官方演示视频 | 作者从仓库上线当晚起，在 X 连续发演示片并链回本仓库。检索到的第一条公开帖是 2026-11-21 07:54（亚洲/上海）：「No Blender, no Three.js, no 3D engine…」https://x.com/dwhitedesign/status/2123928042711958000 。互动更高的一条在 11-23 04:03（亚洲/上海），写明已开源、让编程代理也能做这类东西：https://x.com/dwhitedesign/status/2124594744693338273 。之后还有灯塔、座舱、爆炸拆成 44 张平面图、G63、直升机、雪夜纽约追逐、Vice City 港口追逐、B-2 夜航等演示，链接见「主要链接」。多条帖同时提到另有尚未单独开源的 film 技能负责成片/音效，不能把那些短片全部算成本仓库单独做出来的 | 作者 X 原帖 |

## 可引用的金句 / 传播点

- README：把四张像素视图变成可以转的假三维精灵。
- README：Sprite stacking 是早就有的独立游戏技法，不是这里发明的；本技能补上四视图雕刻和 agent 工作流。
- 作者首发帖（2026-11-21 07:54，亚洲/上海）：「No Blender, no Three.js, no 3D engine / Just 11 flat pixel strips stacked layer by layer in code…」
- 11-23 04:03（亚洲/上海）高互动帖：「open sourced the skill so any coding agent can build stuff like this」。
- 12-02 22:53（亚洲/上海）说明向的帖：「I taught my agent how to make rotatable pixel art… ready to drop into Canvas, Godot, Unity, or Phaser」https://x.com/dwhitedesign/status/2128140619071561750

## 坑

- 没有官方网页版游玩地址。GitHub `homepage` 为空，Pages 接口返回 404。打开本地 `viewer.html` 才是官方快速试法。2026-12-03 有第三方账号在 issue #10 / PR #11 推广 socialistic.ai 在线入口，到 12-05 仍未合并，不要当成官方试用站。
- 这是「四视图视觉外壳 + 二维切片叠起来像 3D」，不是给 Three.js / Unity 三维管线用的网格模型。四个剪影都看不见的空洞（车厢内、拱洞内侧）会被填实；要从侧面能看到透空的悬挑才能留下来，不行就得手工改切片。
- 侧面上伸出墙外的小构件（花箱、门廊、招牌）会沿整面墙雕出一条台沿；文档建议小凸起画平，烟囱下面留一条屋脊。
- 1px 的杆、绳、天线旋转时会闪没，至少画 2px。比底座更细的圆塔/气球不加 `--round` 会雕成方的。
- 四视图方向或比例不对会切歪；SIDE 朝右、非载具被自动 `--top-nose` 翻转，都要按 SKILL.md 改参数。软边、抗锯齿、细内部线旋转后会糊，应重画而不是硬修。
- 物体在画面里不居中，旋转会绕偏。
- 作者 X 上不少炸裂演示还叠了未随本仓库发布的 film 技能（首发帖就写了 film coming soon + sprite-stacking）。写选题时不要暗示「装这一个 skill 就能直接出那些有音效的电影短片」。
- 静态场景要把叠层烘焙成普通精灵：文档举例 200 棵树 × 30 层 = 每帧 6000 次绘制。两个物体不要按层交错，按接地点做整体 Y 排序。外轮廓只描一次成品，不要每层描一圈。
- 安装技能 CLI 需要 Node 22.20+；切片脚本需要 Python 3 + Pillow + NumPy。缺一样就会卡住。

## 适合谁

- 想给俯视角载具、道具、树或建筑做「转一圈不用手绘每一角度」的像素假三维的人。
- 在用 Claude Code / Codex / Cursor 等代理做游戏或演示，希望把四视图工作流装成 skill 的人。
- 做短视频选题：旋转、拆层、开车、爆炸再重建都好看；但要写清「假三维叠层、不是 3D 引擎」，并注明演示短片常常还用了作者另做的 film 技能。

## 主要链接

- 源码：https://github.com/danielwh2/sprite-stacking
- 技能说明：https://github.com/danielwh2/sprite-stacking/blob/main/skills/sprite-stacking/SKILL.md
- 引擎接入笔记：https://github.com/danielwh2/sprite-stacking/blob/main/skills/sprite-stacking/references/engines.md
- 作者 X：https://x.com/dwhitedesign
- 首发帖（2026-11-21 07:54，亚洲/上海）：https://x.com/dwhitedesign/status/2123928042711958000
- 「已开源，代理也能做」高互动帖（11-23 04:03，亚洲/上海）：https://x.com/dwhitedesign/status/2124594744693338273
- 说明向帖（12-02 22:53，亚洲/上海）：https://x.com/dwhitedesign/status/2128140619071561750
- 个人站：https://www.danielwhite.uk/
