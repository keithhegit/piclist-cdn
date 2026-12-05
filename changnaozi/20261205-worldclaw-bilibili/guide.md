# 腾讯混元 WorldClaw 一句话生成可编辑3D开放世界 - B站

## 一句话定位

B 站 UP「AI-GitHub」用约 1 分 40 秒介绍腾讯混元的 **WorldClaw**：一句话开放式文本 → 可漫游、可逐物体编辑的大规模 3D 开放世界（Blender 管线演示）。仓库与论文已公开，**实现代码 / 权重 / API 至今未放出**；本条是第三方项目安利片，不是可照做的安装教程。

## 上手顺序（按视频口径 + 官方材料校正）

1. 先看官方项目页与示意世界，别直接当「能下载玩」：[tencent-hunyuan.github.io/Hunyuan3D-WorldClaw](https://tencent-hunyuan.github.io/Hunyuan3D-WorldClaw/)
2. 再看仓库 README（目前主要是论文入口与素材）：[github.com/Tencent-Hunyuan/Hunyuan3D-WorldClaw](https://github.com/Tencent-Hunyuan/Hunyuan3D-WorldClaw)
3. 论文：[arXiv:2608.05248](https://arxiv.org/abs/2608.05248)（2026-08-05 挂出；仓库 News 写 2026-08-07 发布论文与项目页）
4. 视频里说的「多智能体流水线」可对照官方三阶段：意图规划 → 全局地形 → 分区物体生成与摆放，再用渲染自检修接触与瑕疵
5. 想跟进是否开源可跑实现：盯仓库 Issues（已有人连问「咋没见代码」）；**今天仍不要按「克隆就能生成世界」来写选题**

## 能力表

| 项 | 说明 | 依据 |
|---|---|---|
| 本条视频 | BV1hj8w6NEUJ；标题「一句自然指令生成完整可编辑的3D游戏世界，全部资产可单独复用 \| 腾讯混元开源WorldClaw」；时长约 1:40（99.87s）；发布 2026-08-20 18:43（亚洲/上海）；播放约 1.5 万、点赞 364（yt-dlp 元数据，2026-12-05） | B 站 / yt-dlp |
| UP | AI-GitHub；mid `3546638215809251`；空间 https://space.bilibili.com/3546638215809251 ；片尾自称「AI-GitHub 中文社区」；简介指向飞书知识库 | 成片水印 / 片尾硬字幕 / 简介 |
| WorldClaw 是什么 | 腾讯混元团队论文与 demo：开放式文本 → 显式、可探索、可编辑的 3D 开放世界；地形与每个物体保持独立实例 | 项目页 / 论文摘要 |
| 视频强调卖点 | 空间逻辑连贯、可自由漫游；物体级单独编辑与素材复用；自然语言进 Blender，含地形、植被、建筑、载具、道路；山地/沙漠/雪原/海岛等多地貌；四季村落、海盗岛、沙漠战场等高复杂度示意 | 口播 + 硬字幕 |
| 多智能体步骤（视频口述） | ① 解析创作意图，规划区域划分、地形走向、物体空间关系 → ② 生成整体连贯的 3D 地形基底 → ③ 结合地形分区批量生成植被、建筑等 → ④ AI 多角度自检渲染，排查并修复结构瑕疵 | 口播；片内步骤条 |
| 官方三阶段（校正用） | Intent Analysis & Planning → Global Terrain Generation → Regional Object Generation & Placement；中间用结构化规格通信；渲染闭环修姿态、接触与外观 | 项目页 |
| 仓库现状 | 2026-12-05 用已登录 `gh` 读到 **1484 star / 97 fork**；创建 2026-08-05；最后推送约 2026-08-13；README 仍以论文/项目页/引用为主，**无实现代码、无 Releases**；Open issues 里有「这么久了，咋没见代码？」等追问 | GitHub API / Issues |
| 硬件口径（论文侧） | 第三方梳理称全管线实验跑在 Blender + 多卡（如 4× H20）量级；即便日后放代码，也不是消费级「一键出片」 | 项目评测文 / 论文硬件披露（选题时勿夸成手机可玩） |
| 它交出什么 | 可编辑场景资产（显式地形 + 独立网格），**不是**带玩法、导航网格与物理的成品游戏；官方 Future work 仍写引擎集成 | 项目页 Future work |

## 可引用的金句 / 传播点

- 片头硬字幕串联：仅靠文字描述 → 完整可编辑的 3D 游戏世界 → 支持自由漫游 → 单独编辑与素材复用
- 口播：「就是这个由腾讯混元开源的 WorldClaw」
- 口播卖点：产出资产都是可独立编辑的，建筑/树木/车辆/房屋等可变成单独 3D 网格、形成可复用素材
- 口播局限：「但是目前，WorldClaw 还做不到实时生成大型游戏世界，期待后续的持续优化」
- 项目页一句话：Turn one open-ended prompt into an explicit, explorable, and editable 3D world.

## 坑

- **「开源」≠ 可跑。** 视频标题与口播都说腾讯混元「开源」WorldClaw，但仓库到 2026-12-05 仍是论文/页面/素材指针；Issues 里已有人公开催代码。选题务必写清「论文 + 项目页已公开，实现未放」。
- **不是成品游戏。** 输出是可编辑资产与可漫游场景示意；导航、物理、交互要自己接引擎。视频片尾也承认还做不到「实时生成大型游戏世界」。
- **本片不能当安装教程。** 没有本地依赖清单、没有 `pip install`、没有可复现命令；「项目地址放评论区」仍指向上述 GitHub/项目页。
- **算力与稳定性。** 官方与评测都提示：质量受底层 3D 生成模块上限约束；部分环节靠大模型写脚本，参数一错地貌/材质会明显崩；物体越多、自检轮次越多，成本越高。
- **竞品语境。** 领域里已有 SynCity、WorldGen、MajutsuCity、Marble 等「文生可编辑世界」路线；勿复读成「史上第一个」除非你自己核对论文表述。
- **二次创作口径。** 片中演示多来自官方项目页世界（如 Snowline Village、Painted Dunes、Verdant Valley、Azure Archipelago）与 Normal/Instance 可视化；引用时区分「UP 口播」与「论文/项目页原文」。

## 适合谁

- 做 3D/关卡原型、虚拟制片预演，想跟踪「文生开放世界」研究动态的人
- 短视频选题：四季村庄、沙漠前哨、海岛雕像等画面强；但文案必须带「论文 demo、代码未放」防翻车
- 不适合：本周就要本地跑出可玩开放世界、或以为点开 GitHub 就能一键生成关卡的人

## 主要链接

- 本条视频：https://www.bilibili.com/video/BV1hj8w6NEUJ
- UP 空间：https://space.bilibili.com/3546638215809251
- 项目页：https://tencent-hunyuan.github.io/Hunyuan3D-WorldClaw/
- GitHub：https://github.com/Tencent-Hunyuan/Hunyuan3D-WorldClaw
- 论文：https://arxiv.org/abs/2608.05248
- 视频简介里的飞书知识库（UP 社群入口，非 WorldClaw 官方）：见 B 站简介原文
