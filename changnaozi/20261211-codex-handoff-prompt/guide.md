# Codex 自我进化与交接提示词溯源 - 抖音

> 标题按核心主题概括，没有照搬原标题。
> 调研时间：2026-12-11（北京时间）。
> 标注约定：【画面原文】= 从成片帧里直接读到的文字；【口播】= 硬字幕原文；【推断】= 调研判断，不是画面文字。

## 元信息

| 项 | 值 |
|---|---|
| 正式链接 | https://www.douyin.com/video/7717272678802234341 |
| 标题 | codex 这么玩 #codex #ai#ai使用技巧 |
| 作者 | 小羊卯足劲 |
| 发布时间 | 2026-12-09 19:59（北京时间） |
| 时长 | 42.37 秒 |
| 标注 | 作品含 AI 生成内容 |
| 逐字稿 | `/workspace/douyin-codex-xiaoyang/transcript.md` |

## 一、视频在讲什么

【口播】视频开头说「这条AI提示词在网上传疯了 / 只用一段提示词就能让Codex自我进化 / 不到12小时阅读量百万 / OpenAI联合创始人Greg直接表了态认可」，接着说「这段prompt每个人都能免费使用 / 你只需把这段话发给Codex / 它会整理你最近30天的会话记录 记忆库和行为习惯 / 识别出你反复手动做的事 / 自动帮你创建技能或自动化流程」。作者说自己试过，结果「工作内容整理得特别详细」，「还帮我优化了图片设计 软件开发和金融交易流程」。结尾是「我把提示词整理好了 / 评论留提示词 / 我发给你 / 在你需要的时候打开Codex / 把这段话发给它试试吧」。

【画面原文】约 0.8–5.8 秒，画面滚动展示一份英文文档，标题是 **HANDOFF DOCUMENT GENERATOR**。它的用途是生成 `HANDOFF.md`，让新对话接着做项目。约 8.2–10 秒出现 Greg Brockman（@gdb）讲 Codex Chronicle 的推文截图。

【推断】**口播内容和画面上的提示词对不上。**
- 口播讲的是「自我进化」：回看最近 30 天的会话记录、记忆库和行为习惯，找出反复手动做的事，再做成技能或自动化。这和 @reach_vb 发布、Greg Brockman 转发的 Codex「self improvement prompt」描述一致（见第三节 B）。
- 画面展示的却是一份「交接文档生成器」，作用是把项目交接给新对话，里面没有 30 天、技能或自动化的内容。
- 所以视频口播推荐的提示词，很可能**不是**画面上这份 HANDOFF 文档。口播里的那份提示词，视频说在评论区留言「评论留提示词」后由作者发给你；未登录看不到评论区的提示词。这一点是根据口播和画面的差异推断的，作者没有明说。

## 二、画面上的英文提示词全文（核对后）

核对方法：对 0.8–5.9 秒逐帧抽取（30fps，共 150 帧），按滚动位移对齐，逐段放大比对。开头标题被橙色大字「一段提示词」盖住，改看蓝色/红色通道，并对照标题向上滚出橙色字区域后的帧（约 n_0011–n_0013），确认标题为 HANDOFF DOCUMENT GENERATOR。Purpose 段第二行被白色描边字幕「让Codex自我进化」盖住，在字幕移开后的帧（约 n_0011、n_0027）读全。中后段有一层半透明的重复文档叠影，以清晰的那一层为准（sel_124、sel_150）。

结果：**全文可读，没有仍然被遮挡或模糊、需要标为无法辨认的字句。** 下面保留画面上的换行。

