# 工作流换血 Magpie Cindy T3 Code 替掉 Grok Bot - 微信

> 一句话：作者「清凉山空竹」在《工作流 2》里把主力从 Grok Bot / Alma / UU远程 换成 Magpie（模型网关地基）+ Cindy（多机伙伴群聊与远程桌面）+ T3 Code（纯开发界面），Orca 留作备胎；核心节奏变成「想清楚 → 派活 → 等收菜」。

## 适合谁

- 多机开发、想把云端 Agent 换成自有算力/文件闭环的人
- 已在用或准备搭 Magpie / Cindy / T3 Code / Orca 的人
- 关心「Grok Bot 被本地多机方案替掉」这一对照叙事的选题/产品研究

## 上手顺序（按作者分工）

1. **先钉 Magpie**：本地模型网关收拢 Key 与订阅；作者示例是 7 渠道、23 模型，「套餐为主、按量兜底」。
2. **用 Cindy 拉多机群聊**：手机端把 Ubuntu / Windows 等机器的「伙伴」拉进同一群；派活、报负载、跨机交文件；卡住时用 Cindy 内置远程桌面（已通 Ubuntu），少开 UU远程。
3. **纯开发切 T3 Code**：清爽三端；运行中途 Steer 纠偏；Side chats；长任务靠 Context handoff / HANDOFF.md 跨天跨模型续接。
4. **Orca 留作备胎**：作者仍称最喜欢其交互直觉；正等测 Orca Bots（邮件/Slack 触发的常驻队友）。

## Magpie 配置口径（文中截图口径）

| 类型 | 渠道 | 模型数（文中） |
|---|---|---|
| 套餐 | Cursor | 4 |
| 套餐 | Grok | 8 |
| 套餐 | Qwen Token Plan | 5 |
| 套餐 | WorkBuddy | 2 |
| 套餐 | Zed | 1 |
| 按量 | DeepSeek 官方 API | 1 |
| 按量 | Huawei Cloud MaaS | 2 |
| **合计** | **7 渠道** | **23** |

要点：上层换 Claude Code / Codex / T3 Code 等客户端时，模型与额度仍在 Magpie，迁移成本低。

## Cindy 替掉 Grok Bot 的用法

- 动机：Grok Bot 图的是云端电脑随时搜资料、跑定时；Cindy 多机伙伴群聊可复刻效果，且算力与文件留在自有机器。
- 示例：四人群（自己 + 主 Cindy + Ubuntu 伙伴 + Windows 伙伴）；群里问负载。
- 跨机文件：手机写清路径 → Ubuntu 导出 Wine 镜像 `scottyhardy/docker-wine:stable-11.0`（约 4.94GB）→ 交 Windows Downloads → SSH 到目标机换镜像。
- 远控：Cindy 内置远程桌面可接管卡住的伙伴；作者称已打通 Ubuntu（UU远程 Linux 端仍缺，Ubuntu 版内测时间未定——文中口径）。

## T3 Code 亮点（作者体验）

- 界面克制：手机顶栏主要是终端 / Git 分支 / 文件树。
- **Steer**：任务跑着也能插话纠偏。
- **Side chats**：顺手记想法。
- **Context handoff**：同会话跨 Cursor / Grok / DeepSeek / Gemini / GLM 等模型，并用 HANDOFF.md 交接；重启可续进度。

## 新节奏金句

- 「少看、多想、等收菜」：先把需求写明白，再甩给工具，人空出来做别的事，不再盯着 Agent 当监工。

## 新分工一览

| 角色 | 工具 | 状态（文中） |
|---|---|---|
| 模型路由 / 额度 | Magpie | 主力地基 |
| 跨机协作 / 巡检 / 远控 | Cindy | 主力 |
| 纯开发界面 | T3 Code | 主力 |
| 开发直觉型工作台 | Orca | 备胎；待测 Orca Bots |
| 云端搜资料 / 定时 | Grok Bot | 已撤主力 |
| 开发工作台（iOS） | Alma | 暂停（作者称产品好但未习惯） |
| 独立远控客户端 | 网易 UU远程 | 越开越少 |

## 坑与注意

- 这是**个人工作流复盘**，不是官方产品文档；渠道/模型数、Cindy Ubuntu 远控、Orca Bots 等以作者 2026-11-22 口径为准，实测前勿当 SLA。
- Alma：作者明确「alma很好，只是我还没用习惯」——不是全面否定。
- UU远程：高帧与远程开机仍被认可；减量是因为 Cindy 内置远控够用 + Linux 缺口被 Cindy 补上。
- 上一篇（约 2026-10-19）组合是 UU远程 / Orca / Magpie / Grok Bot，读本篇时可对照「一个月洗牌」。

## 章节导航

1. Magpie 地基与 7×23 混编
2. Cindy 群聊替 Grok Bot + 跨机交文件
3. Cindy 远控减 UU远程用量 + Ubuntu
4. Alma 暂退 → T3 Code（Steer / HANDOFF）
5. Orca 备胎与「少看多想等收菜」
6. 新分工 + 预告 Orca Bots 专篇

## 源信息

- 公众号：AI空有竹意 / 作者署名：清凉山空竹
- 发布：2026-11-22 15:50:56（亚洲/上海）
- 链接：https://mp.weixin.qq.com/s/MAZqJXJCSqPDA_0IX7MsVw
