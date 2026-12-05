# 开源无限画布三件套 BeefTV ComfyArt Infinite Canvas - B站

> 来源：[BV1qH456BECE](https://www.bilibili.com/video/BV1qH456BECE) · UP [AI-GitHub](https://space.bilibili.com/3546638215809251)（AI-GitHub 中文社区）· 时长约 3:09 · 发布 2026-11-07 12:00（Asia/Shanghai）· 抓取 2026-12-05（Asia/Shanghai）  
> 原标题：平替Lovart、LibTV 的AI 开源无限画布来了！AI 图像 + 短剧一站式创作 | BeefTV、ComfyArt、infinite-canvas  
> 校对：音轨已下（yt-dlp CDN 镜像）；faster-whisper `small` + `language=zh`；硬字幕抽帧校对专名；无官方软字幕（需登录）

## 一句话定位

一条 **3 分钟开源画布盘点**：用 [BeefTV](https://github.com/glanderness/BeefTV)、[ComfyArt](https://github.com/jtydhr88/ComfyArt)、[infinite-canvas](https://github.com/basketikun/infinite-canvas) 三条本地优先路线，分别平替 LibTV（短剧/视频画布）和 Lovart（设计画布），强调「不用强制注册、素材默认真本机、可自带模型/Key」。

## 上手顺序（按片中三条线）

1. **先定场景**
   - 要做 **短剧 / 分镜 / 成片串流程** → 先看 **BeefTV**（桌面本地工作台，画布 + Agent）。
   - 已有 **ComfyUI**、想要设计向无限画布（海报/社媒/Agent）→ **ComfyArt**（装进 `custom_nodes`）。
   - 要做 **节点式生图/参考图/提示词编排**、偏 Web/本地 CLI → **infinite-canvas**（basketikun）。
2. **BeefTV**：官网 [beeftv.app](https://beeftv.app/) 或 GitHub Releases 下桌面包；配自己的模型渠道或官方聚合；新建画布，把分镜、图生图、视频生成串在同一张本地画布上。片中演示里有 Agent 出八镜结构、角色表、素材方案（生图/视频/旁白模型选型）。
3. **ComfyArt**：`git clone` 进 ComfyUI 的 `custom_nodes/`，装依赖后重启，打开 `http://127.0.0.1:8188/comfyart/`。文档：[comfyart.org](https://comfyart.org/)。片中强调：不改 ComfyUI 底层、复用本机已装模型与工作流；无账号、无积分、生成编辑在本机。演示有 FOX CAFE 开业物料 Agent 设计。
4. **infinite-canvas**：仓库 [basketikun/infinite-canvas](https://github.com/basketikun/infinite-canvas)，站点 [canvas.best](https://canvas.best)。片中拆三大节点：图片节点、文本节点、生成配置节点；另有素材资产库。适合独立创作者、电商运营、内容团队、独立开发者做一站式素材管理与批量产出。
5. **资料**：简介里的飞书「AI开源项目知识库」：[飞书文档](https://qyxznlkmwx.feishu.cn/docx/X2A5dru2RoDTiFx0kP6c60tpnDd)；片尾说项目地址在评论区。

## 能力对照（片中口径 + 仓库核对）

| 项目 | 对标 | 形态 | 片中卖点 |
|---|---|---|---|
| BeefTV | LibTV | 本地桌面创意/视频工作台 | 分镜→图→视频一站式；工程/画布/任务默认本地；片中 GitHub 标 2.1k★（拍摄时） |
| ComfyArt | Lovart | ComfyUI 自定义节点扩展 | 完全本地、免费开源；插件式接入现有 ComfyUI；Agent 可在画布上做设计 |
| infinite-canvas | 通用 AI 创作画布 | 开源无限画布工作台 | 提示词/参考图/生成配置/对话变成可拖拽节点；三大节点 + 资产库 |

## 坑与注意

- **「2.1k star」是成片当时的数字**（约 2026-11-07）；之后会涨，选题不要写死成现状。今日核对过 BeefTV / infinite-canvas 仍活跃，star 已高于片中数字。
- **本地优先 ≠ 完全离线**：生成仍常要调你配置的云模型 API（费用在 Key 侧）；ComfyArt 也可走 Comfy Cloud。
- **三条线不是同一产品**：BeefTV 偏短剧视频流水线；ComfyArt 绑 ComfyUI；infinite-canvas 是独立画布编排。别混装混评。
- **ComfyArt 依赖本机 ComfyUI + 模型**：没有 GPU/模型时要先解决环境，否则「打开画布」不等于「能出图」。
- **infinite-canvas README 自标开发期**：历史数据兼容不保证；二次开发要保留署名。
- **本条是推荐向口播**，不是逐步安装课；真要落地以各仓库 README / 官网为准。
- UP 简介里的社群/知识库为账号引流，进群前自行判断。

## 适合谁

- 想找 **Lovart / LibTV 开源平替**、愿意自托管或自带 Key 的创作者
- 已有 ComfyUI、想要设计 Agent 画布的人（ComfyArt）
- 做短视频选题、开源工具盘点素材的人（本片本身就是盘点模板）

## 章节导航（约）

| 时间 | 内容 |
|---|---|
| 0:00–0:10 | 开场：三款无线/无限画布开源；AI 设计 + 视频分镜一站式 |
| 0:11–0:55 | 01 BeefTV：平替 LibTV、2.1k★、本地工作流 vs 网页强制上云 |
| 0:56–1:37 | 02 ComfyArt：基于 ComfyUI、对标 Lovart、本地无积分 |
| 1:38–2:45 | 03 Infinite Canvas：三大画布节点 + 资产库 + 适用人群 |
| 2:47–3:09 | 互动 CTA；AI-GitHub 中文社区 / 知识库 |

## 链接

- 视频：https://www.bilibili.com/video/BV1qH456BECE
- UP：https://space.bilibili.com/3546638215809251
- BeefTV：https://github.com/glanderness/BeefTV · https://beeftv.app/
- ComfyArt：https://github.com/jtydhr88/ComfyArt · https://comfyart.org/
- infinite-canvas：https://github.com/basketikun/infinite-canvas · https://canvas.best