```text
HANDOFF DOCUMENT GENERATOR

Purpose

When an AI project becomes too large, context windows
grow, token usage increases, and the model begins to forget
important decisions.

This prompt generates a complete HANDOFF.md file that
allows a new AI conversation to continue the project
without needing access to previous chat history.

Compatible with:
- Claude Code
- Codex
- Cursor
- Gemini
- ChatGPT Projects
- Most AI Agent systems

Instructions

I need to continue this project in a new conversation.

Create a file called: HANDOFF.md

The purpose of this file is to allow a completely new AI
instance to continue the project without reading any
previous conversation.

Assume the next AI knows NOTHING.

The handoff must be comprehensive and detailed.

Use the following structure:

PROJECT OVERVIEW
- Project name
- Project purpose
- Business goal
- Current project stage
- Definition of success

CLIENT / USER CONTEXT
- Who the client is
- Target audience
- Industry
- Relevant business context
- Important preferences
- Important constraints

CURRENT STATUS
- Finished tasks
- Approved decisions
- Completed deliverables
- Existing assets

APPROVED DECISIONS
- Design decisions
- Technical decisions
- Product decisions
- Naming decisions
- Branding decisions

DESIGN SYSTEM (IF APPLICABLE)
Typography
- Fonts
- Sizes
- Hierarchy

Colors
- Primary colors
- Secondary colors
- Accent colors

Spacing
- Section spacing
- Layout width

Components
- Buttons
- Cards
- Forms
- Navigation

Photography
- Style
- Mood
- Rules

TECHNICAL ARCHITECTURE
- Platform
- Framework
- CMS
- Hosting
- APIs
- Integrations

FILE STRUCTURE
List important files and directories and explain their
purpose.

KNOWN ISSUES
- Bugs
- Technical limitations
- Missing permissions
- Platform constraints
- Risks

OPEN TASKS
Organize by priority.

NEXT RECOMMENDED ACTIONS
Provide a clear step-by-step plan.

DO NOT DO
List things future AI instances must avoid.

IMPORTANT CONVERSATION INSIGHTS
Summarize key discoveries and rationale.

PROJECT MEMORY SNAPSHOT
Create a concise summary readable in under 2 minutes.

FINAL INSTRUCTION
Write this document as if another AI will continue the
project six months from now with zero access to previous
chats.

Nothing important should be missing.

Save the final output as HANDOFF.md.

Usage:

1. Run this prompt in your current project conversation.
2. Let the AI generate HANDOFF.md.
3. Start a new conversation.
4. Upload or reference HANDOFF.md.
5. Tell the AI:
"Read HANDOFF.md first and continue the project."

Core idea:
Chat history is not project memory.
Documentation is project memory.
```

核对说明：
- 之前浏览器拼接稿说开头两行被叠加字幕挡住。这次用通道分离和后续帧确认：第一行是标题 HANDOFF DOCUMENT GENERATOR，下面依次是 Purpose 和开头段。
- 画面中后段出现的重复「Save the final output as HANDOFF.md.」等文字，是半透明叠影造成的，清晰层里只出现一次。
- 「Save the final output as HANDOFF.md.」后面没有其他句子。

## 三、出处

### A. 画面上的 HANDOFF DOCUMENT GENERATOR：一手出处没找到

检索过的地方和结果（2026-12-11，北京时间）：

| 渠道 | 检索词 | 结果 |
|---|---|---|
| X 全量搜索 | "HANDOFF DOCUMENT GENERATOR" | 0 条 |
| X 全量搜索 | "Chat history is not project memory" | 0 条 |
| X 全量搜索 | "Documentation is project memory" | 0 条 |
| X 全量搜索 | "Assume the next AI knows NOTHING" | 0 条 |
| X 全量搜索 | "Create a file called: HANDOFF.md" / "Create a file called HANDOFF.md" | 0 条 |
| X 全量搜索 | "PROJECT MEMORY SNAPSHOT" / "Read HANDOFF.md first and continue the project" | 没有命中这份提示词 |
| 网页搜索（WebSearch、Bing、DuckDuckGo） | 上述英文原句，以及中文「交接文档 提示词」 | 只找到其他 handoff 提示词或工具，文字不同 |
| GitHub 仓库搜索 | "handoff document generator" | 找到 cc282855/handoff-document-generator（见下） |
| GitHub 代码搜索 | — | 接口要求登录（401），没能检索 |
| Reddit | handoff 相关帖 | 找到的 handoff 提示词文字不同 |

**结论：没有找到 HANDOFF DOCUMENT GENERATOR 这份提示词的原作者、原始链接和发布日期，无法判断它和原帖是否逐句一致。**

**相关但不是同一份文本的线索（不能当作本片出处）：**

