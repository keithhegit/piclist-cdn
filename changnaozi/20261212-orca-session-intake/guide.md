# Orca 多 Bot 项目管理与已有会话收纳 - 公众号

> 整理时间：2026-12-12（北京时间）
> 来源文章：NOTE YANG《一个 Bot 管理多个 AI 项目，Orca 实操指南》，2026-11-23 06:34（北京时间），https://mp.weixin.qq.com/s/yHqlvtQpW75wjmieZPLrJA
> 原文见同目录 transcript.md。本文分两部分：(A) 公众号里的 Orca 使用经验；(B) 联网调研 Orca 怎样收纳已有的 Codex app / Claude Code / pi / Grok Bot 会话和 agent。
> 调研方式：实时抓取 orca.dev 文档（当前版本）、GitHub stablyai/orca 的 releases / issues / PR / 源码，以及公开网页搜索。没有安装 Orca，没有改动任何机器。

---

## (A) 公众号的 Orca 使用经验总结

### 一句话定位

让一个 **Orca Bot** 当“项目经理”：它调用 Codex、Claude Code 等 agent，在多个 Git Worktree 里并行干活，定时巡检项目，再用社区插件 **Regia** 集中看多个 Bot 和 Worker 的状态。解决的痛点是：同时用 Codex、Claude Code 开发多个项目时，要反复切换窗口、检查进度、处理异常。

### 三个概念

| 概念 | 文章原意 |
|---|---|
| Orca Bot | 调用 Codex、Claude Code 等 Agent，执行任务和定时巡检 |
| Git Worktree | 为同一仓库创建独立工作目录，支持并行开发 |
| Regia | 社区可视化插件，展示 Bot、Worker 和任务状态 |

### 上手顺序（按文章）

1. **创建 Bot**：安装最新版 Orca，进入 Bots →「+」，创建 Bot 并选择 Agent。看不到入口时，到 Settings → Bots 打开。
2. **设置自动巡检**：在 Bot 对话里用自然语言交代，例如：
   ```
   每天上午9点检查项目更新、未完成任务和失败的 CI，整理报告，未经确认不要修改代码。
   ```
   文章说 Orca 支持用自然语言创建定时任务，但**执行任务的电脑要保持在线**。
3. **创建 Worktree**：不同任务放进不同 Worktree，让多个 Agent 并行，减少代码冲突。
4. **安装 Regia**：Settings → Plugins，添加社区插件目录 `https://github.com/stablyai/orca-community-plugins.git`，搜索 Regia 并安装，就能查看多个 Bot 的工作状态。要求 **Orca 1.4.259+**，**插件权限较高，安装前要审查**。
5. **进阶：Bot Take Over**：社区用户展示了在 Worktree 上右键选「Bot Take Over」，交给指定 Bot 管理。文章自己也写了“据作者介绍，可跨项目接管和巡检。具体操作仍待实测。”

### 可直接复用的做法

- 巡检提示词里带上**边界**：“未经确认不要修改代码”。让 Bot 只汇报，不擅自改。
- 先按任务拆 Worktree，再让 Bot 去巡检，而不是让多个 agent 挤在同一个目录里。
- 多 Bot 时用 Regia 这类面板统一看状态，不用逐个窗口点开。

### 坑与注意

- 定时任务依赖执行电脑在线，电脑休眠或关机时不会跑。
- Regia 是社区插件，权限较高，装之前要看权限清单。
- “Bot Take Over”在文章里属于未实测的社区说法。
- 文章很短，没有讲 Bot 用哪个 agent、怎么配权限、怎么处理巡检失败，这些要另外查官方 Bots 文档。

### 核对（2026-12-12）

- Regia 确实在社区插件目录 `stablyai/orca-community-plugins` 里。stablyai/orca 的 issue #63148（2026-12-10）写明“Install the community plugin Regia from the marketplace repo stablyai/orca-community-plugins”，面板里有“What the bots are doing”视图。
- “Bot Take Over”这类接管在 Orca 里确实存在相关讨论，例如 issue #47732 提到“a workspace taken over by a bot”。但文章里那种“右键 Worktree → Bot Take Over”的具体菜单没有逐项核实。

