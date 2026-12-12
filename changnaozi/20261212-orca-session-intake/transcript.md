# Orca 多 Bot 项目管理与已有会话收纳 - 公众号

> **原标题**：一个 Bot 管理多个 AI 项目，Orca 实操指南
> **公众号**：NOTE YANG（签名：关注 AI 前沿、科技产品与独立思考，记录真实实践与技术变化。）
> **作者**：页面作者字段为空，以公众号名 NOTE YANG 为准
> **发布时间**：2026-11-23 06:34（北京时间）
> **形式**：公众号图文帖（1 张封面图 + 正文文字），标注“原创”
> **来源**：https://mp.weixin.qq.com/s/yHqlvtQpW75wjmieZPLrJA
> **抓取**：2026-12-12 00:5x（北京时间），curl 直接取回公开页面（HTTP 200），正文取自页面内嵌的原文数据；未登录任何账号。
> **校对说明**：以下为正文原文，逐字保留，只整理了段落空行。封面图上的文字另附在文末，标明为图片文字。

---

一个 Bot 管理多个 AI 项目，Orca 实操指南

同时用 Codex、Claude Code 开发多个项目，最麻烦的是反复切换窗口、检查进度、处理异常。

最近看到一个 Orca 社区案例：通过 Bot 跨 Worktree 管理任务，配合 Regia 面板集中监控多个 Agent。

如何使用？

先理解三个概念：

Orca Bot：调用 Codex、Claude Code 等 Agent，执行任务和定时巡检。

Git Worktree：为同一仓库创建独立工作目录，支持并行开发。

Regia：社区可视化插件，展示 Bot、Worker 和任务状态。

一、创建 Bot

安装最新版 Orca，进入 Bots →「+」，创建 Bot 并选择 Agent。

没有入口，可在 Settings → Bots 开启。

二、设置自动巡检

在 Bot 对话中输入：

「每天上午9点检查项目更新、未完成任务和失败的 CI，整理报告，未经确认不要修改代码。」

Orca 支持自然语言创建定时任务，执行电脑需保持在线。

三、创建 Worktree

为不同任务建立独立 Worktree，让多个 Agent 并行工作，减少代码冲突。

四、安装 Regia

进入 Settings → Plugins，添加社区插件目录：

https://github.com/stablyai/orca-community-plugins.git

搜索 Regia 并安装，即可查看多 Bot 工作状态。

要求 Orca 1.4.259+，插件权限较高，安装前请审查。

五、进阶玩法：Bot Take Over

社区用户展示了在 Worktree 上右键选择「Bot Take Over」，交给指定 Bot 管理。

据作者介绍，可跨项目接管和巡检。具体操作仍待实测。

如果你同时维护多个仓库，希望 AI 自动巡检、执行任务、汇报异常，Orca 值得尝试。

Regia 则让多个 Agent 的工作过程更加直观。

官网：https://orca.dev

---

## 附：封面图文字（图片转录，非正文）

- 左上：NOTE YANG / AI · TECH · IDEAS
- 右上：PRODUCT SPOTLIGHT
- 主标题：一个 BOT 管理多个 AI 项目
- 副标题：Orca · 多 Agent 实操指南
- 中间：Regia 面板截图，显示「regia — your bots, live」、OVERVIEW 5 / QUEUE 0 / FLOWS 6 / OFFICE 17，以及 YOU、Queue、Office、运维、Workspace Cleanup、发版Bot、main、master、Tridog、Pull requests 等节点
- 底部三栏：
  - 跨项目管理：基于 Git Worktree 并行执行任务
  - 自动巡检：定时检查项目进展 汇报异常与结果
  - 状态可视化：用 Regia 集中查看 多个 Bot 和 Worker
