# Claude Code + Blender 六步工作流：复杂 3D 资产建模并迁入 Three.js 网页 - 抖音

> **来源与校对说明**  
> - 抖音原片：https://www.douyin.com/video/7716370564348202290 （作者：马丁没有早晨；时长 15:06；发布 2026-12-08 12:00 北京时间）。短链 https://v.douyin.com/zENPIkGQuWk/ 。抖音成片在本机因 cookies 限制无法直接下载。  
> - 实际分析素材：作者本人在 B 站的同源搬运 https://www.bilibili.com/video/BV1pGkSziEpn （UP：马丁没有早晨zZ，2026-12-08，906.52 秒），1080p 成片 + 音轨。画面为大号中文硬字幕 + 小号英文原字幕。  
> - 一手原片：Chase AI《The Secret Workflow That Makes Claude a 3D Genius》 https://www.youtube.com/watch?v=H5YzNSF2j0U （2026-12-04，906 秒）。口播为英文原声；中文硬字幕是搬运者的译制字幕。  
> - 校对方法：中文硬字幕用 RapidOCR（白字二值化后识别，0.5 秒采样）出草稿，再逐条对照字幕截图人工校对（错字如「渣染→渲染」「町→盯」「自治→自洽」等已改，专名统一为 Claude / Blender / Three.js / Higgsfield / Fable 5.2 / Opus 5.5）；英文为 YouTube 原始语言自动字幕（en-orig），只合并了换行；画面提示词按关键帧逐字抄录。本机 faster-whisper large-v3 英文 ASR 草稿中段出现重复幻觉，仅作辅助，不作正文。  
> - 本文是字幕/口播原文对齐稿，不是攻略。11:32–11:45 为引擎点火演示段，无字幕。

## 一、中文硬字幕校对版（B 站同源镜像画面字幕）


### 开场

[00:00.0] 今天教你用 Blender  
[00:02.0] 把 Claude 调教成 3D 建模天才  
[00:07.0] 再配上 Three.js 和几条关键提示词  
[00:10.5] 那我今天到底要带大家做出什么呢？  
[00:12.5] 我会分享一套工作流  
[00:16.0] 让你能在 Blender 里  
[00:18.0] 做出极度复杂的 3D 资产  
[00:20.5] 再无缝迁进 Three.js 网页  
[00:23.5] 这可不是为了炫技  
[00:25.5] 才在 Blender 里捏酷炫模型  
[00:29.0] 而是给你的网页设计工具箱再添一件大杀器  
[00:34.5] 做出平时网页里极少见到的、  
[00:39.0] 源自 Blender 精雕的高级 3D 资产  
[00:41.5] 不过想用 Claude 在 Blender  
[00:44.0] 里做出高水准模型并不容易  
[00:46.0] 试过的人都懂有多难  
[00:48.0] 但我觉得靠今天要讲的这套工作流  
[00:51.0] 我已经彻底打通了关卡  

### 六步总览

[00:52.5] 整套流程一共六步  
[00:54.0] 先快速过一遍框架  
[00:55.5] 第一步找灵感并搭建参考图库  
[00:59.5] 这一步相当于定下视觉品质标杆  
[01:02.0] 后续所有产出都要拿它当尺度  
[01:04.5] 第二步把图片拆解成一份零件清单文件  
[01:07.0] 也就是把一张 3D 概念图拆成多角度平面视图  
[01:11.5] 再为每个零件标定真实数值：  
[01:14.5] 体积多大、  
[01:15.5] 长度多少、  
[01:16.0] 用什么材质、  
[01:17.0] 表面纹理怎样  
[01:18.5] 说到底这一步是在为后续全自动建  
[01:22.0] 模打下可量化考核的基准  
[01:25.0] 第三步让完整的多智能体团队正式进驻  
[01:28.5] Blender 动手建模  
[01:29.5] 第四步引入外部盲审验证智能体  
[01:33.5] 对照零件文件逐项验货  
[01:36.0] 第五步，启动灯光设置与渲染流程  
[01:38.0] 第六步把做好的 Blender 模型彻底迁移到  
[01:42.0] Three.js 并上网页  

### 第零步：必备工具

[01:43.5] 在进入第一步之前  
[01:45.5] 先说第零步：  
[01:47.0] 跑通这套流程必须先装齐的工具  
[01:50.0] 首先你肯定需要 Claude Code  
[01:51.5] 其次需要 Blender 5.2  
[01:53.0] 它是开源软件  
[01:54.0] 直接上网就能免费下载  
[01:55.5] 你还需要配套的  
[01:56.5] Blender Skill 技能包  
[01:58.0] 代码仓库链接我会放在简介栏里  
[02:00.5] 网页渲染当然少不了安装 Three.js  
[02:03.0] 最后还要装上  
[02:04.0] Higgsfield MCP 原因有两个：  
[02:06.0] 第一整个流程需要先生成参考图  
[02:08.0] 就像第一步里要做的概念图库一样  
[02:10.5] Claude 原生画不了图  
[02:12.0] 这正要靠 Higgsfield MCP 补位  
[02:14.0] 第二如果手头的电脑硬件不够强  
[02:17.5] 也离不开它  
[02:19.0] 很多人一到 Blender 本地建模或渲染环节  
[02:23.5] 配置就会直接吃紧  
[02:25.5] 通过 Higgsfield MCP  
[02:27.0] 我们不仅能在云端按需租 GPU  
[02:29.0] 甚至能直接租整套 Blender Studio  
[02:31.5] 这样不管你用什么档次的电脑  
[02:33.0] 整套流程都能跑起来  
[02:36.0] 部署其实非常简单：  
[02:37.5] 去 Higgsfield 官网点顶部 MCP 链接  
[02:41.0] 照着指引装进 Claude Code 就行；  
[02:44.5] 直接丢给 Claude Code  
[02:45.8] 让它自己完成安装  

### 第一步：灵感与图库

