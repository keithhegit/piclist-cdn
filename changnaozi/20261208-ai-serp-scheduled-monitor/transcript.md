# 用 AI 定时任务盯 SERP：自有词日报 + 大词周报

> 图文逐字稿（公众号正文校对版，非口播 ASR）
> 平台：微信公众号｜公众号：droidHZ｜作者：赫兹（文末自称「我是赫兹，专注网站出海」）
> 原标题：网站出海分享：让 AI 每天帮我盯 SERP，新站一冒头当天就知道
> 发布时间：2026-11-17 08:25 Asia/Shanghai
> 源链接：https://mp.weixin.qq.com/s/45hzfj2-mIcOSwa9JJeB6A
> 校对说明：curl 直接 HTTP 200 拿到完整页面，从 HTML `#js_content` 抽出全文。图片原位用「[图 N]」标注，图内文字转写放在对应位置（`>` 引用块）。列表在页面里重复渲染了一遍，已去重。只轻校了空格与专名大小写（如「SERP api」「三方api glasser」），作者原有的用词、语气和标点都保留。
> 正文长度：约 1000 字（3 张截图除外）

---

早上好，朋友们！

之前我看关键词排名，都是偶尔人工去搜一下。排名变了反应不及时，常常过了很久才突然发现，自己做的词有个新站已经做上去了。

前段时间看到 joker 老师分享的 serp 监控（下图），现在我换了个做法：用 AI 的定时任务帮我盯 SERP，自己的词每天看，大词每周看。

[图1]（joker 老师分享的 SERP 监控截图，图内文字）
> 这里需要分享的是，我为什么会去监控相关行业，热门词的 SERP 结果。
>
> 这个习惯其实是很早以前养成的，当时 GOOGLE 刚收购 YOUTUBE 不久后，我就发现 SERP 结果中开始慢慢出现 YOUTUBE 的相关内容，那个时候我就开始研究 YOUTUBE 参与 SERP 排名了。
>
> 这也让我意识到，SERP 搜索结果才是 G 真正的动向风向标，他表明了，G 想通过什么来满足“用户的搜索意图”。

排在前面的页面，就是 Google 认为最符合用户搜索意图的内容，所以 SERP 的变化，其实就是 Google 的风向标。

大家平时可能更关注自己做的关键词，最近又有谁新冒了出来，AI Overview 引用了谁，看看冒出来的对手做了什么操作，是不是个机会点，自己可以超过他

我把要盯的词分成两类：

- 自己网站在做的词：每天看，有新站冒上来、自己掉了、AI Overview 变了，当天就能知道
- 大词：暂时排不上，每周看一次，看 Google 的风向，也看看 AI Overview 喜欢引用什么样的页面

## 接入三方的 SERP API

数据这块我用的是三方 API glasser，它可以让 Claude Code 这类 AI 用一个 API key 调 Google 搜索结果、Ahrefs 这些付费数据，按次付费，不用一家家去开订阅，而支持 SEO 相关的 API 也非常多。

在 glasser.ai 注册后，按官网的 Setup 把它接到 Claude Code 上，然后直接用自然语言告诉 AI 要做什么就可以了，定时也是交给 Claude Code 来跑。

## 盯自己做的词

自己的词每天跑一次：

> 每天 9 点，查【你在做的词，用顿号隔开】。列出我的排名、SERP 模块（AI Overview、视频、Reddit）、AI Overview 引用了哪些网站、有没有引用我，以及和昨天相比新进前 10 的网站，每行附来源链接，出一份日报。

日报我会看：自己有没有掉出前 10，有没有新站冒上来，AI Overview 有没有换了引用的网站。第一次运行没有昨天的数据，可以让它先用最近一次的历史 SERP 快照来比。

## 盯大词，看风向

比如我选了 AI 视频和图片方向的大词，prompt 如下，就给我创建好定时任务了：

