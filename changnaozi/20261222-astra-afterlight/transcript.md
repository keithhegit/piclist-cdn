# GPT-6.3 Astra 做照片级浏览器游戏 Afterlight - OpenAI

> 抖音逐字稿（硬字幕校对稿）。原稿标题：马特奥：GPT-6.3 Astra 作品《Afterlight》解说 — 抖音逐字稿

## 元信息

| 项 | 内容 |
|---|---|
| 平台 | 抖音 |
| 作者 | 马特奥（`idcmore_ss`） |
| 作品 id | `7721035799461956914` |
| 正式链接 | https://www.douyin.com/video/7721035799461956914 |
| 短链 | https://v.douyin.com/jAudYJX_lho/ |
| 发布时间 | 2026-12-19 23:22:32 Asia/Shanghai（据 share 页 `create_time`） |
| 时长 | 约 180.2 秒（3:00） |
| 分辨率 | 1620×1080 |
| 官方文案 | 见下「作品描述」 |
| 对应官方文章 | [Building a photorealistic browser game with GPT-6.3 Astra](https://developers.openai.com/blog/building-afterlight-with-astra)（OpenAI Developers · Thomas Ricouard · 2026-12-13 · Codex） |
| 可玩演示 | https://afterlight-piscine-des-ormes.openai.chatgpt.site/ |

## 校对说明

- **账号剪辑 vs 源原话**：本片是马特奥对 OpenAI 官方博文的中文解说/二创，画面多次叠官方页 URL 与「来源：OpenAI Developers 博客 · Thomas Ricouard」。技术事实与提示词以官方英文原文为准；本逐字稿记录**抖音成片**口径。
- **ASR**：音轨为口播 + BGM（抖音标「@马特奥创作的原声」）。`faster-whisper` medium / large-v3 对前约 60 秒与部分段落幻觉或漏识严重；后半段 medium 结果与硬字幕大体一致。
- **本稿主源**：成片**硬字幕 / 章节卡 OCR + 关键帧目视校对**，辅以可用 ASR 片段。时间轴按约每 3 秒一帧的抽帧序号估算（`f_001`≈0s），**不是**逐帧时间码，误差约 ±3s。
- **禁止项遵守**：下文不是攻略步骤清单；攻略见 `guide.md` / `article-zh.md`。

## 作品描述（官方文案原文）

GPT 6.3 Astra 作品《Afterlight》 跟 AI 一起打磨，是可以做出很好的作品的。
没有用现成的 3D 游戏引擎，点开一个网页链接，就能在浏览器里走进一座废弃多年的市政泳池：午后斜阳穿过破窗照在积水瓷砖上，反射的光把太阳直射不到的暗墙也映亮了。#openai  #Codex#GPT63Astra #鲁大魔 #AI新星计划

## 硬字幕 / 章节卡校对稿（按成片结构）

### 片头

- 【约 0:00】OpenAI - GPT-6.3 Astra / AI 从零做出的照片级游戏 / 官方开发者博客上发了一篇文章
- 【约 0:03】OpenAI · GPT-6.3 Astra / AI 从零做出的照片级游戏 / 讲怎么用 GPT-6.3 Astra
- 【约 0:06–0:09】画面叠官方页：`developers.openai.com/blog/building-afterlight-with-astra`  
  标题：Building a photorealistic browser game with GPT-6.3 Astra  
  副标题：How I asked GPT-6.3 Astra to implement cinematic lighting techniques in a custom engine.  
  作者：Thomas Ricouard · Dec 13, 2026 · Codex  
  中文叠字：从零做出一个网页游戏；用 GPT-6.3 Astra 做一个照片级网页游戏  
  角标：来源：OpenAI Developers 博客 · Thomas Ricouard

### 第一章 · 这款游戏

- 导航：这款游戏 | 做得多快 | 画面三招 | 怎么配合 | 作者建议
- 一座废弃的游泳馆 · 第一人称 · 傍晚斜阳
- 像真的 · 像戴着执法记录仪逛一圈 · 截图像照片 · 作者想要的感觉
- 实机：`afterlight-piscine-des-ormes.openai.chatgpt.site` · 地上全是碎石 · 墙上有涂鸦 · 瓷砖一片一片地掉  
  角标：来源：Afterlight 实机录屏

### 第二章 · 做得多快

- 做得有多快 · 第一个能走进去的版本
- 硬字幕：28 分钟后就拿到了第一个能走进去的版本（与官方文「28 minutes after my first prompt in Persistent mode」一致；章节卡上另有「20 分钟」装饰数字，以官方 28 分钟与底部字幕为准）
- 叠官方文：不到一小时，Astra 已经在用 4K 分辨率测试泳池场景了

### 第三章 · 画面三招

- 画面为什么这么真？ · 我看下来主要靠三件事

**第一招 · 光：能提前算的，先算好**

- 太阳不动 → 提前算好（墙和地面的反射 · 一次约 41 分钟）
- 跟着你变 → 现场算（水坑里的倒影）
- 水坑里的倒影会跟着你站的位置变
- 实机：按 G 开关反弹光 · 「反弹光 关 · 窗下的墙暗了」· 会在墙和地面之间来回反射好几次  
  角标：来源：Afterlight 实机录屏 · 按 G 开关反弹光

**第二招 · 旧：旧得有道理**

- 每处破损都有原因 · 一个地方怎么变旧
- 老水位线：瓷砖掉得最多 · 瓷砖掉得最多的地方

**第三招 · 多：东西要多**

- 叠官方 follow-up 提示词原文（画面高亮）：`Can we have 100 times as much clutter and rubble?`
- 中文叠字：碎石能不能再多 100 倍？
- （口播/字幕口径）最后场景里放了约 240 万块碎石；太远、小到看不清的干脆不画

### 第四章 · 怎么配合

- 这部分普通人也用得上 · 作者是怎么跟 Astra 配合的
- 一次都没推倒重来 · 第一版是个小车间 → 换成大房间、中间放抽干的泳池 → Astra 接着往下做
- 后来要加第二个泳池：先让 Astra 把要走过的地方一间一间讲一遍，讲清楚了才开始做  
  画面叠提示词：`Walk me through the transition...` / `Don't implement it yet.`  
  中文：一间一间讲给我听……先别动手做
- 修 bug：说清站位，存下视角 · 站哪、朝哪看 · 修好以后按原路线再走一遍
- 湿地板上老是冒出一块一块的方格 · 作者以为是光照算错了 · 其实是地基和地板正好一样高 · 把地基往下挪一点 → 方格没了  
  角标：来源：OpenAI Developers 博客 · Thomas Ricouard

### 第五章 · 作者建议

- 先要一个能玩的版本
- 跟 AI 配合的顺序：
  1. 告诉它这是个什么地方
  2. 你想在里面干什么
  3. 先要一个能玩的版本
  4. 自己去玩，玩出问题再提
- 不只适合做游戏 · 别这样：一口气写满要求 → 这样：先能用，再改 · 让它先给你一个能用的东西

## 可用 ASR 片段（faster-whisper medium，仅作辅证）

> 以下为部分可辨识口播；前约 1 分钟与多处乱码/漏段已省略。专名「Astra」在识别里常被写成 Astro/Astral。

```
[01:00 - 01:11] 就把这些提前算好；存起来算一次大概 41 分钟；水坑里的倒影会跟着你站的位置变；这部分就留到你玩的时候现场算
[01:11 - 01:14] 第二件是旧得有道理；一个地方怎么变旧
[01:30 - 01:47] …最后场景里放 240 万块碎石…离你太远了、小到看不清的碎块就干脆不画…再说说作者是怎么跟 Astra 配合的
[02:00 - 02:16] 做的过程中他一次都没推倒重来；第一版是个小车间；换成一个大房间，中间放一个抽干的泳池；Astra 接着往下赶；后来要加第二个泳池；他先让 Astra 把要走过的地方讲一遍
[02:30 - 02:43] 湿地板上老是冒出一块块的方格；作者以为是光照算错了，查下来是地基和地板一样高，两层叠在一起；画面分不清该显示哪一层；把地基往下挪一点就没了
[02:43 - 02:59] 作者最后的建议很简单：告诉他这是个什么地方；你想在里面（干什么）；先要一个能用的东西；然后自己去玩，玩出问题再提；这个做法不只适合做游戏；想让 AI 帮你做点什么，先别一口气把要求写满；让他先给你一个能用的东西
```

## 画面出现的关键 URL / 提示词（OCR + 目视）

- https://developers.openai.com/blog/building-afterlight-with-astra
- https://afterlight-piscine-des-ormes.openai.chatgpt.site/
- `Can we have 100 times as much clutter and rubble?`
- `Walk me through the transition and what I'd see and hear room by room. ... Don't implement it yet.`
- （完整提示词以 `article-en.md` / `article-zh.md` 为准，勿以抖音裁切画面为唯一依据）