[02:46.5] 现在正式进入第一步：  
[02:48.5] 寻找灵感与搭建图库  
[02:50.5] 首先第一步得先明确你想找什么灵感：  
[02:53.0] 你究竟想做出一件怎样的作品？  
[02:55.5] 前几天我在油管上随便刷到一个视频  
[02:59.5] 当时第一反应是：  
[03:01.0] 卧槽 这台发动机帅炸了！  
[03:04.0] 我自己完全不懂怎么在 Blender 里搓出来  
[03:06.5] 但我敢赌 Claude 能帮我实现  
[03:08.5] 我甚至还想更进一步：  
[03:09.5] 能不能在原图基础上再升级一版  
[03:12.5] 加进自己的巧思  
[03:13.5] 微调一下外观结构？  
[03:14.5] 比如一台发动机不够 换成双发并行呢？  
[03:16.5] 再把它装到机翼框架上  
[03:17.5] 直接打造成一套完整的品牌网页概念？  
[03:20.0] 这就是本期视频整体创意诞生的起点  
[03:24.0] 那个视频就这样成了我最开始的灵感锚点  
[03:26.0] 当然你的灵感可以来自任何角落  
[03:28.0] 完全没必要非得从现成 Blender 作品里找  
[03:30.5] 定好灵感方向后  
[03:32.0] 立刻进入“建图库”环节：  
[03:34.0] 属于我自己这一版到底要长成什么样？  
[03:36.0] 这时就该让生图工具登场了  
[03:38.0] 用来生成参考图库的提示词大概长这样：  
[03:42.0] 调用 Higgsfield MCP  
[03:44.0] 让它批产出好几版写实风概念图  
[03:47.0] 而且关键在于要追问一句：  
[03:49.0] 哪一版最方便按可测量零件拆解建造、  
[03:51.5] 理由是什么——到第二步你就懂这有多关键  
[03:54.5] 我在图库里反复比选  
[03:56.5] 最终敲定了这张概念图  
[03:58.5] 定完单发之后我又想：  
[04:00.5] 总不能原封不动照抄最初的单发引擎吧  
[04:04.5] 如果改成双引擎配机身架构  
[04:06.5] 视觉上会是什么效果？  
[04:07.5] 于是我又让它生了一批双发概念图  
[04:11.0] 最后拍板了你在片头看到的那款“镂空骨架”造型  
[04:15.5] 拿稳清晰的灵感来源与多角度参考图  
[04:20.0] 第一步就算圆满收官了  

### 第二步：平面视图与零件表

[04:23.0] 接着进入第二步：  
[04:24.0] 导出平面三视图并生成零件文件  
[04:26.5] 手里现在有一张定稿图  
[04:27.0] 它是 3D 透视构图  
[04:28.0] 视觉是够帅  
[04:28.5] 但光靠这一张图  
[04:30.0] 直接让 Claude 进 Blender 用  
[04:33.0] Python 写几百万个三角面片零件  
[04:37.0] 效果会大打折扣  
[04:39.0] 要破这个局  
[04:40.5] 不能整图硬喂  
[04:42.5] 而是把概念图彻底打散成平铺部件图  
[04:47.0] 再给每个组件填实具体数值  
[04:50.0] 具体做法就是先用这条提示词生成无透视平面图  
[04:54.5] 再接下一条指令：  
[04:56.5] 让它整理写出 parts.json  
[04:59.0] 里面按发动机不同分区逐条登记  
[05:02.0] 包括轴向坐标位置、  
[05:03.5] 半径与米制尺寸、  
[05:05.0] 材质数量以及零件之间的连接关系  
[05:08.5] 同时为每个分区划定绝对包络边界；  
[05:10.5] 遇到不同视图尺寸打架时  
[05:12.0] 果断选定一版并写明口径  
[05:13.5] 到这一步 Claude  
[05:15.5] 就会生成一张汇总全部精确尺寸与算术参数的  
[05:18.5] JSON 零件总表  
[05:21.5] 我们还要立刻再拉一个独立智能体  
[05:24.0] 专门核验这批数值在数学上能不能自洽  
[05:26.5] 校验用的提示词大致是这样：  
[05:29.0] 另起一个子智能体  
[05:30.5] 让它纯按算术逻辑审查整份 parts.json：  
[05:34.5] 每个零件是否都在指定包络盒内？  
[05:37.0] 相邻零件之间有没有穿透干涉？等等  
[05:39.5] 这样一关算账  
[05:41.0] 就能在真正动工进 Blender 写模型之前  
[05:45.0] 把整套模型的几何数学账本全部理顺盘清  

### 第三步：多智能体在 Blender 建模

[05:49.0] 等 parts.json 定稿  
[05:51.0] 并且经核验智能体放行后  
[05:52.5] 我们就能放心跨入第三步：正式开建  
[05:55.5] 操控 Blender 建模主要有两条路：  
[05:58.0] 要么接 Blender MCP  
[06:00.0] 要么直接让 Claude  
[06:02.0] 写 Python 脚本批处理  
[06:04.5] 走脚本路线全程都在后台  
[06:05.0] 无头（headless）静默运行  
[06:06.0] 屏幕上看不见界面  
[06:06.5] 整个建模过程完全隐形发生  
[06:07.5] 我自己几乎一律走 Python 脚本  
[06:09.5] 当然也有人喜欢接 MCP  
[06:10.5] 不过实测写 Python 脚本整体更快更稳  
[06:13.5] 只要你不额外交代 Claude  
[06:15.0] 默认就会顺手给你走脚本路线  
[06:16.0] 到了这一步本地电脑  
[06:17.5] 算力够不够用就开始见真章了  
[06:19.5] 如果主力机只是轻薄本或低配台式机  
[06:24.0] 跑这种重度 Blender 工程很可能直接卡爆  
[06:28.5] 这时候 Higgsfield  
[06:30.0] MCP 又派上大用场了：  
[06:31.5] 它内置 GPU 算力选配器  
[06:33.5] 里面直接打包了  
[06:34.0] 云端 Blender Studio  
[06:36.0] 配置实在扛不住时  
[06:38.0] 从这步起就能喊一声  
[06:39.5] Higgsfield MCP 调用 GPU 选配器  
[06:43.0] 把后续重资产运算全甩上云端  
[06:45.5] 那面对如此复杂的三维工程  
[06:47.5] Claude 智能体架构究竟该怎么排兵布阵？  
[06:49.5] 前面提过单台引擎就有约 300  
[06:51.5] 万三角面、超过 200 个零件  
[06:52.5] 光是尾喷口一处就足足拆出 145 个零件  
[06:54.5] 这种工程量靠单枪匹马一个智能体搞得定吗？  
[06:57.0] 我的答案是不行  
[06:58.0] 我实战里也不是这么干的  
[06:59.5] 我让 Fable 5.2 当总控编排官  
[07:02.5] 在下面统筹调度整整六个  
[07:04.5] Opus 5.5 子智能体干活  
[07:07.5] 每个子智能体只承包引擎里的某一个独立分区  
[07:14.5] 而每一个组件分区都对应  
[07:15.5] 一份独立 Python 构建脚本  
[07:18.0] 严格吃前面定好的 JSON 零件账本  
[07:21.5] 还记得第二步里给每个零件算好的贴图、  
[07:26.2] 长宽高数字指标吗？  
[07:28.0] 全在这里落地  
[07:28.5] 总控派给底层建模块子智能体的任务单大概长这样：  
[07:34.0] 构建这一份 parts.py  
[07:36.0] 把六根旁通管全按角度定位做出微差……  
[07:39.0] 顺带一提 这些细碎施工命令根本不是我自己写的  
[07:41.5] 全是总控官 Fable 5.2  
[07:43.5] 自动拆单派给手下“小工”们的  
[07:46.0] 指令一下 各个建造工位同步并行开搓这台大引擎  

