# 网页手绘微城建造 Little City（开源） - 网页

## 一句话定位

Derek Yao 做的免费浏览器沙盒：在小岛上放下几块积木，它们会自己长成手绘风小镇，居民搬进来过日子；源码以 MIT 开源，可在网页直接玩。

## 上手顺序

1. 打开 [littlecity.io](https://littlecity.io)，无需下载、无需账号；手机（iPhone / iPad / Android）也可以玩。
2. 从底部选择积木（房子、塔、灯、拱门、码头、石材、柱、楼梯、磨坊等）点在岛上。没有「从菜单点选成品建筑」这一步，特殊建筑靠相邻和位置长出来：房子挨着高塔会变成礼拜堂（chapel），海边叠四块会变成灯塔。
3. 也可以在菜单里用「grow a town」在新岛上一键生成海港镇、城堡镇或农庄，只看不管也可以。
4. 按 `F` 把镜头降到街道里飞看（婚礼、市集、日常走动都在这里更清楚）。
5. 想捣乱，打开 Mischief（恶作剧）页：闪电、炸弹、袭击、UFO、核弹都可以砸城镇，居民之后会重建。
6. 特殊建筑和事件看官方图鉴：[littlecity.io/guide/](https://littlecity.io/guide/)（2026-12-05 打开时，页面标题写的是 110 项）。
7. 想本地跑源码：仓库是 [github.com/yaoderek/littlecity.io](https://github.com/yaoderek/littlecity.io)（`main` 是代码，`gh-pages` 是线上站点）。需要 Node 22.12 或更新：

```sh
git clone https://github.com/yaoderek/littlecity.io.git
cd littlecity.io
npm install
npm run dev
```

`npm run check` 会跑类型检查、lint 和测试。技术栈是 TypeScript + Three.js。README 写明：镇上没有现成美术文件，线条都是代码画出来的。

## 能力表

| 项 | 说明 | 依据 |
|---|---|---|
| 作者 | Derek Yao（华盛顿大学，学艺术与计算机；个人页写过将去 Stripe 实习） | [yaoderek.github.io](https://yaoderek.github.io/)、[littlecity.io/about](https://littlecity.io/about/) |
| 游玩 | 免费，浏览器即玩，支持电脑和手机，不用账号 | 官网 About |
| 存档 | 自动存在本机浏览器；也可分享链接、存成明信片 | 官网 About |
| 玩法核心 | 放积木 → 组合成特殊建筑 → 居民生活（磨坊主送面粉、渔船出海、晒衣、市集、婚礼）；有季节、雪和黄昏点灯 | 官网 About / 首页 |
| 一键城镇 | grow a town：海港 / 城堡 / 农庄 | 官网 About |
| 破坏与重建 | 核弹、UFO 等在 Mischief 里；炸完居民会再建 | 仓库 README；BrowserGaming 对游戏页的整理还列了闪电、炸弹、袭击 |
| 图鉴数量 | 官网 About 与 README 仍写「80 多项」；2026-12-05 打开 [指南页](https://littlecity.io/guide/) 标题为 110 项，并列出 110 条 `/guide/…` 路径。写稿时以指南页为准，不要照抄「80」当精确数 | 现场打开 |
| 开源 | MIT；作者 Derek Yao，协作者 Nano-AI | 仓库 README |
| 仓库现状 | `yaoderek/littlecity.io` 创建于 2026-11-21 18:22（亚洲/上海）。2026-12-05 从仓库页读到 361 star、101 fork | GitHub 页面 |
| 本地运行 | Node ≥ 22.12；自托管需保留分析 key，并链回 littlecity.io | 仓库 README |
| 多语言 | 站点有中文 About 等语言页，例如 [littlecity.io/zh/about/](https://littlecity.io/zh/about/) | 官网 |
| itch | [yaoderek.itch.io/littlecity](https://yaoderek.itch.io/littlecity)，标明受 Townscaper 启发 | itch 页 |

## 制作过程（作者自述，经二手整理）

作者 X 账号是 [@sprezzyyy](https://x.com/sprezzyyy)。[BrowserGaming](https://browsergaming.com/games/little-city/) 根据他 2026-11-24 / 11-25 的帖和回复整理：用 Claude Fable 5.2 做编排、Opus 5.5 做子任务，灵感来自 Townscaper；先和模型一起把积木原语和互动想清楚，再让 agent 群跑大约 48 小时；全程大约一周、约 60 小时，并提到大约 3000 美元量级的 Fable 用量（也有回复说是 Ultra 套餐额度加两次重置）。本条未逐条打开原帖核对全文，数字以作者原帖为准。

itch 页当前有一行 “No generative AI was used”，和作者 X 上的自述不一致。写选题时以作者自己的发布说明为准，不要把 itch 这行当成「不是 AI 做的」证据。

## 可引用的金句 / 传播点

- 官网把自己比成「自己动手做一个雪球里的小世界」（a snow globe you build yourself）。
- README：放下几块，它们变成一座镇，然后人们搬进来住。
- README：可以炸掉，他们会再建；也可以一键长出一座镇。
- 组合例子（官网用词是 chapel，不要写成 church）：房子挨着高塔 → 礼拜堂；海边叠四块 → 灯塔。

用户本轮粘贴的文案（见逐字稿）里有一句「开源还不到 6 个小时」。这是 2026-11-25 前后的时效说法，不能当成今天的事实。更早一条接近的传播帖是 X 用户 RicoUI（@ricouii）在 11-25 写的：「开源还不到 6 个小时，今天看到的最棒的设计！在网站玩微型手绘城市搭建游戏」，并附了仓库链接。用户这份文案比那条更完整（写了作者名、核弹/UFO、littlecity.io 和 `#vibecoding#`），网上没有检索到逐字相同的已发布帖，按用户提供文案收录。

公开报道里还提到：11-25 另有中文转发强调「作者开源了代码」后，星标才明显起来；11-26 作者把源码归并到大家 star 的 `littlecity.io` 仓库（早期还有 `yaoderek/littlecity`）。细节见 [Stringers 整理](https://stringers.io/en/news/github-yaoderek_littlecity.io.html)，引用时注明是报道而非官网原文。

## 坑

- 写「刚开源不到 6 小时」已经过时（今天是 2026-12-05）。仓库 11-21 就创建了；开源传播高潮大约在 11-25。
- 图鉴数量不要只抄 About/README 的「80+」，现场指南页已是 110。
- 特殊建筑不在建造菜单里，要靠摆放组合「碰到」，否则会觉得内容很少。
- 存档在浏览器本地，换设备或清站点数据会丢，要用分享链接或明信片/文件再备份。
- 自托管不要丢掉 README 要求的回链和分析 key。
- 破坏玩法是沙盒的一部分，不是通关目标；没有要赢的关卡。

## 适合谁

- 想在网页里随手摆一座会自己过日子的手绘小镇的人。
- 想看「线都是代码画的」Three.js 程序化小镇、或想参考 vibe coding 开源案例的人。
- 做短视频选题：可玩、可炸、可一键生成、可开源，钩子清楚；注意把过时的「不到 6 小时」改掉，图鉴数字用指南页。

## 主要链接

- 游玩：https://littlecity.io
- 介绍：https://littlecity.io/about/ · 中文：https://littlecity.io/zh/about/
- 图鉴：https://littlecity.io/guide/
- 源码：https://github.com/yaoderek/littlecity.io
- 作者页：https://yaoderek.github.io/
- itch：https://yaoderek.itch.io/littlecity