GitHub 仓库 [cc282855/handoff-document-generator](https://github.com/cc282855/handoff-document-generator)，作者 cc282855，仓库创建于 2026-06-29 12:08（北京时间）。这是一个 Codex 插件，名叫「交接文档生成器 / Handoff Document Generator」。
- 相同之处：它的 `skills/generate-handoff-document/SKILL.md` 规定的 HANDOFF.md 结构，和画面提示词从 PROJECT OVERVIEW 到 FINAL INSTRUCTION 的 14 个小节、全部条目几乎逐条一致，包括 DESIGN SYSTEM 下的 Typography / Colors / Spacing / Components / Photography 子项。它还规定新任务的第一句是 `Read HANDOFF.md first and continue the project.`
- 不同之处：仓库里没有「HANDOFF DOCUMENT GENERATOR」这个标题，也没有 Purpose、Compatible with、Instructions 开头、Usage、Core idea 这几部分。唯一的文字差异是画面写「under 2 minutes」，仓库写「under two minutes」。仓库和 README 都没有注明来源。
- 【推断】两者很可能出自同一份提示词，或者一方改编了另一方。但仓库创建于 2026-06-29，晚于视频所讲的传播时间，而且仓库没有署名来源，所以不能认定它是一手出处，也不能认定它的作者就是提示词原作者。

其他检索到的 handoff 提示词（例如 dontsleeponai.com 的 AI Handoff Prompt、nativesoil.dev 的 The Handover、Reddit r/GithubCopilot 的 HANDOFF.md 提示词）结构和措辞都不同，与画面文字不一致。

### B. 口播所讲的「Codex 自我进化」提示词（与画面文字不是同一份）

【推断】口播描述的功能和说法，与下面这条提示词吻合：
- 原作者：Vaibhav (VB) Srivastav（@reach_vb），[原帖](https://x.com/reach_vb/status/2058538305872949490)，2026-05-24 21:19（北京时间）。内容是让 Codex 回看最近 30 天的 sessions、Memories 和 Chronicle，找出重复的手工流程，再做成 skill、subagent 或 automation。更早的版本：[2026-05-24 06:35（北京时间）](https://x.com/reach_vb/status/2058315996260102376)。
- Greg Brockman 转发：[self improvement prompt for codex](https://x.com/gdb/status/2058598608224858442)，2026-05-25 01:18（北京时间），约 50 万次展示。@reach_vb 原帖约 90 万次展示。
- 对应关系：口播的「最近30天」「会话记录 记忆库」「反复手动做的事」「创建技能或自动化流程」「Greg直接表了态认可」都能对上。
- 限制：这份提示词的文字**没有出现在视频画面上**，视频也没有点名 @reach_vb。所以只能说口播描述与它相符，不能说视频展示了它。

### C. 视频里的 Chronicle 推文（背景，不是提示词出处）

- 原帖：[Greg Brockman (@gdb)](https://x.com/gdb/status/2046293955009274019)，2026-04-21 02:24（北京时间；原帖时间 2026-04-20 18:24 UTC）。
- 文字："Chronicle is an experimental feature giving Codex the ability to see and have recent memory over what you see, automatically giving it full context on what you're doing. Feels surprisingly magical to use."
- 引用的是 [OpenAI Developers (@OpenAIDevs)](https://x.com/OpenAIDevs/status/2046288243768082699)，2026-04-21 02:01（北京时间），讲 Codex 记忆功能加入 Chronicle。
- 截图文字与原帖一致。它在视频里是背景画面，内容和画面上的 HANDOFF 提示词无关。

## 四、使用方法

以下是画面提示词自带的 Usage【画面原文】：

1. 在当前项目对话里运行这段提示词。
2. 让 AI 生成 HANDOFF.md。
3. 开一个新对话。
4. 上传或引用 HANDOFF.md。
5. 告诉 AI："Read HANDOFF.md first and continue the project."

【口播】视频的用法说的是另一件事：「你只需把这段话发给Codex」，结尾「在你需要的时候打开Codex / 把这段话发给它试试吧」。口播里的「这段话」按上下文指自我进化提示词，不是画面上的交接提示词【推断】。

## 五、Notion 分类

- 类型：视频教程 + AIGC
- 标签：AIGC教程
- Area：学习
- Project：自我提升-课外阅读
- 以上分类已由 Keith 确认。

## 文件

- 逐字稿：`/workspace/douyin-codex-xiaoyang/transcript.md`
- 本攻略：`/workspace/douyin-codex-xiaoyang/guide.md`
- 核对用帧与切片：`/workspace/douyin-codex-xiaoyang/work/final/`