### 第四步：按数字核查 + 盲审

[07:50.5] 但真要放任 Claude  
[07:52.5] 自己一群子智能体埋头瞎写  
[07:55.0] 成片质量还是会垮——  
[07:57.0] 所以第四步请出 28 位盲审裁判就尤为生死攸关  
[08:01.5] 我们前前后后累计拉进了 28 个独立子智能体  
[08:04.5] 轮番审校 Opus 团队的建造产出  
[08:07.0] 它们专门盯着两大硬指标检查：  
[08:08.5] 第一 代码里的几何算术合不合逻辑？  
[08:10.0] 审查员直接拆开代码  
[08:11.0] 对照 parts.json 核账：  
[08:12.5] 对照做出来的坐标尺寸  
[08:14.5] 零件有没有互撞穿模？  
[08:16.0] 有没有哪个零件莫名悬空飘着？  
[08:17.5] 纯从几何与数学坐标上看站不站得住脚？  
[08:20.0] 过不了关就直接打回重做  
[08:22.0] 第二关还要查真实渲染截图  
[08:23.5] 验证智能体会截取正在建模的工程预览图  
[08:27.0] 拿来和第一步定下的灵感原图逐像素比对  
[08:30.5] 还记得图库里挑选出的那台顶级硬核引擎概念图吗？  
[08:33.0] 盲审裁判要问自己第一个问题：  
[08:35.0] 这两张图哪一张才像专业 3D 师做的？  
[08:36.5] 紧接着追问：  
[08:37.5] 你是靠什么一眼认出专业版的？  
[08:40.0] 具体又是哪三个细节露了怯、拉垮了真实感？  
[08:42.0] 正是这一轮又一轮的盲审挑刺  
[08:45.0] 逼着每一个负责分区的  
[08:46.5] Opus 5.5 智能体持续返工打磨  
[08:49.5] 最终交出惊艳成色  
[08:51.0] 所以这一步最硬核的心法有两点：  
[08:53.5] 第一 检验智能体必须全程隔离上下文“盲审”  
[08:56.5] 它们有自己独立对话窗口  
[08:59.5] 第二 必须喂给它明确的对标锚点——  
[09:03.0] 要么看死代码坐标算术  
[09:06.0] 要么盯高清对标图  
[09:08.0] 最好双管齐下  

### 第五步：打光与云端渲染

[09:09.5] 打过这一整套验收地狱关  
[09:12.0] 就能进入第五步：  
[09:14.0] 灯光特效与全片渲染  
[09:16.0] 正是在这一步我们给发动机加上片场级打光、  
[09:18.0] 烈焰喷射和各类特效  
[09:19.5] 老样子 这里依然绕不开算力硬门槛：  
[09:22.0] 你本地这台机器渲染得动这种量级吗？  
[09:24.0] 性能吃得消吗？  
[09:25.0] 扛不住就还是搬出前面  
[09:26.5] 说的云端 Blender Studio  
[09:29.0] 直接请出 Higgsfield  
[09:31.0] MCP 的 GPU 算力选配器  
[09:32.5] 平台上摆着一整排显卡方案任挑  
[09:35.5] 每款对应的点数单价也写得明明白白  
[09:39.0] 这算起来就是实打实的机时成本了  
[09:40.0] 我自己这次直接拉满配置  
[09:42.0] 大约花了将近 700 点数  
[09:43.5] 租了 8 台云端主机并行爆跑一个多小时  
[09:46.0] 直接把渲染工期狠狠压缩  
[09:47.5] 要知道我本地主机配置其实已经相当能打——  
[09:49.0] 桌面机里躺着一张 RTX 5090  
[09:51.0] 结果上云提速依然香到起飞  

### 第六步：迁到网页（Three.js）

