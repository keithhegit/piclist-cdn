# Sculta + MOV2RIG + MotionBricks：开源游戏3D建模动捕动作三件套 - 抖音

## 一句话定位

58 秒实测向短视频：把游戏 3D 管线拆成 **建模内核（Sculta）→ 视频动捕绑骨（MOV2RIG）→ 实时动作生成（MotionBricks）** 三件开源工具，并点明「账面帧率好看，进动作游戏还得打磨」。

## 上手顺序（建议）

1. **先定缺口，再装工具**：缺「Agent 可脚本化的硬表面/零件建模」→ Sculta；缺「视频 → 角色动画」→ MOV2RIG；缺「实时连续动作 / 场景交互」且有 NVIDIA GPU → MotionBricks。
2. **Sculta 最快试水**：`npx -y sculta-3d`（WASM，~0.8 MB）或按 [agent-setup.md](https://raw.githubusercontent.com/wrong-nebula/sculta/main/docs/agent-setup.md) 装原生二进制 / MCP；先跑 README 的 `eval --strict --out …glb` 冒烟。
3. **MOV2RIG 按 Skill 跑**：克隆 [dextune/mov2rig](https://github.com/dextune/mov2rig)，在**仓库外**建作业目录；准备跳舞/表演视频；Agent 或 CLI 抽骨骼 → 校正 → 重定向；要 FBX/自定义角色时再装 Blender 4.3。
4. **MotionBricks 最后上**（门槛最高）：需要 NVIDIA GPU + TensorRT 运行时；按官方 README 用 Git LFS + `uv` 装 demo，先跑 Inbetweener / Scene Preview，再谈进引擎。
5. **引用时分层**：抖音口播/硬字幕是「账号实测口径」；仓库 README / 项目页 / 论文是一手口径。数字（15 ms、530×、2 ms、35 万动作）以仓库或项目页为准。

## 三个技能分册

### 1) Sculta — 极简 Rust 建模内核（给 AI Agent 用的「无头 Blender」替代）

| 项 | 成片说法 | 核实（2026-12-16） |
|---|---|---|
| 仓库 | 屏上 `wrong-nebula/sculta` | ✅ https://github.com/wrong-nebula/sculta |
| 体量 | 1.7 MB 纯 Rust | ✅ README：原生约 1.7–1.8 MB；WASM 约 0.8–0.99 MB（npm `sculta-3d`） |
| vs Blender | 小 530 倍、免独显 | ✅ 对照表：Headless Blender ~953 MB → Sculta ~1.7 MB（约 530×）；内置零 GPU studio 预览 |
| 速度 | 15 ms 吐模型 / GLB | ✅ README：Cold-Start Eval + GLB Export **15.3 ms**（8-model suite） |
| Token | 省掉七成 | ✅ 表内 Completion Tokens 约 **3.49× fewer**（≈省 71%，口播「七成」是约数） |
| 形态 | — | CLI + WASM + **MCP**（4 tools，schema 预算约 900 o200k tokens）；声明式 `Sculta-Pipe` |
| 许可 | 成片只说「开源/免费」 | ⚠️ README：**GPL-3.0-or-later**（不是 MIT）。商用/闭源嵌入前先读 LICENSE |

**可复制入口**

```bash
# 零安装 WASM
npx -y sculta-3d eval --strict --out flange.glb --render flange.png --draw flange.svg <<'EOF'
# …Sculta-Pipe 脚本…
EOF

# 或原生
git clone https://github.com/wrong-nebula/sculta.git
cargo build --release
```

Agent 完整安装步骤：https://raw.githubusercontent.com/wrong-nebula/sculta/main/docs/agent-setup.md  

**坑**：成片把「免独显」说得很满——适合**几何建模/预览**，不是替代完整 Blender 渲染/绑定生态；许可是 GPL；指标来自作者基准套件，换模型/环境会变。

**适合谁**：要给 Cursor / Claude Code / Codex 等 Agent 接「可脚本、可 MCP」的硬表面建模，又不想拖一整套 `bpy`。

---

### 2) MOV2RIG — 视频 → 动捕 / 绑骨 / 角色动画（Agent-first Skill）

| 项 | 成片说法 | 核实（2026-12-16） |
|---|---|---|
| 仓库 | 屏上 `dextune/mov2rig`、`X@dextune` | ✅ https://github.com/dextune/mov2rig（另有 `sqwu/mov2rig` 同名页，成片/屏上指向 **dextune**） |
| 用法 | 跳舞视频 + 角色描述丢给 Agent，一条龙 | ✅ README/SKILL：agent-first；也可本地 CLI；四人 demo 标明用 **GPT Astra 6.3** |
| 能力 | 动捕、绑骨、3D 建模一条龙；机器人跟着跳 | ✅ 多人跟踪（最多 4）、校正、重定向到机器人或自定义角色；导出 MP4 / 离线 HTML viewer；自定义人形常需 **Blender 4.3** + 蒙皮角色 |
| 许可 | 开源 Skill | ✅ 核心 **MIT**；`scripts/retarget.py`（Blender 适配）**GPL-3.0-or-later**；演示机器人美术另有排除项 |

**可复制入口**

```bash
git clone https://github.com/dextune/mov2rig.git
# 在仓库外建作业目录；依赖见 README Quick start
python -m pip install numpy scipy opencv-python-headless ai-edge-litert moderngl
python -m pip download --only-binary=:all: --no-deps --dest deps mediapipe==0.10.21
```

Skill 描述文件：https://github.com/dextune/mov2rig/blob/main/SKILL.md  

**坑**：成片「一条龙含 3D 建模」偏营销压缩——仓库主线是**运动提取 + 重定向 + 导出**；从零建模角色不是核心卖点。多人交叉、遮挡、脚滑需看 solver 警告；商用前读 `docs/licensing.md`（权重/素材/GPL 适配器）。

**适合谁**：已有表演视频、想快速得到可审片的角色动画，并习惯用 Agent 当导演/质检。

---

### 3) MotionBricks — NVIDIA 实时动作「积木」（SIGGRAPH 2026）

| 项 | 成片说法 | 核实（2026-12-16） |
|---|---|---|
| 仓库 / 论文 | `NVlabs/motionbricks`、SIGGRAPH 2026 | ✅ https://github.com/NVlabs/motionbricks · 项目页 https://nvlabs.github.io/motionbricks/ · arXiv https://arxiv.org/abs/2604.24833 |
| 延迟 / 规模 | 2 ms；35 万动作当积木 | ✅ 项目页：**2 ms latency**、**15000 FPS**、覆盖 **350,000+** motion clips；Smart Primitives 把目标姿态拼成导航/交互 |
| 「零动捕零关键帧」 | 硬字幕 | ⚠️ 指**推理时**用目标姿态/原语驱动，不靠传统逐关键帧手 K；训练数据与样例动作仍来自动作库。勿理解成「完全无数据」 |
| 翻滚 / 挥刀 | 口播示例 | ⚠️ 官方 demo 强调走跑、翻越、低头、坐下等；口播「挥刀」是观感举例，未必等于开箱即有完整战斗状态机 |
| 进游戏还要打磨 | 脚滑、打击感 | ✅ 与官方「应用侧决定目标来源、可组装」一致；成片的谨慎结论可采信 |
| 硬件 | — | ⚠️ Runtime 用 **TensorRT**，需 **NVIDIA GPU**；demo 在 RTX 4090 测过。不是「免独显」那一档 |
| 许可 | 开源 | ⚠️ **代码 Apache 2.0**；**模型**走 NVIDIA Open Model Agreement；样例动作另有 Sample Data 许可 |

**可复制入口**

```bash
# 需 Git LFS + uv；详见仓库 README
git clone https://github.com/NVlabs/motionbricks.git
# 然后按 README 用 uv 同步依赖，跑：
# uv run python -m app.inbetweener_demo
# uv run python -m app.scene_preview   # 名称以仓库当前模块为准
```

**坑**：短视频最容易让人忽略 GPU/TensorRT 门槛；模型许可 ≠ 代码许可；「账面帧率」≠ 玩法手感。

**适合谁**：有 NVIDIA 卡、要在角色/机器人上做**实时连续动作与场景交互原型**的研发或技术美术。

## 能力对照表

| 能力 | Sculta | MOV2RIG | MotionBricks |
|---|---|---|---|
| 主输出 | GLB / 预览图 / SVG 等几何资产 | 骨骼运动、重定向角色、MP4/HTML | 实时运动流、场景 demo |
| 典型输入 | Sculta-Pipe / Agent 指令 | 视频 ± 角色资产/描述 | 目标姿态 / Smart Primitives / 场景 |
| 算力 | CPU 即可（免独显预览） | CPU +（可选）Blender | NVIDIA GPU + TensorRT |
| Agent 友好 | MCP / CLI / Skill 文档 | SKILL.md agent-first | 库 + demo，偏研究/集成 |
| 成片定位 | 建模内核 | 视频动捕绑骨 | 实时动作积木 |

## 可复制提示词 / 屏上金句

成片几乎没有长 Prompt，可直接引用的是屏上仓库与口号：

- `wrong-nebula/sculta` · `dextune/mov2rig` · `NVlabs/motionbricks`
- 「建模·动捕·动作全免费」
- 「比Blender小530倍，纯Rust免独显」
- 「丢一段跳舞视频，动捕绑骨一条龙」
- 「零动捕零关键帧，2毫秒拼出35万动作」
- 「账面帧率杀疯了，但动作游戏打击重量感还得实战打磨」
- 「三选一，你最想先拿哪个塞进自己的项目？」

## 坑（总览）

1. **「三个免费开源 AI」**：更准确是三个**开源 3D/动作工具链**（Sculta/MOV2RIG 偏工程 + Agent；MotionBricks 是神经运动模型）。别按「文生图式 AI 网站」去搜。
2. **许可不一致**：Sculta=GPL；MOV2RIG=MIT+GPL 适配器；MotionBricks=Apache 代码 + NVIDIA 模型协议。入库/商用前分开读。
3. **硬件口径混剪**：Sculta「免独显」与 MotionBricks「要 NVIDIA+TensorRT」同片出现，按工具拆开记。
4. **数字是基准/项目页口径**：15.3 ms、530×、2 ms、15k FPS、35 万 clips——换机器会变；论文/README 优先于口播。
5. **作者身份**：抖音账号显示「白马」；成片角标「妙游社 MYSGAME / 仙可布主编实测」。未在本条内核对「白马」与妙游社的法律关系。

## 适合谁

- 独立游戏 / 技术美术 / Agent 自动化 3D 管线的人，想一次看清「建模 → 动捕 → 实时动作」开源拼图。
- 已在跟 Sculta（Keith 侧已有 workstream / 既有 Notion 攻略）的，本条可当 **MOV2RIG + MotionBricks 补齐** 与三件套对照。

## 章节导航（成片结构）

| 时间 | 段落 |
|---|---|
| 0:00–0:05 | 标题钩子 |
| 0:05–0:17 | 01 Sculta |
| 0:17–0:30 | 02 MOV2RIG |
| 0:30–0:46 | 03 MotionBricks + 谨慎结论 |
| 0:46–0:58 | 04 三选一站队 / 互动 |

## 未完全核对 / 存疑

- 口播「翻滚和挥刀」与官方 demo 动作集的一一对应（项目页多见 vault/sit/走跑等）。
- 硬字幕 OCR「零动捕零K顿」按语义校为「零动捕零关键帧」；若作者另有术语，以原片为准。
- `sqwu/mov2rig` 与 `dextune/mov2rig` 是否镜像/fork：成片屏上写 **dextune/mov2rig**，本条以 dextune 为准。
- 「仙可布」与抖音昵称「白马」、X `@0x_rody` / `@dextune` 的账号归属，仅作屏上署名记录，未做身份串证。