> 每周一 9 点，查这 5 个大词在 Google 美国站的前 10：ai video generator、image to video、text to video、ai photo editor、ai headshot generator。列出 SERP 模块、AI Overview 引用了哪些网站，以及和上周相比新进和掉出前 10 的网站，每行附来源链接，出一份周报。

[图2]（Claude Code 确认创建定时任务的截图，图内文字）
> 每周一 9 点，查这 5 个大词在 Google 美国站的前 10：ai video generator、image to video、text to video、ai photo editor、ai headshot generator。列出 SERP 模块、AI Overview 引用了哪些网站，以及和上周相比新进和掉出前 10 的网站，每行附来源链接，出一份周报。
>
> 我来搭这份每周一的关键词 SERP 周报。
> Track weekly AI keyword SERP report ····
>
> SERP 周报每周跑一次最多约 $0.02（一个月约 $0.09）。从你的 Glasser 余额扣。同意的话我先跑第一期给你看格式，再设每周一上午 9 点（美国太平洋时间）的定时任务。可以开始吗？

每个词跑出的结果有个详细链接，一个词只花费 $0.002，还是可以花挺久的

[图3]（「AI 视频 / 图片大词周报」截图，图内文字）
> **AI 视频 / 图片大词周报 · 2026-11-15 · Google 美国站（英文、桌面）· 数据经 Glasser**
>
> **AI Overview 引用了谁**
>
> `ai video generator` AI Overview ✅
> 引用：invideo、OpenArt、VEED、Runway、Canva、Kling、Higgsfield、Picsart、The Manila Times、YouTube
> 来源：https://app.glasser.ai/runs/59aa1997-143a-43b1-9d4a-88ceeccdf00e
>
> `image to video` AI Overview ✅
> 引用：Magic Hour、Viggle、HeyGen、Canva、Adobe、YouTube
> 来源：https://app.glasser.ai/runs/101f97b6-ee78-465e-9812-088e96e9f13d
>
> `text to video` AI Overview ✅
> 引用：HeyGen、VEED、Renderforest、Google Gemini、Magic Hour、YouTube
> 来源：https://app.glasser.ai/runs/29576425-090d-4e4d-a502-e47eb0cf0001
>
> `ai photo editor` AI Overview ✅
> 引用：Adobe、Canva、Picsart、Pixlr、DeepAI、PicEditor AI
> 来源：https://app.glasser.ai/runs/94e09ec3-3d28-4636-b55d-6a5943afdf7d
>
> `ai headshot generator` AI Overview ✅
> 引用：Canva、Higgsfield、HeadshotPro、Adobe、Aragon、NoteGPT、Reddit
> 来源：https://app.glasser.ai/runs/932088d8-ad67-4d45-9bce-b0c974bd858c
>
> **被引用最多的网站**
> Canva 4 个词 ｜ Adobe 3 ｜ YouTube 视频 3 ｜ HeyGen · Magic Hour · Higgsfield · VEED · Picsart 各 2 ｜ Reddit 1
>
> **SERP 模块**
> AI Overview 5/5 · 视频 1/5（ai video generator 第 9 是 YouTube 视频）· Reddit 1/5（ai headshot generator 的 AI Overview 引用了 r/b2bmarketing）

不过我发现现在风向标暂时还看不太出来，变化不大，需要接下来持续观察，可能才会有一些发现。

## 最后

大家如果有关注的方向或者搜索词，定期看看对应的搜索结果，感觉是个不错的方式，尤其是那种变化的数据。想要用 serp api 可以试试 glasser，注册送 $1 credit：https://link.glasser.ai/hezhiyan7

大家也可以对比下其他的 api：goanyapi、dataforseo、aisaone

我是赫兹，专注网站出海，持续分享网站出海内容。新朋友可以看看之前的文章合集；想系统学习，也推荐关注哥飞老师（公众号卡片：哥飞，gefei7），我很多方法是向他学习的。免费公众号就可以学习到很多，我也有一个 82 折社群优惠码，有需要的朋友自取：https://new.web.cafe/r/GHJR65

（文末合集链接卡片：网站出海每日分享 / 网站出海深度总结）