### 适合谁

同时维护多个仓库或项目、已经在用 Codex / Claude Code、希望 AI 自动巡检、执行任务、汇报异常的人。

---

## (B) Orca 怎样收纳已有的 Codex app / Claude Code / pi / Grok Bot 会话

### B0. 先弄清 Orca 的“收纳”是怎么工作的

- Orca 现在的稳定版是 **v1.4.305**，发布于 2026-12-11 18:03（北京时间）。12-06 调研时是 v1.4.291。来源：https://github.com/stablyai/orca/releases
- **Agent Session History** 的机制没变。官方原文：“Orca scans the on-disk session transcripts that supported agent CLIs leave behind… Pick a past session, click Resume, and Orca runs the agent's resume command in a fresh terminal — same cwd, same session ID”。也就是说，它读取各 agent 写在磁盘上的会话文件，Resume 时在原目录新开一个终端，运行该 agent 自己的 resume 命令。它**不会接管**外部正在运行的进程。来源：https://orca.dev/docs/agents/session-history （2026-12-12 抓取）
- 面板在右侧边栏 → **Agents** 标签。范围可切换 Workspace / Project / **All**（本机所有 agent 找到的全部会话）。视图选项里可以单独开关各 agent，列表包括 Claude、Codex、**Pi**、**Grok** 等。可以点 **Refresh Session History** 重新扫描。
- Resume 命令示例（官方）：Claude `claude --resume <id>`；Codex `codex resume <id>`；Pi `pi --session <session_file>`。另有 **Resume in New Chat**（用结构化聊天界面继续）和 **Copy resume command**。
- Resume 只能在**本地 workspace** 执行。远程 workspace 只能浏览，或者复制 resume 命令自己去跑。
- 会话文件位置（官方）：“Codex's `~/.codex/sessions`, Claude's `~/.claude` history … and so on.” 官方文档**没有写** Pi 和 Grok 的目录。下面的 Pi、Grok 路径来自 Orca 源码和各自的官方文档。

### B1. Codex app（桌面应用，不是 CLI）

**结论：能收纳，但有前提。** Codex 桌面 app 建的会话会出现在 Orca 的 Session History 里，也可以 Resume。Resume 需要一个能运行的 `codex` 命令。官方文档没有专门写“导入 Codex app 会话”，这个结论来自共享存储的事实加上多个 GitHub issue 里的用户实测。

