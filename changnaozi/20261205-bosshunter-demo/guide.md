# 智能求职沙盒演示 BossHunter - 网页

## 一句话定位

[升级打怪开源社区](https://github.com/shengjidaguai-china) 的智能求职工作台：本地采集岗位、AI 评分、人工确认后再沟通和跟进。用户给的链接是公开网页沙盒，用匿名示例简历和 6 条模拟 JD 跑关键闭环；不登录招聘平台，也不会真的发消息。

## 上手顺序

1. 打开用户给的演示页：[shengjidaguai-china.github.io/BossHunter/#/demo](https://shengjidaguai-china.github.io/BossHunter/#/demo)。无需账号，也不用上传自己的简历。站点根地址是仓库「Website / GitHub Pages」：https://shengjidaguai-china.github.io/BossHunter/ 。
2. 首页徽章写「2026 外滩黑客松 · 评委演示模式」。示例简历是虚构人物「林小满 · AI 产品工程师」：5 年产品经验、3 个 AI 项目、目标城市上海；标签为 Python、AI Agent、用户研究、0→1 产品；一票否决是「高频出差、纯外包驻场」。点「开始 3 分钟演示」。
3. 第一步「AI 预筛与排序」：文案是「6 个岗位，4 个值得你看。先用硬条件预筛，再结合完整 JD 与简历做深度评分。」可点「查看 2 个被过滤岗位与具体原因」。对想走下去的岗位勾选后，点「进入人工确认」/「人工确认并继续」。页上写明：「只有这里确认后，真实模式才会进入沟通准备」。
4. 第二步「人工确认与招呼语」：演示只更新沙盒状态，「不打开招聘网站，也不会发送招呼语」。漏斗不是「已投递 / 没投递」两格，而是采集 → 评分通过 → 人工确认 → 真实发送。
5. 第三步「跟进与定制简历」：点「模拟收到 HR 消息」，会进入一条模拟对话（「方便发一份更贴近 AI 产品工程的简历吗？」）。演示会依次展示：识别意图（检测到附件简历请求）→ 提取重点（AI Agent、Python、工作流落地）→ 生成草稿（只重排和改写已有事实，不新增经历）→ 等待确认（文件不自动发给 HR）。结束页写：「演示完成：简历仍等待人手动下载和发送」。可点「重新演示」。
6. 若要看真实产品的模块关系，打开同站交互结构图：[…/BossHunter/architecture/](https://shengjidaguai-china.github.io/BossHunter/architecture/)（README 写由 Archify 生成）。
7. 仓库里还有一条产品演示视频：[docs/demo/JD猎手_AI求职_BossHunter_产品功能演示.mp4](https://github.com/shengjidaguai-china/BossHunter/blob/main/docs/demo/JD%E7%8C%8E%E6%89%8B_AI%E6%B1%82%E8%81%8C_BossHunter_%E4%BA%A7%E5%93%81%E5%8A%9F%E8%83%BD%E6%BC%94%E7%A4%BA.mp4)（约 2 分 04 秒，画幅 1624×1080）。2026-12-05 用 ffprobe 看过，只有视频轨，没有音轨。
8. 要跑真实本地版（不是这个网页沙盒）：需要 Python 3.10+、Node.js 22+、最新稳定版 Google Chrome，以及 Anthropic 或 OpenAI 兼容 API。按 [README](https://github.com/shengjidaguai-china/BossHunter) / [docs/QUICKSTART.md](https://github.com/shengjidaguai-china/BossHunter/blob/main/docs/QUICKSTART.md)：

```bash
git clone https://github.com/shengjidaguai-china/BossHunter.git
cd BossHunter
npm --prefix src/bosshunter/web/frontend ci
npm --prefix src/bosshunter/web/frontend run build
pip install -e .
bosshunter web
```

前端 `dist` 不进 git，不先 build 再 `pip install` 会报缺失。本地面板是 `http://127.0.0.1:8686`：在这里上传本人简历、设岗位条件和 AI Key（Key 只留在本地，不要发到 Issue 或聊天）。然后自己开带远程调试的 Chrome，在**同一个**可被控制的窗口登录招聘平台，再执行 `bosshunter ai-status`、`bosshunter connect`、`bosshunter run`。`connect` 只检查连接，不会代为启动 Chrome 或登录。Windows / macOS 另有一键启动器文档。完整流程按官方说明是：采集 → AI 评分 → 人工确认投递清单 → 生成招呼语 → 低频发送 → 监听回复。

## 能力表

| 项 | 说明 | 依据 |
|---|---|---|
| 项目与组织 | 仓库 `shengjidaguai-china/BossHunter`；组织名「升级打怪开源社区」（GitHub 组织，627 名 followers）。README 称本项目为该社区「首批开放共建项目」。项目负责人 [@powerycy](https://github.com/powerycy) | 仓库 README、组织主页（2026-12-05 读取） |
| 公开演示是什么 | 评委/黑客松沙盒：匿名示例数据，不抓取、不登录、不真实发送。页脚写「BossHunter · 评委演示模式 · v2.2」 | 演示页 UI 文案（从线上 JS 包读出） |
| 演示从哪来 | 提交 `e32ef7e`（2026-08-06 12:51:26，亚洲/上海）：`feat: add public hackathon judge demo (#33)`，Co-authored-by powerycy。现行 GitHub Pages 工作流 [pages-architecture.yml](https://github.com/shengjidaguai-china/BossHunter/blob/main/.github/workflows/pages-architecture.yml) 标题是「Publish architecture and preserve demo」，会把演示源**固定检出到这一提交**，用 `VITE_DEMO_ONLY=1`、`VITE_BASE_PATH=/BossHunter/` 构建，再把当前仓库的交互结构图拷进去。也就是说，线上 `#/demo` 不是跟随 `main` 最新前端一起发的 | 该 commit 页；工作流 YAML（2026-12-05） |
| 仓库版本 | README 与 `pyproject.toml` 当前写 **BossHunter v2.4.0**（README 版本摘要日期 2026-09-09）。演示页脚仍是 v2.2，不要和仓库版本混为一谈 | README、pyproject、演示页脚 |
| 仓库现状 | 创建于 2026-05-24 22:40:11（亚洲/上海，源时间 `2026-05-24T14:40:11.000Z`）。2026-12-05 从仓库页读到 1857 star、252 fork、4 watching；默认分支 `main`；GitHub Releases / tag 计数为 0。当天看到的 `main` 最新提交是 2026-12-05 10:26:47（亚洲/上海，源时间 `2026-12-05T02:26:47Z`），说明是更新贡献榜文档 | 仓库 HTML / commits atom |
| 真实产品做什么 | 本地完成多平台岗位采集、关键词预筛 + JD 深度评分、人工确认、按 JD 和简历生成招呼语、保守发送、工作台跟进、识别 HR 简历请求后辅助生成定制简历 | 仓库 README |
| 平台边界 | BOSS 直聘：采集、评分、确认后低频发送、回复监听。智联招聘、前程无忧 51job、猎聘：只读采集、评分和招呼语准备，须在原平台手动投递再回填「已发送」。各平台严格串行采集；遇到验证码、频率限制、登录墙或未知页面结构会停止，不尝试绕过 | README、docs/FAQ.md |
| 运行方式 | 默认本地运行；用 Chrome DevTools Protocol 连已登录的浏览器，从而不保存招聘平台账号密码。AI 支持官方 Anthropic、Anthropic Messages 兼容接口、OpenAI Chat Completions 兼容接口（FAQ 举例 DeepSeek、豆包可在本地面板配 Base URL / Key / 模型名） | README、FAQ、QUICKSTART |
| 简历格式 | `.md`、`.docx`、带文字层的 `.pdf`；加密、损坏、扫描件或无文字层 PDF 不行；旧版二进制 `.doc` 暂不支持 | FAQ |
| 许可 | [PolyForm Noncommercial License 1.0.0](https://github.com/shengjidaguai-china/BossHunter/blob/main/LICENSE)。允许符合该许可证定义的非商业用途及为此修改、分发；商业使用需另行书面授权。仓库描述和 README 明确写：这是 **source-available（源码可用）的非商业许可软件**，不是 OSI 定义下的开源软件。GitHub 对许可证的 SPDX 显示为 `NOASSERTION` / Other | README、LICENSE、仓库 About |
| 治理红线 | 不接受绕过平台安全机制、规避检测或提高默认发送频率的 PR；不接受绕过人工确认，或收集、上传、外发用户隐私数据的 PR | README「参与项目」 |

## 演示里的 6 条模拟岗位（全部为虚构）

演示页写「安全沙盒：全部人物、公司、岗位与结果均为匿名模拟数据」。下列分数和评语来自线上演示 JS 包，不是真实招聘结果。

| 公司（示例） | 岗位 | 城市 / 薪资 | 演示评分 | 状态 | 要点 |
|---|---|---|---|---|---|
| 星河协作 | AI 产品工程师 | 上海 / 28–40K | 预筛 92，深度 93 | recommended | 与示例简历的 AI Agent / Python / 产品落地高度重合；风险是岗位偏工程，需补线上稳定性经验 |
| 北斗数据 | 大模型应用产品经理 | 上海 / 25–35K | 88 / 89 | recommended | 产品与技术理解匹配；缺明确售前经历，但演示评语说不是硬性条件 |
| 纸飞机科技 | AI 创新产品负责人 | 杭州 / 30–45K | 84 / 82 | review（建议谨慎） | 0→1 匹配，但「负责人」和团队管理证据不足，演示写「不应自动投递」 |
| 像素工场 | 智能工具产品经理 | 上海 / 22–32K | 76 / 78 | review | 用户研究 / 原型 / AIGC 可迁移；创作者工具行业经验较少 |
| 远山咨询 | AI 解决方案顾问 | 北京 / 20–30K | 58 / 55 | filtered（自动过滤） | 命中一票否决「高频出差」，且缺大型政企售前证据；无招呼语 |
| 云帆网络 | 高级后端开发工程师 | 深圳 / 30–50K | 42 / 38 | filtered | Java 微服务 / 高并发与示例候选人的 Python、AI 应用和产品方向不一致 |

## 可引用的金句 / 传播点

- 演示主标题：「把岗位筛选、沟通和跟进交给 AI，把投递决定留给人。」
- 演示副文：「不登录招聘平台，不上传真实简历。用一份匿名示例简历和 6 条模拟 JD，亲自跑完 BossHunter 的关键闭环。」
- 演示承诺条：匿名示例数据 · 不调用真实招聘平台 · 不会发送任何消息；以及「不抓取 · 不登录 · 不真实发送」。
- 沙盒说明：「公开演示是隔离沙盒。真实版本坚持本地运行、低频操作和发送前人工确认。」
- 定制简历边界：「只重排和改写已有事实，不新增经历。」结束页再写：「只调整项目顺序、摘要表达和关键词；原始经历、年限、公司与结果不被扩写。」
- README：「所有投递必须先经过人工确认，不会在未经确认时发送。」
- 许可口径不要写成「开源」：官方自己的表述是 source-available、PolyForm 非商业许可。

## 坑

- **网页演示 ≠ 装好就能自动投简历。** 用户链接只是隔离沙盒，3 分钟走完预筛、确认和「HR 要简历」的模拟；不会登录、不会抓岗、不会发消息。
- **演示版本是冻住的。** 线上 `#/demo` 钉在 2026-08-06 的评委演示提交，页脚是 v2.2；仓库当前文档是 v2.4.0，而且 9 月之后 `main` 仍有功能合入。不要把沙盒 UI 当成最新正式版功能清单。
- **不要把 PolyForm 源码可用说成 OSI 开源 / MIT。** 商业使用不在该许可证授权范围内。
- **真实使用有封号和违规风险。** README 警告：自动化操作招聘平台存在账号限制或封禁风险；项目仅供学习、研究和个人求职效率提升；须遵守平台规则、保持低频，并自行承担风险；与任何招聘平台没有隶属、合作或背书。FAQ 写低频和人工确认只能降低风险，不能保证绝对安全。检测到验证码、限流或登录墙时会停，项目也明确不接受绕过检测的改动。
- **平台能力不对称：** 只有 BOSS 直聘支持确认后的低频发送和监听；智联 / 51job / 猎聘到此为止是只读 + 手动投递回填。
- **Chrome 连接容易踩坑：** Chrome 136+ 用默认用户目录时会忽略 `--remote-debugging-port`，必须搭配独立 `--user-data-dir`；登录必须在这个可调试窗口里，其他窗口的登录不会自动复用。macOS 若已有普通 Chrome，需先完全退出再开调试实例。
- **QUICKSTART 的 macOS 片段**在「克隆后直接 `pip install -e .`」一节没有写出与首页相同的 frontend build 步骤，但同文档开头写明：不先构建 `frontend/dist`，安装会失败。按 README 的完整顺序做。
- **时间窗口**按电脑本地时间，含开始、不含结束，不能跨午夜；当天窗口结束后任务停止，次日要重新启动并再次人工确认。
- 写选题时不要把演示里的公司、薪资、分数当成真岗；人物「林小满」和各「（示例）」公司都是虚构的。也不要暗示演示或仓库能保证通过黑客松、或已有官方 GitHub Release（当前 tag/Release 计数为 0）。

## 适合谁

- 想先在浏览器里看清楚「预筛 → 人工确认 → 招呼语 / 定制简历仍要人点头」这条闭环的人。
- 打算自己本地跑求职工作台、愿意承担平台账号风险并接受人工确认和低频策略的人。
- 做短视频选题：钩子是「AI 求职工作台 + 可点开的 3 分钟沙盒」，但必须同时讲清沙盒边界、许可不是 OSI 开源、以及真实自动化的封号风险。

## 主要链接

- 用户给出的演示页：https://shengjidaguai-china.github.io/BossHunter/#/demo
- GitHub Pages 根（仓库 Website）：https://shengjidaguai-china.github.io/BossHunter/
- 交互结构图：https://shengjidaguai-china.github.io/BossHunter/architecture/
- 源码仓库：https://github.com/shengjidaguai-china/BossHunter
- 上手指南：https://github.com/shengjidaguai-china/BossHunter/blob/main/docs/QUICKSTART.md
- 常见问题：https://github.com/shengjidaguai-china/BossHunter/blob/main/docs/FAQ.md
- 组织主页：https://github.com/shengjidaguai-china
- 产品演示视频（无音轨）：https://github.com/shengjidaguai-china/BossHunter/blob/main/docs/demo/JD%E7%8C%8E%E6%89%8B_AI%E6%B1%82%E8%81%8C_BossHunter_%E4%BA%A7%E5%93%81%E5%8A%9F%E8%83%BD%E6%BC%94%E7%A4%BA.mp4