[09:52.5] 跑到这一步 Blender 侧的  
[09:54.5] 建模渲染就算彻底大功告成  
[09:56.0] 接下来面临的新问题是：  
[09:57.0] 这堆 3D 资产打算迁往哪个端？  
[09:58.5] 以前我做过几期教程  
[09:59.5] 演示怎么把 Blender 资产  
[10:01.0] 导进 Unreal Engine 这类引擎  
[10:03.0] 但我认为当下极其惊艳的一个实战方向  
[10:05.0] 是直接把它嵌进你的网页里  
[10:06.5] 当然 不能傻傻地把原版超高模 Blender  
[10:09.0] 文件直接往浏览器里生塞  
[10:10.5] 正途是把 Blender 精模减面  
[10:12.5] 烘焙并迁进 Three.js——  
[10:14.5] 而这么重的模型一上网页  
[10:16.5] 就必须正面解决一批新工程难题  
[10:19.5] 核心问题无非一个：  
[10:20.5] 网页版究竟要保留多细的精度？  
[10:22.0] 别忘了原版 Blender 工程整整堆了 300  
[10:25.0] 万个密密麻麻的三角面  
[10:27.5] 让浏览器直接硬扛 300 万面片  
[10:29.5] 访客打开网页绝对卡成幻灯片  
[10:31.5] 行得通但未必流畅  
[10:32.5] 所以你必须在画质和性能之间反复权衡：  
[10:34.5] 到底削到多轻量才合适？  
[10:36.0] 看屏幕现在同框的三版实测对比：  
[10:38.5] 左上是完整 Blender 原片模  
[10:40.5] 中间是保留约 200 万面的  
[10:42.0] 高精 Three.js 版  
[10:43.5] 右侧则是大幅瘦身后的极速轻量化版  
[10:46.5] 肉眼能直观对比出不同面数档位的细节保真差异  
[10:48.0] 想把 Blender 模型优雅转译  
[10:50.0] 到 Three.js 网页里  
[10:51.5] 可以用这样一句提示词起手：  
[10:53.5] 本质就是“按浏览器性能标准  
[10:55.0] 把模型减面迁进 Three.js”  
[10:57.0] 同时我也会把专用 Skill  
[10:58.5] 和开源 GitHub 仓库一并交给你  
[11:00.0] 里面写透了整套跨端流转工序  
[11:02.5] 这套技能包完全提炼自我的实战经验  
[11:03.0] 就是专门针对“Blender 上网页”高度打磨优化的  
[11:05.5] 模型过完门之后  
[11:06.5] 最后考验的便是创意：  
[11:08.0] 你想围绕这个 Three.js 引擎  
[11:10.0] 搭建出什么调性的网页  
[11:11.5] 甚至再回拼点原汁 Blender 片花穿插其中？  
[11:13.0] 屏幕上这页就是我最终敲定上线的成品网站  
[11:16.0] 整体视觉立意是：  
[11:17.0] 假设我们是刚造出这台推进器的研发公司  
[11:19.5] 网站既是实力秀场  
[11:20.5] 也顺带挂出硬核团队招募入口  
[11:22.5] 你看首屏主视觉区  
[11:24.0] 加了一层丝滑的视差滚动效果  
[11:26.0] 我干脆还把前面渲染的 Blender  
[11:28.0] 实拍成片直接嵌进首屏背景里  
[11:30.5] 点下交互按钮 整台引擎  
[11:31.5] 甚至能在网页里直接点火咆哮  
[11:32.5] 声画同步  
[11:45.5] 效果确实炸裂 帅到没朋友  
[11:47.0] 接着继续往下滑页面  
[11:48.5] 还能看到这种无缝转场设计：  
[11:50.5] 上一秒还是 Blender 静态写实渲染图  
[11:52.5] 下一帧丝滑接管成了可交互的  
[11:54.0] Three.js 实景  
[11:55.5] 看我现在直接就能鼠标拖拽旋转、  
[11:57.5] 自由推近放大  
[12:00.0] 各角度结构纤毫毕现  
[12:01.5] 右边还能一键切换“总成拆解”、  
[12:04.0] “线框蓝图”或“单件视图”  
[12:06.0] 这些交互层级刚好一比一呼应最初在 Blender  
[12:08.5] 里拆出来的结构层级  
[12:09.5] 再往下滚动一屏  
[12:11.0] 还可以把整台双发引擎一键爆炸拆解开来  
[12:14.0] 实机交互手感真爽到不行  
[12:16.0] 随手点中引擎的任何一段部件  
[12:18.5] 旁边就会即时弹出该模块的技术参数说明书  
[12:21.5] 继续往下逛完整站：  
[12:23.5] 下面还配了整套“项目代号介绍”、  
[12:25.0] 实测工程数据展板  
[12:26.5] 甚至编了一条以假乱真的公司发展时间轴  
[12:28.5] 酷吧  
[12:29.0] 只要思路放开  
[12:30.5] 你在网页端想塞多复杂炫酷的交互都能实现  
[12:34.0] 这次我本来就铁了心要炫出这  
[12:36.5] 套流程能榨出的极致精细度  
[12:38.0] 所以建站时直接跟 Claude 提了高标准：  
[12:40.5] 把 Blender 里打磨出的  
[12:42.0] 所有细节质感全盘端上网  
[12:43.5] 让用户连复杂的横截面剖析都能一滑到底  
[12:45.5] 直接把交互深度拉满  
[12:48.0] 尤其是滑到最底端看模型彻底炸开平铺时  
[12:51.0] 虽然跟全尺寸 Blender 原版比  
[12:53.0] 已经砍掉了一半细节面片——  
[12:54.5] 三角面数量几乎对半砍掉以保流畅——  
[12:59.0] 但呈现出来的观感依旧相当震撼  
[13:01.0] 试想一下 如果你一上来  
[13:01.5] 不打好 Blender 三维底子  
[13:02.5] 直接拿一句干巴巴提示词硬叫 Three.js  
[13:04.0] 手搓这种级数的网页 难度绝对是指数级暴涨！  
[13:06.0] 你得把单条提示词来回搓到  
[13:06.5] 怀疑人生才可能逼近三分神似  

### 数据与成本

[13:07.5] 收尾前咱们拉清单盘一盘  
[13:08.5] 这次项目的硬核真实数据  
[13:09.5] 结构规模上：单台引擎  
[13:11.5] 实打实拆出 252 个独立零件  
[13:12.5] 单引擎约 300 万三角面  
[13:14.5] 整幕双发总装场景累计 670 万面片、  
[13:17.5] 650 个对象、109 套材质  
[13:20.0] 聊到真金白银的总开销  
[13:21.5] 不吹不黑 成本真不便宜  
[13:23.5] 如果完全按 API 按量计费跑  
[13:25.0] 这一套整工程账面费用大约得烧掉 776 美元  
[13:29.0] 换成我订阅的 Claude Max  
[13:32.5] 20 档位额度来说  
[13:34.0] 这整个项目大概吃掉了当周总配额的 20%  
[13:39.0] 另外算机时 在 Higgsfield 这一端  
[13:41.0] 前后大概花了 2,900  
[13:42.5] 点数 把大量建模渲染卸载到云端 GPU 上  

### 总结

