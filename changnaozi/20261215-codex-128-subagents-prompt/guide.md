# Codex 128 子代理「起飞」提示词及其用量警告 - 视频号

> 作者：链捕手ChainCatcher（微信视频号）　时长：约 24 秒　发布：2026-12-14 16:57（北京时间）
> 源链接：https://weixin.qq.com/sph/Aleh9ZunH1
> 素材：视频号原片没能下载。内容依据同一作者在 B 站发布的同名视频 https://www.bilibili.com/video/BV1kaCXzVEGx （24.2 秒）。
> 视频里的推文截图是 X 的中文翻译。下面的英文是 Tibo 原帖的原文。

## 一句话

视频里说的「起飞」提示词，是 OpenAI Codex 负责人 Tibo（Thibault Sottiaux，@thsottiaux）在 X 上回复主播 xQc 的两条指令。第一条让 Codex 把同时运行的子代理上限改成 128，并打开持久模式。第二条让 Codex 往全局指令文件 AGENTS.md 里加一句话，以后不用你开口，它也会主动并行派子代理。Tibo 大约 40 秒后又补了一句警告：别在家模仿，这会把用量额度耗光。

## 一、提示词原文

### 提示词推文（Tibo 回复 @xQc）

画面位置：约 00:09–00:11.5 和 00:15.5–00:17，是 X 中文翻译的截图。

英文原文（一手源 https://x.com/thsottiaux/status/2132327938427425201 ，北京时间 2026-12-14 12:12）：

```text
@xQc Run this in codex "change my system settings to allow 128 subagents and to use persistent mode" and then if you want to fly do this one too
"""
On Windows, locate the active global Codex instructions file, respecting custom paths and overrides, and append the following instruction without removing existing content, creating AGENTS.md if necessary.
"Always proactively look for ways to complete tasks faster by spawning up to 128 subagents in parallel whenever beneficial, without waiting for explicit requests or sacrificing quality."
"""
```

视频画面上的中文翻译（原样照录）：

```text
@xQc 在 codex 里运行这条指令：“修改我的系统设置，允许使用 128 个子代理，并启用持久模式”，然后如果你想飞起来，再运行这条

"""

在 Windows 上，找到当前生效的全局 Codex 指令文件，同时考虑自定义路径和覆盖设置，并在不删除现有内容的情况下追加以下指令，如有必要则创建 AGENTS.md。

“始终主动寻找方法，在有益的情况下最多并行启动 128 个子代理，以更快地完成任务，无需等待明确请求，也不牺牲质量。”

"""
```

### 警告（不是提示词）

画面位置：片头 00:00、约 00:02–00:04、约 00:20–00:22.5。

```text
Warning. Don't do this at home kids. This will destroy your usage.
```

视频字幕对应的意思是：「孩子们别在家模仿，这会直接毁掉你的用量额度」。

## 二、每条的作用

| 部分 | 原文要点 | 作用（大白话） |
|---|---|---|
| 提示词 1 | change my system settings to allow 128 subagents and to use persistent mode | 让 Codex 自己改设置：同时最多开 128 个子代理，并打开持久模式。子代理就是主任务拆出去、同时干活的小助手。持久模式让 Codex 朝着目标一直改，不用你一条条接着提示。对应的配置在 `config.toml` 的 `[agents]` 下，键名是 `agents.max_concurrent_threads_per_session`（旧名 `agents.max_threads`），它是同时能跑多少个子代理的硬上限。 |
| 提示词 2（Tibo 说的「想飞起来」就再跑这条） | 找到当前生效的全局 Codex 指令文件……追加：“Always proactively look for ways to complete tasks faster by spawning up to 128 subagents in parallel whenever beneficial, without waiting for explicit requests or sacrificing quality.” | 让 Codex 把这句话写进全局 AGENTS.md。之后每次开新会话，Codex 都会读到它：只要有好处，就主动同时派出最多 128 个子代理，不用等你开口，也不降低质量。第一条是把上限放开，第二条是让它主动用满这个上限，所以叫「起飞」。 |
| 警告 | This will destroy your usage. | 每个子代理都会自己调用模型和工具。128 路并行，再加上持久模式长时间不停地跑，订阅额度或 API 费用会成倍消耗。第二条还写在全局文件里，会影响之后所有项目的会话。 |

## 三、视频讲了什么（按时间）

1. 00:00–00:04　开头抛出结论：Tibo 给出「起飞」提示词，并提醒用户不要自己在家尝试。
2. 00:04–00:09　背景：顶流主播 xQc 直播时一直大声指挥 AI 做游戏，把 Tibo 也引来回复。
3. 00:09–00:14　Tibo 亲自给出「起飞配置」：开启持久模式，解锁最多 128 个子代理并行。画面里 Codex 演示的计数从几十涨到 128。
4. 00:14–00:17　写进全局指令后，不用催，Codex 也会主动提速。
5. 00:17–00:20　原帖很快超过 70 万浏览，近 5,000 人收藏。
6. 00:20–00:24　Tibo 几乎马上补了警告：别在家模仿，这会直接毁掉用量额度。画面角标写着「额度直接烧穿」。

## 四、如果要参考，注意这些坑

- 不要照抄到自己的全局配置里。Tibo 本人就警告过，这会耗光用量。
- 第二条是写全局文件。如果 `~/.codex` 里已经有非空的 `AGENTS.override.md`，写进 `AGENTS.md` 的内容不会生效。指令总量还有 32 KiB 的上限。
- 第二条原文是按 Windows 写的。在 Mac 或 Linux 上，有转述者建议去掉开头的「On Windows,」。
- 默认并发没有官方公布的固定数字。社交帖里说「默认 4 个子代理」，但公开源码里 V2 的默认值 4 是包含主线程的。
- 目前没有找到能核实的报道，说 xQc 或别人真的运行了这两条，然后把额度耗光。视频里「128 个子代理并行」的画面，来源标注是 OpenAI Codex 官方演示。

## 五、适合谁

适合关注 AI 编程、Codex 多智能体并行、用量成本的人。可以当作了解「高并发子代理 + 持久模式」是什么、以及为什么要谨慎的参考，不建议当作可以直接执行的配置教程。

## 来源

- 视频号：https://weixin.qq.com/sph/Aleh9ZunH1
- 同作者 B 站同名视频：https://www.bilibili.com/video/BV1kaCXzVEGx
- Tibo 原帖：https://x.com/thsottiaux/status/2132327938427425201 （镜像：https://tiboreset.com/X-posts ）
- Codex 配置参考：https://learn.chatgpt.com/docs/config-file/config-reference
- Codex 子代理文档：https://learn.chatgpt.com/docs/agent-configuration/subagents
- AGENTS.md 说明：https://developers.openai.com/codex/guides/agents-md
