# 开源 Skill teardown：把机器变成可拆 3D 模拟器 - 微信

## 一句话定位

公众号「人工智能研究Suo」介绍开源 Claude Code skill [elvarofficial/teardown](https://github.com/elvarofficial/teardown)：用大白话让 AI 生成**单文件离线 HTML** 的机械/机器 3D 可拆模拟器（可交互、可自动导览、可录 60fps 视频+程序音效）。原标题写「任意图片变成 3D」，正文实际讲的是**机器/机械原理模拟器**，不是通用图生 3D。

## 上手顺序

1. 环境：Node.js 20+；视频还需 `ffmpeg`，音效还需 Python 3。
2. 安装 skill：`npx skills add elvarofficial/teardown -g -a claude-code`
3. 进安装目录一次性：`npm install && npx playwright install chromium`
4. 先跑官方示例（不必先生成）：  
   `node sims/build.mjs v8-live`（还有 `cessna-live`、`strandbeest-live`）  
   输出在 `teardown-out/dist/*.html`，浏览器离线打开即可。
5. 在 Claude Code 里用大白话提需求，**尽量附真实参照图/图纸**（作者强调：只给形容词容易千篇一律）。
6. 需要成片时再走录制/审片流程（帧截图拼联系表 → AI 按清单检查 → 修到一轮无问题）。

## 能力表（文章 + README 核对）

| 能力 | 说明 |
|---|---|
| 单页离线模拟器 | 一台机器居中运转；面板读数来自真实计算，不是装饰 |
| 子系统「拆」 | 按钮把干活零件拆出/剖开；无人操作时自动导览，鼠标一碰交还控制权 |
| 示例机 | README：机械蜂/蝎/章鱼动图；可 build 的有 V8、Cessna、Strandbeest 等 |
| 视频+音效 | 同套代码可录 60fps；程序合成音效（README：`ffmpeg` + Python） |
| 约束写在 SKILL.md | 让 AI 按规则做，减少穿模、数画不一致、千篇一律 |

## 作者提炼的 5 条核心规则（攻略版）

1. **一个输入驱动一切**：如 V8=曲轴转角，起落架=0→1 行程，沙滩兽=风速；姿态、仪表、曲线都从它算，避免数画打架。手算例：起落架小齿轮 32 齿、模数 4 mm → 节圆直径 128 mm，半周长约 201 mm = 齿条行程 → 齿轮刚好转 180°。
2. **数学与 3D 分离**：数学文件只含真实尺寸/单位，不碰 three.js；渲染与面板只读数学结果。
3. **渲染函数要「纯」**：`render(t)` 从零画第 t 秒；禁止随机数、系统时间、帧间残留状态 → 任意时刻可复现同一帧（交互页/视频/音效对齐）。
4. **AI 审片靠静帧联系表**：每节拍截图拼 sheet，对照清单查穿模、数字、标签遮挡；整轮无问题才算完。
5. **别凭空想象**：给真实参照图，比堆形容词靠谱——对所有「让 AI 做东西」都成立。

## 可复制命令 / 提问句

```bash
npx skills add elvarofficial/teardown -g -a claude-code
npm install && npx playwright install chromium
node sims/build.mjs v8-live
```

README 提问例：

- Build me a simulator of a 4-stroke motorcycle engine I can take apart.
- How does a mechanical watch keep time? Show me as a simulator.
- Make a teardown of a hydraulic excavator arm and record a 20-second video of it.

## 坑与边界

- **标题 vs 正文**：原标题「任意图片→3D 可交互网页」偏营销；项目自述是 *any machine → 3D simulator you can take apart*。选题时不要写成通用「图生 3D」。
- **Star 时效**：文中写 3.6k Star / 536 Fork（约 2026-11-20）；本机 2026-12-05 查 API 为约 **4681 star / 690 fork**，MIT。勿照抄文中旧数字当现状。
- **依赖**：Claude Code + Node；文章称也可在在线 Claude 用该 skill——以官方安装说明为准，本地 Node 路径最稳。
- **早期项目**：作者/转述都强调还早；做得准要靠参照资料，人提需求、AI 当制作团队。
- **文末视频卡**：HTML 底部嵌了「启示AI科技」的 Transformer KV Cache 视频卡，与 teardown 正文无关，勿当本条素材。

## 适合谁

- 想用 AI 做**机械原理科普**交互页 / 短视频素材的人
- 学 Claude Code skill、重视「约束+审片环」工作流的人
- 需要可拆、可导览、可读真实仪表的教学演示

## 元信息

- 平台：微信公众号
- 账号：人工智能研究Suo
- 作者署名：Powers415
- 原标题：3.6k Star！这个开源skills，让 AI 把任意图片变成 3D 可交互网页！
- 发布时间：2026-11-20 11:50 Asia/Shanghai（`create_time` 1795146600）
- 源链接：https://mp.weixin.qq.com/s/6-gKcSrY6REDOkYCpmhn_w
- 项目：https://github.com/elvarofficial/teardown
- 抓取：WebFetch + curl 均 200，正文完整；图文逐字稿=公众号正文（非口播 ASR）