[13:45.5] 以上就是我让 Claude 摇身变成 3D  
[13:48.0] 建模天才的全套秘籍工作流  
[13:50.0] 每次把 Blender 复杂大作  
[13:51.5] 顺利迁到 Three.js  
[13:52.5] 网页上亮出来时  
[13:54.0] 那种成就感实在太酷了  
[13:55.5] 最近连做几期 Blender 教程  
[13:57.0] 正是因为几个月前这个门槛高  
[13:59.0] 到我们普通人连边都摸不着  
[14:01.0] 软件体系庞杂不说  
[14:02.0] 虽说是开源免费  
[14:03.0] 想真正吃透精通  
[14:05.0] 没啃上几年专业功底基本追不上职业 3D 师的尾灯  
[14:11.0] 但放到今天 只要搭好清晰工作流、  
[14:13.5] 喂稳高质量参考基准  
[14:15.0] 再配上一套严谨自检系统——AI  
[14:16.5] 当然还是会先产出第一版粗糙方案  
[14:19.0] 不过只要外派盲审裁判进来一盯  
[14:21.0] 当场指出：兄弟你要的是 B 方案  
[14:23.0] 怎么捏成了 A 方案？  
[14:24.5] 赶紧推翻重造！  
[14:26.0] 真正能把作品质量拉升到惊艳水准的秘密武器  
[14:27.5] 恰恰就是这套“盲审返工”机制  
[14:28.5] 妄想靠一句提示词“一把过”  
[14:29.5] 做出这种量级的大作在当下基本是天方夜谭  
[14:31.0] 趁早把这个念头彻底清理出大脑吧  
[14:33.0] 指望单发提问写出复杂 3D 工程几乎没戏  
[14:36.0] 除非网上正好有人写了专门  
[14:39.0] 服务某一款窄众造型的定制 Skill  
[14:40.5] 不过我今天讲的整套六步泛用框架  
[14:42.0] 绝对能丝滑复用到无数三维设计场景  
[14:44.0] 而且就像刚演示的 只要  
[14:45.0] 引擎主体在 Blender 里立住了  
[14:46.5] 迁上 Three.js 网页你想怎么玩花活都行  
[14:48.0] 原本你在平面、交互网页上积累的全部创意脑洞  
[14:50.5] 如今又多了一门降维打击级三维大杀器可供调遣  
[14:54.0] 老规矩 评论区聊聊你对这套工作流的看法！  
[14:57.0] 如果想系统入手我的  
[14:58.0] Claude Code 大师课  
[15:00.0] 学更多这类硬核 AI 工程工作流  
[15:02.0] 欢迎点击置顶评论里的链接  
[15:03.0] 加入 Chase AI Plus  
[15:05.0] 那我们下期视频不见不散！  

## 二、英文口播原文（一手源 YouTube 原始语言自动字幕 en-orig）