| 问题 | 结论 | 依据 |
|---|---|---|
| 会话文件在哪 | 桌面 app 和 CLI 共用 `~/.codex`，会话文件在 `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl`，归档的在 `~/.codex/archived_sessions/`。Windows 是 `%USERPROFILE%\.codex\sessions\` | OpenAI 成员 2026-08-05：“Sessions are shared across CLI, IDE, and Desktop.” https://github.com/openai/codex/issues/12507 ；https://kb.macfor.io/docs/ai-assistants/chatgpt/codex-cli-overlap ；https://caprock.dev/guides/resume-codex-sessions/ （更新于 2026-11-18） |
| 会出现在 Session History 吗 | **会。** 多个 issue 的用户实测都说 Codex Desktop 的会话出现在 Agent Session History 里 | #27385（2026-10-11 提交）：“an existing Codex Desktop conversation appears in Agent Session History”；#50477（2026-11-27）：“A Codex Desktop conversation appears in Agent Session History and can be restored as an Orca native chat”；#62396（2026-12-10 06:02 北京时间）：“a chat started in those apps only shows up in Orca as one row among…” |
| 能 Resume 吗 | **能**，可以用 Resume（终端里跑 `codex resume <id>`）或 Resume in New Chat。前提是有可运行的 `codex` | 同上 #27385、#50477；https://orca.dev/docs/agents/session-history |
| 必须装 Codex CLI 吗 | 官方 Codex 文档的 Setup 仍写“Install Codex per OpenAI's docs”。不过 Orca 源码里有**托管运行时**：Orca 会自己下载一份 Codex（以及 Claude 等）CLI，“for hosts without the user's own; the user's install always wins”，并把它追加到 PATH 末尾，让 CLI 标签页能找到。Chat UI 文档也写：“Agents whose chat runs on a program Orca downloads, such as Claude and Codex, show that download when you expand their row.” 所以**只装了 Codex app、没单独装 CLI 的机器，Resume 有可能由 Orca 自己下载的 Codex 来执行**。这一点没有实测，官方文档也没写。另外，没找到 Orca 会去用 Codex/ChatGPT app 内置 CLI 的证据（源码搜索无命中） | https://orca.dev/docs/agents/codex ；https://orca.dev/docs/agents/native-chat ；源码 `src/main/managed-agent-cli/managed-agent-cli-registry.ts`、`src/main/codex/managed-runtime/codex-managed-runtime.ts`（main 分支，2026-12-12 读取） |
| 反向可见性 | 官方只写了反方向：Codex ≥0.157 默认每个标签页用独立 server，这时“sessions opened from the Codex desktop app or an IDE do not see sessions started in Orca”。关掉 Settings → Agents → Run each Codex terminal on its own server，或设置 `ORCA_CODEX_ISOLATE=0`，就能共用 server。这影响的是桌面 app 能不能看到 Orca 里的会话，不影响 Orca 扫描磁盘文件 | https://orca.dev/docs/agents/codex |

**操作步骤（社区做法 + 官方 Session History 流程）：**

1. 在装有 Codex app 的同一台电脑、同一个用户下打开 Orca。首次启动如果提示导入 `~/.codex`，可以接受。
2. 右侧边栏 → Agents → Agent Session History → 范围选 **All**（或 Project）→ 视图选项里确认 **Codex** 已打开 → 点 Refresh。
3. 找到 Codex app 里的会话，选 **Resume**（终端）或 **Resume in New Chat**（聊天界面）。
4. 也可以用 **Copy log path** 看它对应的 rollout 文件，确认确实来自 `~/.codex/sessions`。

**已知限制：**

- **归档的会话搜不到**：在 Codex Desktop 里归档的会话会移到 `~/.codex/archived_sessions/`，Orca 目前不扫描这个目录（#51144，2026-11-28 北京时间提交，仍 open；修复 PR #51153 截至 2026-12-11 仍未合并）。
- **列表可能不全**：#57983 的评论（2026-12-09）里，一位用户对比发现 Codex Desktop 某项目有 49 个活跃会话，Orca 的 Workspace 范围只显示 19 个，All 范围又能多找到 20 个，剩下 10 个找不到。原因可能是 rollout 里记录的旧 cwd 和项目现在的目录不一致。**看不到时先把范围切到 All。**
- **写入锁**：如果会话还在 Codex/ChatGPT 桌面 app 里打开，终端 Resume 可能提示 “This conversation is open in another app.” 当时的解决办法是在 Codex 里 fork 出会话（#27385）。
- **分页历史导入失败已修复**：Codex Desktop 的分页历史、超过 16 MiB 的记录以前无法用 New Chat 恢复（#27385）。维护者 2026-12-11 17:21（北京时间）关闭该 issue，说明已由 PR #29056 和 #39066 修复。分段历史导入失败的 #53085 由 #54648 修复，2026-12-09 关闭。
- **内容可能过期**：在 Orca 里恢复过的 Codex Desktop 会话，之后又在 Desktop 里继续聊，Orca 里已恢复的聊天可能停在旧内容（#50477，open）。要求“从外部重新载入”的 #60214（2026-12-08）也还 open。
- **Windows**：Codex Desktop 注册的 Core 沙箱只能在 Desktop 内部使用。Orca 维护者建议在 Orca 里用独立安装的 Codex CLI（#39272，2026-11-11 关闭）。

### B2. CC = Claude Code

**结论：官方支持。** 已有的 Claude Code 会话会出现在 Session History，可以 Resume。

- **官方做法**：安装 Claude Code → 在任意终端登录一次 → “Orca picks up `~/.claude` automatically”。首次启动时 Orca 也会提示导入 `~/.claude`。来源：https://orca.dev/docs/agents/claude-code 、https://orca.dev/docs/install （2026-12-12 抓取）
- **会话文件**：`~/.claude/projects/<项目目录编码>/<session-id>.jsonl`。Orca 源码里 Claude 的扫描根目录是 Claude 的 projects 目录。来源：https://code.claude.com/docs/en/sessions
- **Resume**：`claude --resume <id>`。**Resume in New Chat** 要求在原 workspace 里进行。
- **Claude 桌面 app 的 Code 会话**：社区 issue 显示，桌面 app 建的会话（JSONL 里 `"entrypoint": "claude-desktop"`）也写在 `~/.claude/projects`，会出现在 Orca Session History。但报告人称只能用终端方式继续（Resume in Worktree），没有 “Resume in New Chat”。维护者表示没找到专门拦截桌面会话的逻辑，因为报告人没有补充信息，该 issue 于 2026-12-11 19:13（北京时间）关闭。来源：https://github.com/stablyai/orca/issues/46989
- Anthropic 那边：桌面 app 的会话可以被 CLI resume，但反过来，桌面 app 的侧栏通常不显示 CLI 会话。来源：https://github.com/anthropics/claude-code/issues/107611 （2026-11-06）
- **前提**：需要能运行 `claude`。和 Codex 一样，Orca 有托管的 Claude 运行时，用户没装时可能由 Orca 下载的副本执行（未实测）。
- **列表噪音**：#62396（2026-12-10 北京时间）反映，Session History 会把定时任务、`claude -p` 这类运行也列出来，淹没真正的对话。目前只能靠搜索和分组。

### B3. pi（pi coding agent）

**结论：官方支持 Session History 和 Resume，但 Resume 依赖会话文件本身，而且必须装有 `pi`。**

- Pi 在 Supported agents 表里：“Auto-setup, hooks, status, structured chat”。Session History 的 agent 开关里有 **Pi**。来源：https://orca.dev/docs/agents/supported 、https://orca.dev/docs/agents/session-history
- **会话文件**：默认在 `~/.pi/agent/sessions/--<路径>--/<时间戳>_<session-id>.jsonl`，可以用 `--session-dir`、`PI_CODING_AGENT_SESSION_DIR` 或 `sessionDir` 改位置。来源：https://docs.pi.dev/latest/sessions 、https://docs.pi.dev/latest/session-format
- Orca 源码确认扫描 `~/.pi/agent/sessions`（可用 `PI_CODING_AGENT_DIR` 覆盖），同时扫描 WSL 里的对应目录。源码：`src/main/ai-vault/discovery/session-scanner-agent-sources.ts`（2026-12-12 读取）
- **Resume**：运行 `pi --session <session_file>`。“Pi resumes from the on-disk session file reported by its hooks… If that file is missing, Resume is unavailable for that row even when a session id exists.” 来源：https://orca.dev/docs/agents/session-history
- **前提**：`pi` 要在 PATH 里，或者在 Settings → Agents 里填完整路径。Pi **不在** Orca 托管运行时名单里（名单是 claude、codex、opencode、opencode2、cursor、copilot、grok、kimi、omp），所以 pi 需要自己安装。
- **限制**：
  - 如果用 `PI_CODING_AGENT_SESSION_DIR` 改过会话目录，Session History 会同时索引默认目录和自定义目录（#40360）。但结构化聊天打不开来自第二个目录的记录（#40671，2026-11-10，open）。这时用终端 Resume。
  - 导入的 pi 记录会把 thinking 块显示成普通回复文字（#62664，2026-12-10，open）。只影响显示，不影响能否恢复。
  - v1.4.296（2026-12-08 07:26 北京时间）起，Pi 聊天在 Orca 重启或更新后能继续运行。这是 Orca 自己的聊天，和导入外部会话无关。

### B4. Grok Bot（Keith 的助手产品，不是 Grok CLI）

**结论：官方不支持把 Grok Bot 的会话收进 Session History，也没有 Resume 路径。** 社区有一个非官方插件，可以在 Orca 侧栏里直接连云端 Grok Bot、查看完整云端历史。

- Orca 文档和 Session History 里的 “**Grok**” 指的是 **xAI 的 Grok CLI / Grok Build**（Supported agents 表链接到 https://x.ai/cli），**不是 Grok Bot**。来源：https://orca.dev/docs/agents/supported
- Orca 源码里 Grok 的扫描目录是 `~/.grok/sessions`、`~/.grok/agent-host/projects`、`~/.grok/agent-host-daemon/projects`。源码：`session-scanner-roots.ts`、`session-scanner-grok-sources.ts`
- **Grok Build 桌面版**（不是 Grok Bot）的会话以前不显示。#59225（2026-12-07）报告后，PR #61145 加入了对 agent-host 和 agent-host-daemon 的索引，随 **v1.4.302**（2026-12-10 04:08 北京时间）发布。这只涉及 Grok Build，和 Grok Bot 无关。
- **Grok Bot 的会话存在哪**：Grok Bot 桌面客户端在本机保存一份对话副本，macOS 在 `~/Library/Application Support/Grok Bot/sand-client-persistence/*.blob`，Windows 在 `%APPDATA%\Grok Bot\sand-client-persistence\`，Linux 在 `~/.config/Grok Bot/sand-client-persistence/`。这是社区工具的说法，不是官方文档。副本是滚动窗口，大约保留 200 条。来源：https://github.com/alexeygrigorev/grokbot-chat-export 、https://clawmetry.com/docs/runtime/grok-bot/index.md 、https://docs.aiwg.io/pages/providers--grokbot-sessions.html 。Orca 不扫描这些目录（源码搜索 `sand-client-persistence` 无命中）。
- **Orca 的 “Import a bot”**：能自动发现的只有 **OpenClaw、Hermes、OpenBot**，其他应用走 “Another app…” 导出文件夹。导入的是人设、记忆、技能和日程，**chat history 明确列为 “Stays behind”**。来源：https://orca.dev/docs/bots/import ；源码 `src/cli/specs/bot.ts`：“List the bots OpenClaw, Hermes and OpenBot keep on this computer”
- **社区做法（新）**：非官方社区插件 **“Grok Bot (Unofficial)”**（插件 id `woyun520.grok-bot-direct`，v0.7.0，插件页显示更新于 2026-12-11）。仓库建于 2026-12-07 14:34（北京时间）。
  - 作用：在 Orca 右侧栏放一个 Grok Bot 面板（Cmd/Ctrl+Shift+G），通过内置的 `grok-bot-sdk` 直连云端，**拉取包含手机端、网页端的完整云端记录**，可以向上翻页。还带 MCP 工具 `list_grok_bots`、`ask_grok_bot`、`get_grok_bot_history` 等，可以把云端回复“派发给 Orca”执行。
  - 安装：Settings → Plugins，添加社区目录 `https://github.com/stablyai/orca-community-plugins.git`，搜索安装；或 `orca plugin catalog add WoYun520/orca-mira-plugins` 后 `orca plugin install woyun520.grok-bot-direct`。要求 Orca ≥ 1.4.291、Node.js ≥ 20。首次使用要在浏览器里授权登录一次 Grok Bot SDK。
  - 风险：插件页标注 **“Community · unreviewed”**、**“Full access”**（能读文件、联网、运行其他程序）。需要 Keith 自己决定是否安装。本轮没有安装。
  - 它是在 Orca 里**另开一个面板访问** Grok Bot，不是把 Grok Bot 会话变成 Session History 里可 Resume 的 coding agent 会话。
  - 来源：https://github.com/WoYun520/orca-mira-plugins （plugins/grok-bot/README.md）；https://orca.dev/plugins/woyun520/orca-mira-plugins/grok-bot-direct
- 另一个社区插件 DeaglePC/orca-grok-template-importer（2026-12-07）导入的是 Grok 市场里的 bot 模板（指令、记忆、技能），不是会话历史。
- Orca issue 里也出现过 “Grok Bot” 字样，但都不是会话导入：#64343（2026-12-12 00:00 北京时间）请求接收 Grok Bot 的用量和计划草稿；#59837 讨论 grok-bot-cli 的网关；#39945 请求类似 Grok Bot 的界面。

### B5. 四个来源对照

| 来源 | 出现在 Session History | 能 Resume | 前提 | 会话文件 | 性质 |
|---|---|---|---|---|---|
| Codex app | 能（多个 issue 实测；看不到时切到 All） | 能（终端或 New Chat） | 有可运行的 `codex`：自己装的 CLI，或可能是 Orca 托管下载的副本（未实测）。归档的会话不显示 | `~/.codex/sessions/` | 存储共享是 OpenAI 官方说法；Orca 侧属于 issue 实证，文档没专门写 |
| Claude Code | 能 | 能 | 有可运行的 `claude`（或 Orca 托管副本） | `~/.claude/projects/` | 官方支持 |
| pi | 能 | 能，但会话文件必须还在 | 必须自己装 `pi`（没有托管副本） | `~/.pi/agent/sessions/` | 官方支持 |
| Grok Bot | 不能 | 不能 | — | 本机副本在 `…/Grok Bot/sand-client-persistence/`；完整记录在云端 | 官方无路径；社区非官方插件可在侧栏访问云端历史 |

### B6. 相对 2026-12-06 结论的变化

12-06 的结论：Orca 的 Codex 设置和恢复走 CLI（`codex`、`~/.codex`、`codex resume`）；Codex 桌面/IDE 只在反方向有文档（关掉隔离后，Codex app 能看到 Orca 里启动的会话）；社区说法是 Codex/ChatGPT 桌面 app 也写 `~/.codex/sessions`，装了 CLI 后这些会话可能出现在 Session History，但 Resume 仍需要 codex；Grok Bot 不在 Orca 文档里，Orca 的 “Grok” 是 Grok CLI。

本轮（2026-12-12）核对结果：

1. **版本**：稳定版从 v1.4.291 升到 **v1.4.305**（2026-12-11 18:03 北京时间）。
2. **Codex app → 基本结论不变，但证据更扎实**：Session History 文档仍只写“supported agent CLIs leave behind”，没有新增“导入 Codex app”的官方说明。新增的 issue 实证有：#62396（12-10）直接提到在 Claude 和 Codex app 里开始的会话会出现在 Orca 的历史面板；#57983 的评论（12-09）对比了 Codex Desktop 项目和 Orca 历史。**新增限制**：Workspace 范围可能漏掉一部分迁移过目录的会话；归档会话仍不显示。
3. **Codex 分页历史的 New Chat 恢复问题已修复**：#27385 于 12-11 关闭。
4. **“必须装 CLI”需要补充**：Orca 有托管运行时，会为没有自带 CLI 的机器下载 Codex、Claude 等（源码注释：“for hosts without the user's own”）。这在 12-06 之前就已存在，但旧报告没写。它意味着只装 Codex app 的机器也可能 Resume，但没有实测。Pi 不在托管名单里。
5. **Grok**：v1.4.302 新增索引 Grok Build 终端和**桌面版**的 agent-host 记录。这是 Grok Build，不是 Grok Bot。
6. **Grok Bot**：官方仍然没有收纳路径，这一点不变。**新增**：2026-12-07 出现非官方社区插件 “Grok Bot (Unofficial)”，能在 Orca 侧栏直连云端 Grok Bot 并查看完整云端历史。它未经审核，权限为 Full access。
7. Claude Code、pi 的机制与 12-06 一致。

### B7. 没能确认的地方

- 没有在 Keith 的机器上实测，所以“只装 Codex app、不装 CLI 时，Orca 托管的 Codex 能否完成 Resume”没有验证。
- Orca 官方文档没有写 Pi 会话目录，本文用的是 Orca 源码和 Pi 官方文档。
- Grok Bot 本机副本路径来自社区工具说明，不是 Grok Bot 官方文档。
- 公众号里“Bot Take Over”的具体右键菜单没有逐项核实。
