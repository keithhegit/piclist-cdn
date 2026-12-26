# GPT-6.3 Astra 官方用法：迁移与提示词最佳实践 - OpenAI 文档

> 来源：OpenAI API 文档 [Using GPT-6.3](https://developers.openai.com/api/docs/guides/latest-model)
> 原标题：Using GPT-6.3
> 核对时间：2026-12-26 23:40 左右（北京时间）。页面当前默认展示的是 GPT-6.3 这一档，旁边还有 GPT-6.2、GPT-6 & GPT-6.1 和更早模型的切换。
> 说明：这是按原文结构整理的中文离线稿，不是英文全文转载。可复制的 Codex 系统提示词摘录保留英文原文，并附中文意思。

## 一句话

GPT-6.3 Astra 是 OpenAI 面向编程、视觉设计和专业工作的旗舰模型。从 GPT-6.2 Astra 迁过来时，模型名改成 `gpt-6.3-astra`，其余设置大多可以不动，但要去掉 Pro 模式和 Ultrafast。提示词方面，先从现有提示词出发，逐条试着拿掉关于格式、代码风格和前端设计的宽泛指令，再用同一批任务、同一套生产环境推理设置对比效果。

## 规格

- 上下文窗口：1.05M tokens
- 最大输出：128K tokens
- 输入价格：每 100 万 tokens 8 美元
- 输出价格：每 100 万 tokens 40 美元

## 新能力

GPT-6.3 Astra 给 API 带来三项新能力：

1. 持久推理。持久模式让 Astra 在单个任务上工作得比平常更久，即使已经开到 `max` 推理强度也是如此。它会质疑自己的假设，并用每次尝试里学到的东西改进下一次。在编程、科学、游戏等难题上，Astra 最长可以工作 24 小时。
2. 音频理解。Astra 可以直接理解音频，不必先把音频转成文字。原生音频理解能抓住说话人口气变化和背景声音，这些用转写文本很难保留。
3. 视频理解。Astra 可以读取视频文件，并主动按不同帧率检查视频的不同部分。为了让分析更快、更省，API 会把视频帧编码在一起，降低总 token 用量。

## 从 GPT-6.2 Astra 迁移

在 Codex 里，用 OpenAI Docs skill 迁移项目：

```
$openai-docs migrate this project to gpt-6.3-astra
```

在 Responses API 或 Agents API 里，把模型从 `gpt-6.2-astra` 改成 `gpt-6.3-astra`。其他 API 设置、工具和推理强度大多可以保持不变。GPT-6.3 Astra 不支持 Pro 模式，也不支持 Ultrafast 模式。

- Pro 模式：如果 `reasoning` 对象里把 `mode` 设成了 `"pro"`，删掉 `mode`。Responses API 默认使用标准模式。
- Responses API 里的 Ultrafast：把 `service_tier` 从 `"ultrafast"` 改成 `"fast"` 以使用 Fast 模式，或者省略这一项，改用项目的默认服务档。
- Agents API 里的 Ultrafast：如果已保存的 agent 或会话使用 `"ultrafast"`，必须在改模型的同一次请求里改掉服务档。只改模型、不改服务档时，`"ultrafast"` 会保留，更新会失败。
  - 已保存的 agent：在设置 `model` 的同时，把 `service_tier` 设为 `"fast"` 或 `"auto"`。这项改动只影响新会话。
  - 已有会话：在设置 `agent.model` 的同时，把 `agent.service_tier` 设为 `"fast"` 或 `null`。`null` 表示恢复自动选择服务档。

文档建议继续用稳健的评测，在一组有代表性的输入上测试新模型的表现。

## 提示词最佳实践

从现有提示词开始。把关于格式、代码风格和前端设计的宽泛指令一条一条试着去掉。例如，如果应用只需要一行状态更新，就去掉“总是附上摘要和下一步”这类指令。应用真正依赖的约定、设计要求和输出格式要保留。

每次改动都用同一批任务、同一套生产环境推理设置来对比。如果需要微调某一种行为，可以用下面这些 Codex 系统提示词摘录作为起点。

### 独立判断

用户的建议可能带来新信息，也可能漏掉重要之处。要给模型留出重新考虑建议的空间，并允许它质疑与现有证据冲突的假设。

```
When the user challenges your work, evaluate the feedback on its merits. If your reasoning still holds, defend it. If you’re unsure, investigate further. If you were wrong, acknowledge the specific mistake and correct it.
```

中文意思：用户质疑你的工作时，按反馈本身是否成立来判断。如果原来的推理仍然成立，就说明理由。如果拿不准，就继续核查。如果确实错了，就承认具体错在哪里并改正。

### 完成任务

对无人监督运行的任务，要定义怎样验证结果，并给模型留出尝试不同做法的空间。如果它要换成另一种结果，先让它询问用户。如果阻碍只影响任务的一部分，让模型把其余部分做完，并说明哪些没能完成、原因是什么。

```
If your chosen approach creates an obstacle causing you to stop or pause work, change your approach within the task scope and continue unless the user's instructions, an applicable policy, or a genuine technical dependency independently requires that condition.
```

中文意思：如果选定的做法造成阻碍，导致你停下或暂停，就在任务范围内换一种做法并继续，除非用户的指令、适用的策略，或真实的技术依赖本身要求停在那里。

### 进度更新

如果应用会显示进度更新，要告诉模型多久发一次、汇报什么。例如，可以让它先概述计划，并在用户还能介入时标出关键发现或方向变化。如果模型在等待期间没有变化，可以跳过例行更新。

```
During ongoing work, aim to send a brief commentary update roughly every 60 seconds. Send the update at a natural time after the step you are working on. Then carry on with the task.
```

中文意思：持续工作时，大约每 60 秒发一次简短进度说明。在当前步骤之后的自然节点发出，然后继续做任务。

### 替别人写内容

当应用要把内部笔记写成一条对外消息时，请求里要写明受众和用途。例如，给客户写故障邮件时，让模型说明哪些功能受影响、何时会有更新，不要把内部排查笔记写进邮件。

```
Distinguish between context that helps you write and information that belongs in the communication. Leave out irrelevant background, internal deliberations, and information the user would not reasonably intend to share with this audience.
```

中文意思：区分“帮助你写作的上下文”和“应该出现在这条沟通里的信息”。去掉无关背景、内部讨论，以及用户按常理不会想分享给这个受众的信息。

### 用代码做动画

描述动画应该怎样运动。说明 WebGL、Blender 这类技术只是例子，不是必须使用的工具。如果模型能检查渲染出来的序列，就让它检查帧与帧之间的运动。例如，角色的脚在迈出下一步之前应该保持踩实。

```
For code-driven 2D and 3D animations in WebGL, Blender, and similar software, high quality generations combine realistic physics, accurate anatomy, and compositional scenes, avoiding flat 2D warping or morphing of ImageGen-generated images.
```

中文意思：用 WebGL、Blender 等软件以代码驱动的 2D 和 3D 动画，高质量结果要结合真实的物理、准确的形体和有构图的场景，避免把图像生成得到的图片做成平面的扭曲或变形。

## 和 AGENTS.md 更新方法的关系

林锵锵 2026-12-18 的公众号文章让 Codex 阅读本页的“Prompting best practices”，再对照审核 AGENTS.md、`.agents/` 下的技能和仓库里的 OpenAI API 调用。本页对应的官方建议是：逐条试着去掉宽泛的格式、代码风格和前端设计指令，保留应用真正依赖的约定；迁移时去掉 Pro 模式和 Ultrafast。上面三段摘录分别对应独立判断、受阻后继续推进，以及大约每 60 秒一次的进度更新。