[00:00] I'm going to teach you how to turn  
[00:01] Claude into a 3D genius with Blender,  
[00:07] Three.js, and a few smart prompts. So  
[00:10] what exactly am I showing you how to  
[00:12] build today? Well, I'm going to be  
[00:13] giving you a workflow that allows you to  
[00:15] create really complicated 3D assets  
[00:17] inside of Blender and then take those  
[00:19] assets and port them into web pages  
[00:22] using Three.js. So this isn't some  
[00:24] exercise where we're just creating  
[00:26] really cool things in Blender for the  
[00:28] sake of it. This is adding another arrow  
[00:30] in your quiver when it comes to web  
[00:32] design and being able to create some  
[00:34] really awesome assets that you normally  
[00:36] just don't see in the web design space  
[00:38] that are based in these Blender  
[00:40] creations. But creating high-end assets  
[00:43] inside of Blender using Claude can be  
[00:45] difficult. Ask anyone who's tried. But I  
[00:48] think I've cracked the code with this  
[00:50] workflow we're going to go over right  
[00:52] now. It's six total steps and here's a  
[00:54] quick overview of it. First, we're going  
[00:56] to talk about finding inspiration and  
[00:58] creating a gallery. This is pretty much  
[01:00] where we are going to set the quality  
[01:01] bar that everything we create is judged  
[01:04] against. Step two, we turn images into a  
[01:06] parts file. This is where we take one 3D  
[01:09] image and we turn it into a series of  
[01:11] flat images and assign actual values to  
[01:13] each part. How big is it? How long is  
[01:16] it? What materials are we using? What is  
[01:17] the texture going to be? Again, we are  
[01:19] essentially building our base of  
[01:20] reference materials that all our  
[01:22] creations will be judged against. In  
[01:24] step three, we begin actually building  
[01:26] in Blender with our full multi-agent  
[01:28] team. Step four, we bring in outside  
[01:31] verification agents that judge the work  
[01:33] that's been done against our parts file.  
[01:36] Step five, we begin the render process  
[01:38] and then step six, we finally begin that  
[01:40] transition from Blender into Three.js  
[01:42] and our web page. But before we jump  
[01:44] into step one, let's talk about step  
[01:46] zero, the tools you need installed to  
[01:48] get this all running. So obviously  
[01:50] you're going to need Claude code. You're  
[01:51] going to need Blender 5.2. It's open  
[01:53] source. You can just download it from  
[01:55] online. You're going to need this  
[01:56] Blender skill package. I will link this  
[01:58] repo in the  
[02:00] We will also obviously need three JS  
[02:02] installed. And lastly, we're going to  
[02:03] need the Higgs Field MCP, and that's for  
[02:05] two reasons. One, we need image  
[02:07] generation for this. In step one, as  
[02:08] you'll see, we need to create reference  
[02:09] images. Can't do that in cloud natively.  
[02:12] That's where the Higgs Field MCP comes  
[02:13] in. And secondly, we are going to need  
[02:16] it if we don't have the strongest  
[02:18] computer. For a lot of you, when it  
[02:19] comes time to actually render things in  
[02:21] Blender or use Blender itself, you might  
[02:23] just not have the hardware to do so.  
[02:25] Well, using Higgs Field MCP, we can  
[02:27] actually rent GPUs in the cloud and even  
[02:30] rent Blender Studios. So no matter what  
[02:32] sort of computer you're on, you can run  
[02:33] this. Now, if you've never installed the  
[02:35] Higgs Field MCP before, really simple.  
[02:37] You'll just head to Higgs Field, go to  
[02:38] the MCP link here up top, and then  
[02:40] follow the instructions to install it  
[02:42] inside of Cloud Code. You can just give  
[02:44] it the link and it will do it itself as  
[02:45] well. So now let's hop into step number  
[02:47] one, which is inspiration and the  
[02:49] gallery. So the first thing you want to  
[02:51] do is find inspiration. What is it you  
[02:53] actually want to create? So when I was  
[02:56] randomly on YouTube the other day, I saw  
[02:58] this video that was posted, and I  
[03:00] thought, wow, this engine looks  
[03:02] absolutely sick. Have no idea how I  
[03:05] could create this in Blender, but I bet  
[03:07] Cloud could help me. Furthermore, I  
[03:09] wonder if we could build upon what we've  
[03:11] seen here. Put our own twist on the  
[03:12] engine, change it up a little bit. What  
[03:14] if instead of one engine we had two? And  
[03:15] what if we like strapped this to a plane  
[03:17] and turned it into a whole like web page  
[03:19] concept? That's where kind of the  
[03:20] inspiration, the idea of this whole  
[03:21] video came into being. So that became  
[03:24] part of my inspiration. Your inspiration  
[03:26] can come from anywhere. It doesn't  
[03:28] necessarily have to be a Blender  
[03:29] product. Now that I have my inspiration,  
[03:32] then we move into the gallery. What is  
[03:34] my version of this thing going to be?  
[03:35] And this is where the image generation  
[03:37] comes into place. And then so a prompt  
[03:38] to help come up with some reference  
[03:39] images would look something like this.  
[03:41] You'd use the Higgs Field MCP, ask it to  
[03:44] create a number of photo real concept  
[03:46] images, and then importantly you would  
[03:48] say something like, tell me which one is  
[03:50] easiest to build from measurable parts  
[03:52] in Y. And that will make more sense in  
[03:53] part two. So I ultimately landed on this  
[03:56] image from my gallery. And then from  
[03:58] there I was like, okay, obviously I  
[04:00] don't just want to like copy what my  
[04:02] original inspiration was, which just a  
[04:03] single engine.  
[04:04] What could we do with two engines and  
[04:06] what would that look on an aircraft? So,  
[04:07] I had it create another set of images  
[04:10] before eventually landing on this open  
[04:12] spine concept that you saw earlier in  
[04:14] the intro. And so you've completed step  
[04:16] one when you have a clear set of  
[04:18] inspiration and you have some reference  
[04:20] images for what you are trying to  
[04:22] create. Then we can move into step two,  
[04:23] which is the flat views and the parts  
[04:25] file. So, we have this image, it's in  
[04:27] 3D, that's great. But that's not going  
[04:29] to help Claude a whole lot when we're  
[04:30] actually going to be going into Blender  
[04:33] and coding individual parts that are  
[04:35] like millions and millions of triangles  
[04:37] actually put together. Well, the way we  
[04:39] can help Claude do that is instead of  
[04:40] just throwing an image at it, well,  
[04:42] let's essentially break that image apart  
[04:44] into all of its component pieces, lie  
[04:46] them flat, and then assign actual values  
[04:49] to them. And so the way you would do  
[04:50] that would be to give it a prompt like  
[04:52] this to generate those flat images and  
[04:55] then another prompt telling it to write  
[04:57] parts.json. So, for here, it said one  
[05:00] entry per section of the engine. For  
[05:01] each part, give its position along the  
[05:03] axis, radii or size in meters, material  
[05:06] count, and what it attaches to. Give  
[05:08] each section an envelope and must stay  
[05:10] inside and where the views disagree,  
[05:12] pick one and say so. From there, Claude  
[05:14] will create a JSON file that lists all  
[05:17] of the numbers, all of the arithmetic  
[05:18] assigned to each and every part. And  
[05:21] once Claude has created that JSON file,  
[05:22] then we want another agent to come in  
[05:24] and actually verify that these numbers  
[05:25] make sense. So, that prompt will look  
[05:27] something like this. Spin up another  
[05:29] sub-agent, have it take a look at our  
[05:31] parts.json by arithmetic only. Does  
[05:34] every part fit inside its envelope? Do  
[05:36] neighbors overlap? etc. etc. This allows  
[05:39] Claude and us to get a really good  
[05:41] handle on what's going on on the math  
[05:43] side of the equation with what we're  
[05:44] going to have it create in Blender  
[05:46] before we actually start creating things  
[05:48] inside of Blender. Now, once you have  
[05:49] the parts.json all completed, it's been  
[05:51] verified with that agent, then we can  
[05:52] move into step three, which is the  
[05:54] actual build phase. Now, there's two  
[05:56] ways to build with Blender. You can  
[05:58] either use the Blender MCP or you can  
[06:00] just have Claude control Blender via  
[06:03] Python scripts. So, that was just all  
[06:05] happening handslessly. don't see it.  
[06:06] It's totally invisible. I tend to always  
[06:07] just use it in Python scripts. Some  
[06:09] people use the MCP.  
[06:11] I think the Python scripts just tend to  
[06:12] be faster in general. So if you don't  
[06:14] tell it to do anything, it's just going  
[06:15] to do it that way. Now this is the part  
[06:16] where your computer hardware kind of  
[06:18] comes into play. If you have a very  
[06:21] low-grade laptop or a pretty weak  
[06:23] desktop, you might not be able to run  
[06:25] all these Blender things efficiently on  
[06:27] your machine. In that case, this is  
[06:29] where Hops Field MCP can also come into  
[06:31] play. It has a GPU part picker and  
[06:33] within that is a Blender studio. So if  
[06:36] you have some like really rough hardware  
[06:38] from this point forward, you can just  
[06:39] tell the Hops Field MCP, hey, can I use  
[06:41] the GPU picker and you can start  
[06:43] offloading all this stuff to the cloud.  
[06:45] So how should you structure your cloud  
[06:47] agent setup when you're building  
[06:48] something this complicated? Like I said,  
[06:49] this was like 3 million triangles, over  
[06:51] 200 parts. The nozzle alone had 145  
[06:54] parts. Is this a job for one agent? I  
[06:57] would argue no and that's not how I did  
[06:59] it here. Instead, I used Fable 5.2 as an  
[07:01] orchestrator and underneath that it  
[07:04] controlled six Opus 5.5 sub agents. Each  
[07:07] of these sub agents was given a specific  
[07:10] section of the engine to work on and  
[07:13] each part corresponded to a specific  
[07:15] Python file which was built based on  
[07:18] that JSON parts file we built earlier.  
[07:21] Remember all that arithmetic and math  
[07:22] breaking down what the heck is going on  
[07:24] for each part based on its texture, its  
[07:27] length, its width, all that. And so an  
[07:28] example prompt to one of these sub  
[07:30] agents looked just like this. Build this  
[07:33] parts.py from parts.json.  
[07:35] I want you to do six pipe pass tubes, on  
[07:38] and on and on. Now I didn't come up with  
[07:40] those prompts. That's what the Fable 5.2  
[07:42] orchestrator agent was sending down to  
[07:44] its little minions. And from there, each  
[07:46] builder got to work in parallel on this  
[07:49] engine. But if we had just left Claude  
[07:51] and all of its Opus sub agents to their  
[07:52] own devices, we would have had a pretty  
[07:54] weak output, which is why step four was  
[07:56] so important where we brought in the  
[07:58] blind judges, 28 of them in fact. So we  
[08:01] had 28 sub agents at some point in time  
[08:04] take a look at the Opus sub agents work  
[08:07] and it was looking at two things. One,  
[08:08] does the math line up? It looked at the  
[08:10] code, looked at the parts.json, and it  
[08:12] was like, here's what you created. Are  
[08:14] parts like bumping into each other? Is  
[08:16] this actually floating in space? Does  
[08:17] this make sense purely in terms of the  
[08:19] math? If not, you need to redo it. And  
[08:21] then it also took a look at screenshots.  
[08:23] So then it actually took a screenshot of  
[08:25] what it was building, and it compared it  
[08:27] against our original inspiration image.  
[08:30] Remember that super cool engine we saw  
[08:32] there? And it asked itself which one of  
[08:34] these was done by a professional. And  
[08:36] then it also asked how are you sure  
[08:38] which one was done by the professional  
[08:40] and what three things gave it away. It  
[08:42] was through this process that each Opus  
[08:45] 5.5 subagents that was working on a  
[08:47] specific piece was able to refine its  
[08:49] work and get us to a really good place.  
[08:51] And so the lesson to take away here is  
[08:53] you need verification agents that are  
[08:55] running completely blind, so they're on  
[08:56] their own context. They haven't been  
[08:58] part of the conversation. And two, you  
[08:59] need some sort of clear reference to  
[09:02] compare your  
[09:04] asset against, whether A, that's just  
[09:06] purely the code, the math, or B, some  
[09:07] sort of screenshot, ideally both. Now,  
[09:09] once you pass the verification agent  
[09:12] gauntlet, then we move into step five,  
[09:13] which is where we render everything.  
[09:15] This is also where we add the lights,  
[09:17] the flames, all the cool effects. Again,  
[09:19] this becomes a question of hardware. Can  
[09:22] you render this on your computer? Is it  
[09:24] strong enough? If not, just like we  
[09:26] talked about earlier with the Blender  
[09:27] Studio, this is where you bring in the  
[09:29] Fields MCP and the GPU picker. There is  
[09:33] a fleet of GPUs you can choose from, and  
[09:35] you can see them all right here along  
[09:37] with the corresponding credits it costs  
[09:39] to run them. In my instance, I kind of  
[09:41] went all out. At just under 700 credits,  
[09:43] I rented eight boxes for a little over  
[09:45] an hour to speed up this process. And  
[09:47] I'm someone with a pretty powerful rig.  
[09:49] Like I have a 5090 on my desktop, and I  
[09:51] still got a ton of use out of this. And  
[09:52] at this point, we're kind of complete  
[09:54] with the Blender process. And now it's a  
[09:56] question of how do you want to port  
[09:57] this? I've done videos in the past  
[09:59] showing how you can take Blender and  
[10:01] port it into something like Unreal  
[10:02] Engine. But I think a really cool use  
[10:04] case is bringing it into your websites.  
[10:06] Now, we can't just like take this exact  
[10:08] Blender asset and throw it on there,  
[10:10] But, we can take a Blender asset and  
[10:12] essentially port it into Three.js. That  
[10:14] being said, when we bring something this  
[10:16] complicated into Three.js, we there's  
[10:17] some questions we have to answer and  
[10:19] it's really like how complicated do you  
[10:21] want to make it? Like I said, this  
[10:22] Blender object was essentially 3 million  
[10:25] little triangles all put together. Well,  
[10:27] is 3 million triangles on a web page  
[10:29] going to be a great user experience?  
[10:31] Maybe, maybe not. So, you have to kind  
[10:33] of ask yourself how much do you want to  
[10:35] dilute this? You can see here on the  
[10:36] screen the comparison between all three  
[10:38] of them, a Blender version, a heavy  
[10:40] Three.js version with way more  
[10:42] triangles, about 2 million, and then a  
[10:43] light version with significantly less  
[10:45] triangles. And you can kind of see the  
[10:47] fidelity difference. Now, in order to  
[10:48] port something like this into Three.js  
[10:50] into a web page, you can use a prompt  
[10:52] like this, basically, hey, cut this down  
[10:54] into a browser inside of Three.js. But,  
[10:56] I'm also going to hand you this skill  
[10:58] and this GitHub repo that will also walk  
[11:01] you through the process and has been  
[11:02] trained on how I do it and sort of  
[11:03] optimized for this exact thing. And from  
[11:05] here, now you just need to figure out  
[11:07] how do you want your website to look  
[11:09] with this Three.js asset or do you want  
[11:11] to bring in some Blender stuff as well?  
[11:12] So, this is the website we ended up  
[11:14] going with. The kind of theme was like,  
[11:16] all right, we're some company that just  
[11:18] created these engines and we're kind of  
[11:19] showing them off and we're also using it  
[11:21] as kind of a recruiting thing. So, you  
[11:22] can see kind of the hero section here  
[11:24] just added a little bit of parallax and  
[11:26] I actually included like the Blender  
[11:27] video inside the hero section. So, if I  
[11:30] click this, we can actually see it light  
[11:32] up and hear it.  
[11:45] So, that's pretty sick. As we scroll  
[11:47] down, we can also see this transition,  
[11:50] you know, from hey, this is the actual  
[11:51] Blender screenshot to like now this is  
[11:53] something that's Three.js. Like this is  
[11:55] Three.js. You can see I can manipulate  
[11:57] it. I can uh zoom in. We can kind of see  
[12:00] everything here. We can mess with it by  
[12:02] section versus blueprint versus part,  
[12:05] right? Again, those are essentially  
[12:06] mimicking all the individual parts  
[12:08] inside of Blender. As I come down here,  
[12:10] again, here's the engine that we can of  
[12:12] split apart. Again, really freaking  
[12:15] sick. Uh as I click each section, gives  
[12:18] me some information about it, which is  
[12:20] awesome. And then I can just continue  
[12:22] scrolling down. It's like, oh, here's  
[12:23] the program. Here's kind of the numbers.  
[12:26] Here's, you know, our fake timeline for  
[12:27] our company. Yeah. And so you can kind  
[12:30] of like make this as cool and as  
[12:32] complicated as you want. So I definitely  
[12:35] for this one wanted to show off kind of  
[12:36] the complexity of all this stuff. So I  
[12:38] was like, hey, like for this website,  
[12:40] like really lean into sort of everything  
[12:42] we did here on Blender. Like let me be  
[12:43] able to see all the different cross  
[12:44] section stuff. Let me go like pretty  
[12:46] deep into this. Um and then down here  
[12:48] especially as it rips apart, you can  
[12:50] kind of see again, this was like this is  
[12:51] like the dumbed down version compared to  
[12:53] what we had in Blender. You know, this  
[12:54] is like half as many like little  
[12:57] triangles there making it all up. But  
[12:59] pretty awesome. If you kind of just like  
[13:01] just wanted to make this from three.js  
[13:02] without the Blender setup from the  
[13:03] beginning, would be a little bit more  
[13:05] difficult. Would really have to massage  
[13:06] that prompt. To wrap it up, let's talk  
[13:08] about some of the numbers. So in terms  
[13:09] of the build, parts per engine 252,  
[13:12] triangles per engine like I talked about  
[13:13] about 3 million. For the whole jet  
[13:15] scene, 6.7 million, 650 objects, 109  
[13:19] materials. In terms of total cost, not  
[13:21] going to lie, relatively expensive. If  
[13:23] this was purely through API cost, this  
[13:25] would have run about $776.  
[13:29] Now in terms of total usage, it was  
[13:31] about, you know, on the Claude Max 20  
[13:34] plan, about 20% of my weekly usage came  
[13:37] from this entire project. And on the  
[13:38] Higgs field side, I used about 2,900  
[13:41] credits to push as much work as I could  
[13:43] onto their GPUs in the cloud. So that is  
[13:46] my workflow for turning Claude into a 3D  
[13:49] genius when it comes to things like  
[13:51] Blender and importing it into three.js.  
[13:53] I think this Blender stuff is just super  
[13:54] cool. Done a couple videos on it now cuz  
[13:57] it's just a space that like we just  
[13:58] couldn't play in  
[14:00] a few months ago. Like it's very  
[14:01] complicated. Sure, it's open source.  
[14:02] Sure, you can learn it, but you would  
[14:03] need to spend a ton of time to get even  
[14:06] close to what people who have spent  
[14:08] years practicing this thing could get  
[14:10] to. And now  
[14:12] if you have a workflow and you have some  
[14:13] good references and you build a system  
[14:16] where AI sure is going to attempt to  
[14:18] build something, but we have outside  
[14:19] agents that come in and say like, hey,  
[14:21] you built A, but we're supposed to be at  
[14:23] B.  
[14:24] You need to redo it. That's really what  
[14:26] is going to get you a place that looks  
[14:28] good. If you try to one shot these  
[14:29] things,  
[14:30] it's just not going to happen. Like get  
[14:31] that idea completely out of your system.  
[14:33] You will not one shot these complicated  
[14:34] things  
[14:35] unless you find some skill out there  
[14:37] that's like some very very like specific  
[14:40] builds. But I think something like this  
[14:42] can be really adapted to anything. And  
[14:43] like you saw once it's in Blender, you  
[14:45] can kind of do whatever you want on the  
[14:46] 3js web page side. Like  
[14:48] all the web design creativity you would  
[14:50] ever use just now has one additional  
[14:52] tool to play around with. So  
[14:55] as always, let me know what you thought  
[14:56] about this one. If you want to get your  
[14:57] hands on my cloud code master class  
[14:59] where you can learn about more stuff  
[15:00] like this, you can find that inside of  
[15:01] Chase AI plus. I'll put a link to that  
[15:03] down in the pinned comment. Besides  
[15:05] that, I'll see you around.  

