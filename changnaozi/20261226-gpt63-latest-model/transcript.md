# GPT-6.3 Astra 官方用法：迁移与提示词最佳实践 - OpenAI 文档

> 元信息
> - 平台：OpenAI API 文档
> - 原标题：Using GPT-6.3
> - 源链接：https://developers.openai.com/api/docs/guides/latest-model
> - 核对时间：2026-12-26（北京时间）
> - 本稿性质：按页面章节顺序整理的中文对照稿，覆盖全文各节。不是英文原文的逐字转载。页面里给出的 Codex 系统提示词摘录保留英文原文。

## 页面结构

页面标题是 Using GPT-6.3。顶部可在 GPT-6.3、GPT-6.2、GPT-6 & GPT-6.1 和更早模型之间切换。本次抓取到的是 GPT-6.3 这一档。正文依次是：模型定位和规格、What’s new、Migrating from GPT-6.2 Astra、Prompting best practices。提示词一节下面有五个小节：Independent judgment、Task completion、Progress updates、Writing for others、Code-driven animation。

## 开篇与规格

GPT-6.3 Astra 被定位为编程、视觉设计和专业工作的旗舰模型，目标是用更少的来回沟通解决更难的问题。

- Context window：1.05M tokens
- Max output：128K tokens
- Input price：$8 / 1M tokens
- Output price：$40 / 1M tokens

## What’s new

发布 GPT-6.3 Astra 时，API 新增三项能力。

1. Persistent reasoning。持久模式让 Astra 在单个任务上获得比平常更多的工作时间，即使推理强度已经是 `max`。它因此可以质疑自己的假设，并用每次尝试中得到的信息改进下一次。Astra 最长可以工作 24 小时，用于编程、科学、游戏等领域的难题。
2. Audio understanding。Astra 现在能直接理解音频，不再需要先转写成文字。原生音频理解可以捕捉说话人口气的变化和背景声音，这些内容很难靠转写文本保留下来。
3. Video understanding。视频理解让 Astra 读取视频文件。它会主动以不同帧率检查视频的不同部分。为了让分析更快、成本更低，API 会把视频帧一起编码，以减少总 token 用量。

## Migrating from GPT-6.2 Astra

在 Codex 中，用 OpenAI Docs skill 迁移项目，指令是：

```
$openai-docs migrate this project to gpt-6.3-astra
```

在 Responses API 或 Agents API 中，把模型从 `gpt-6.2-astra` 改为 `gpt-6.3-astra`。其他 API 设置、工具和推理强度大多可以保持不变。GPT-6.3 Astra 不支持 Pro mode 或 Ultrafast mode。

- Pro mode。如果在 `reasoning` 对象中把 `mode` 设为 `"pro"`，删除 `mode`。Responses API 默认使用 standard mode。
- Responses API 中的 Ultrafast mode。把 `service_tier` 从 `"ultrafast"` 改为 `"fast"` 以使用 Fast mode，或者省略该项，使用项目的默认 service tier。
- Agents API 中的 Ultrafast mode。如果已保存的 agent 或 session 使用 `"ultrafast"`，要在更改模型的同一次请求中更改 tier。省略 tier 会保留 `"ultrafast"`，更新会失败。
  - 对已保存的 agent，在设置 `model` 的同时把 `service_tier` 设为 `"fast"` 或 `"auto"`。这项更改只作用于新 session。
  - 对已有 session，在设置 `agent.model` 的同时把 `agent.service_tier` 设为 `"fast"` 或 `null`。用 `null` 恢复自动选择 tier。

文档同时建议，用应用里稳健的 evals，在一组有代表性的输入上测试新模型。

## Prompting best practices

从现有 prompt 开始。把关于 formatting、coding style 和 frontend design 的宽泛指令逐条尝试移除。例如，如果应用需要一行状态更新，就移除“总是包含摘要和下一步”的指令。保留应用所依赖的 conventions、design requirements 和 output formats。

每一次改动，都用相同的任务、以及生产环境使用的 reasoning settings 做比较。如果需要调整某一种行为，可以把下面这些 Codex system prompt 摘录当作起点。

### Independent judgment

用户的建议可能引入新信息，也可能忽略重要内容。给模型留出重新考虑其建议的余地，并允许它挑战与现有证据冲突的假设。

```
When the user challenges your work, evaluate the feedback on its merits. If your reasoning still holds, defend it. If you’re unsure, investigate further. If you were wrong, acknowledge the specific mistake and correct it.
```

### Task completion

对于无人监督运行的任务，定义如何验证结果，并给模型留出尝试不同方法的余地。如果要替换成另一种结果，让它先询问用户。如果阻碍只影响任务的一部分，让模型完成其余部分，并说明哪些没能完成以及原因。

```
If your chosen approach creates an obstacle causing you to stop or pause work, change your approach within the task scope and continue unless the user's instructions, an applicable policy, or a genuine technical dependency independently requires that condition.
```

### Progress updates

如果应用会显示进度更新，告诉模型多久发送一次、报告什么。例如，让它先概述计划，并在用户仍能介入时标出关键发现或方向变化。如果模型等待期间没有变化，可以跳过例行更新。

```
During ongoing work, aim to send a brief commentary update roughly every 60 seconds. Send the update at a natural time after the step you are working on. Then carry on with the task.
```

### Writing for others

当应用把内部笔记变成一条消息时，在请求中写明目标受众和用途。例如，写一封关于故障的客户邮件时，让模型说明哪些功能受影响、何时会有更新，并不要把内部排查笔记放进邮件。

```
Distinguish between context that helps you write and information that belongs in the communication. Leave out irrelevant background, internal deliberations, and information the user would not reasonably intend to share with this audience.
```

### Code-driven animation

描述动画应当如何运动。说明 WebGL 和 Blender 这类技术是例子，不是要求。如果模型能够检查渲染出的序列，让它检查帧与帧之间的运动。例如，角色的脚应保持踩实，直到迈出下一步。

```
For code-driven 2D and 3D animations in WebGL, Blender, and similar software, high quality generations combine realistic physics, accurate anatomy, and compositional scenes, avoiding flat 2D warping or morphing of ImageGen-generated images.
```