## 三、画面上出现的提示词原文（逐字抄录）

### 画面提示词卡「the gallery prompt · Claude Code + Higgsfield MCP」（03:39）

```text
Make 8 photoreal concept images of an original,
fictional jet engine on a test stand in a dark
hangar. Keep the camera, light and level of detail
the same in all eight. Change one big idea per
image (the frame, the stand, how the tubes run).
No text, no logos.

Then tell me which one is easiest to build
from measurable parts, and why.
```

### 画面提示词卡「1 · the flat views · the Blender skill, step 2」（04:50）

```text
Front, side, top and rear of the pick, plus
close-ups of the busiest areas, generated from
the picked concept image: ask for orthographic,
flat-on views with no perspective, the whole
object in frame, a plain background, all at the
same scale.
```

### 画面提示词卡「2 · the parts file · Claude Code」（04:56）

```text
From these flat views, write parts.json: one entry per section of the engine.
For each part give its position along the axis, radii or sizes in metres,
material, count, and what it attaches to. Give each section an envelope it
must stay inside. Where the views disagree, pick one and say so.
```

### 画面提示词卡「the check · a fresh sub-agent」（05:26）

```text
You built nothing here. Check parts.json by
arithmetic only: does every part fit inside its
envelope, do neighbours overlap, does everything
that should touch actually touch? List every
problem with the numbers.
```

### 画面任务单「the tubes builder's brief, shortened · written by the lead」（07:28）

```text
Build parts/30_tubes.py from parts.json. Six bypass
tubes at 60-degree steps: each starts on its manifold
stub, runs straight from x 0.565 to 1.385 at radius
0.065, has two bolted flanges, a six-fold bellows joint
and three clamps. Make each tube slightly different: six
identical tubes look fake. Stay inside your envelope and
clear of the frame braces above. Render a preview,
compare it with the reference, fix it, three rounds at
most, then report your counts.
```

### 画面提示词卡「the blind judge's prompt · fresh agent · example」（08:32）

```text
Two artists each made a 22-second shot of a jet engine
test. One is an established professional; you are not
told which. Here is every second of both, side by side,
as A and B. Which is the professional's, how sure
are you, and what three things give the weaker one away?
```

### 画面提示词卡「the prompt · Claude Code, beside the .blend」（10:51）

```text
Cut this engine down for a browser, but hold the look:
remove only what can't be seen, bake each section's real
materials into textures, keep one named piece per section,
and render the original and the web version side by side
from the same camera so I can see what was lost.
```

### 其他画面文字（非提示词，供核对）

- 02:42 屏幕上的安装指令：`Install the Higgsfield MCP for me: https://higgsfield.ai/mcp`
- 05:24 校验结果：`review/parts-check.md · finding 1 of 14 · before any part was built` — “Nozzle carrier ring sits ahead of the pivot and hits fixed parts when steered (serious)”
- 07:00 分工图：`the lead · orchestrator — Fable 5.2 — writes the briefs, never models`；`every builder reads parts.json — its section's envelope, parts, sizes`；`builders · Opus 5.5, one per section`：10 core / 15 internals / 20 frame / 30 tubes / 40 systems / 50 nozzle
- 08:42 盲审意见：「The plumes are glowing rods, not fire.」「Looks like placeholder geometry.」「The fire does not own the room.」；最终轮 `7 against 5`
- 10:57 屏幕显示仓库 `github.com/cth9191/blender-to-web · public, MIT licence`
