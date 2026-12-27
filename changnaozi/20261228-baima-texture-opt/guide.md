# 程序化材质把 4K 石板贴图压到 85KB - 抖音

## 一句话定位

白马（屏上品牌「妙游社」）2026-12-27 的 110 秒开源实测合集，共 4 个项目。Keith 要的「贴图优化」对应第 1 段：Matsynth（现已改名 MapSynth）不存照片扫描，而是把石板路面扫描「描」成一份很小的结构数据，需要时再按任意分辨率重新画出来。后三段是纯代码二次元角色 anime-pilot、去 VAE 的神经渲染 PixRenderer、国产 Rust 引擎 OP Nova 星启。

来源：https://www.douyin.com/video/7723817197860179219 ，作品 id 7723817197860179219。分享文案在「国产开源A...」处截断，页面完整文案已补全，见 transcript.md。

这是**新作品**，不是 2026-12-16 那条白马「3个免费开源AI实测」（作品 id 7719529216575819050，Sculta / MOV2RIG / MotionBricks）。同一作者，不同作品。

## 4K 贴图怎么缩到 85KB

视频本身**没有演示操作步骤，也没有给出命令**。画面是左右对比滑块：左边标「Scan, 1k」，右边标「Fully live」。做法来自仓库 README，不是口播里的教程。

仓库现在的名字是 MapSynth。视频和屏上写的 github.com/xirtus/Matsynth 会 301 跳到 https://github.com/xirtus/Mapsynth 。README 写明：Formerly Matsynth，改名是因为 Hugging Face 上已有一个同名的 PBR 材质数据集 MatSynth，两者无关。许可 MPL-2.0，与屏上「MPL-2.0」一致（已核对仓库 license 字段）。

README「Tracing: a scan kept as a drawing」原文要点（仓库说法，未在本机跑）：

- `trace.rs` 对扫描的 PBR 材质做类似「把照片描成矢量图」的事。
- 它找出路面上的每一块石头，保存轮廓（从中心向外的 64 个距离）、石头的朝向、两张柔和的颜色网格（一张给石头，一张给缝隙/底床），以及每块石头的颗粒强度。
- 原句：「a square metre of granite setts weighs 85 KB, where the 4k scan it came from weighs 28 MB.」即一平方米花岗岩铺石的描摹结果 85 KB，来源 4K 扫描 28 MB。
- 这和口播「二十八兆石板贴图压缩成八十五KB程序结构数据」对得上。**已核对：数字出现在仓库 README，不只是作者口播。** 没有下载样本文件去称重。

三种画法（README）：

1. **Baked（推荐）**：加载关卡时用 `bake` 生成普通压缩贴图，任意尺寸。绘制成本和普通贴图一样。
2. **Baked with grain**：再加三张小的颗粒贴图，补上比一个纹素更细的颗粒，只在离相机几步之内起作用；石头边缘在那里也保持清晰。
3. **Live**：`trace_look` 每个像素直接从描摹数据算，不依赖烘焙贴图。最清晰、最省内存、最慢。画面右侧「Fully live」对应这一档。

限制（README，属于坑）：

- 描摹会丢掉落叶、苔藓丛，以及任何既不是石头也不是底床的东西。
- 只适用于铺好的石头，画面里大约要有六到十四块；树皮、草地没有可描的轮廓。
- 所以它不是「任意 4K 贴图都能压到 85KB」的通用压缩器。

另一条路线是程序化「生长」，不是描扫描：模拟树皮开裂、落叶腐烂、岩石节理风化，再烘焙成 albedo、OpenGL normal、roughness、height。README 对比表写的是四种表面的照片扫描 11.0 MB（1k JPEG）对 MapSynth 的 92 KB Rust 与拟合曲线，分辨率可到 4k 以上，可平铺。这组 11.0 MB / 92 KB **不是**视频里的 28 MB / 85 KB，不要混用。

## 上手顺序

以下命令来自仓库文档，本次没有安装、没有运行。

1. 先确认素材是铺石/石板。不是这类表面，85 KB 这条路不适用。
2. 准备 Rust（Cargo.toml 写 rust-version 1.95）并克隆 https://github.com/xirtus/Mapsynth 。
3. 描一张自己的铺石扫描。README 的库调用是：

```rust
let (drawing, _) = trace(&Scan::load(dir, "my_setts", 1.0)?, 128); // needs the 4k jpgs
std::fs::write("my_setts.trace", drawing.pack())?;
```

   示例程序的用法写在 `examples/trace.rs` 注释里：`trace DIR STEM METRES OUT.png`，会把识别到的石头轮廓画出来。

4. 进引擎优先用 Baked：

```rust
let press = Press::new(&device);                     // feature `gpu`
let recipe = press.load(&device, &queue, &drawing);
let maps = press.bake(&device, &queue, &recipe, 1024); // BC3 + BC5 + BC1, all mip levels
```

   GPU 相关功能默认关闭，要开 feature `gpu`。生成器本身不需要 GPU。

5. 如果要的是树皮、林地、岩壁、泥地，而不是铺石，改用预设生长，而不是 trace：

```sh
cargo run --release -- gen --out out/ [--size 2048] [--seed 7] [--mats bark,rock_face]
cargo run --release -- list
cargo run --release -- preset pine_bark --size 2048 --out out/
```

   `gen` 按 Poly Haven 的文件名写出 `_diff`、`_nor_gl`、`_rough`、`_disp`，引擎可以按路径把扫描换成生成图。

6. 对比滑块只说明近看右侧更清楚。README 对生长材质的诚实说明是：森林观看距离能站住，手臂距离上树皮鳞片、草叶和岩石节理仍看得出是合成的。

## 屏幕文字与提示词

抖音画面上**没有出现可复制的提示词，也没有安装命令**。屏上与本条相关的原文：

- 封面：「今日4个开源3D硬核神器·全部开源可查」「85KB无限贴图·纯代码少女·国产AI引擎」「Matsynth + anime-pilot + PixRenderer + OP Nova」「全开源实测」
- 第 1 段：「01/92.8万看·Matsynth纯Rust无限放大PBR材质」「@andreasxirtus · github.com/xirtus/Matsynth · MPL-2.0」「4K贴图变85KB 程序数据，镜头贴脸越放大越清晰」「28MB→85KB」「纯Rust开源材质引擎，左图扫描糊成马赛克，右图砂砾颗粒根根分明」
- 第 2 段：「02/18.1万看·Clay Engine + anime-pilot纯代码二次元角色」「@andrew_dizenzo · github.com/andrewtdiz/anime-pilot」「没开 Blender 没画贴图，Opus 5.6 纯代码打印女飞行员」「零3D软件」「左侧跑代码右侧长发丝与骨骼，着色器实时算眼美瞳，支持导出 GLB」
- 第 3 段：「03/论文代码权重全开源·PixRenderer去VAE实时神经渲染」「@Enderfga · github.com/Enderfga/PixRenderer」「25.65 FPS」「灰盒与线稿实时变写实大片，去掉VAE显存直降46%」「5B开源模型流式输出720p，单张24G显卡即可跑通流式推理」
- 第 4 段：「04/国产MIT开源·OP Nova星启AI原生游戏引擎」「@FiniYang · github.com/zSeven-W/op-nova · 比Godot快32.8%」「Rust引擎同场实测180帧压过Godot，AI直接替人测数值」「一键导出7端含微信小游戏，Codex调CLI/MCP跑49轮自动找最优解」

anime-pilot 仓库里有当初的提示词，**不在抖音画面上**。`prompt/README.md` 写：2026-12-24 发给 Claude Code 的原话，之后还有很多轮反馈。原文：

> ok now make this character in like a different scene with like a metal floor with screen space reflections and like a space-themed spaceship with like a cool stary sky outside with galaxies and like earth in the near distance
>
> use other sub-agents as needed to implement the environment and the background. you can also use multiple sub-agents to focus on the details of the character as you need to separate them out

附件是场景图和 `character-reference.zip`（正、侧、背和头部四向）。仓库说只收了角色，没有飞船。

## 纯代码造动漫女主

- 仓库：https://github.com/andrewtdiz/anime-pilot ，描述「An anime character built from code in Clay Engine」，MIT（参考图除外）。已打开核对，存在。
- 口播：第二个、十八万浏览、anime-pilot；全程没碰 Blender，也没画一张贴图；Opus 5.6 靠 Clay Engine 和着色器公式；发丝、骨骼、会眨眼反光的动漫大眼；走过飞船走廊；烘焙成标准 GLB。
- 屏上浏览量写「18.1万看」，口播说「十八万」。这是屏上/口播口径，没有核对是哪个平台的浏览。
- README 核对到的事实：角色完全由代码生成，仓库里没有模型文件；Clay 0.5.8；`clay run` 第一次会烘焙出 `assets/models/pilot.glb`（15 MB）再打开预览。身体、脸、头发和衣服由从设定图上量出的数字表计算，253,000 三角形。眼睛由着色器按曲线画，近看仍清晰，会眨眼，并随视角反光。
- 需要修正的口径：README 写明外套褶皱、腰带和裤子上的印花是 `assets/textures/` 里的三张小图，其中两张由 `tools/` 的 Python/Pillow 脚本画出，第三张是徽章。所以「没画一张贴图」不能理解成仓库里完全没有图片。眼睛本身是着色器，不是贴图。
- 模型名：屏上和口播是 Opus 5.6。仓库提示词页写的是发给 Claude Code，没有写 Opus 5.6。两边不一致，未再核实。
- 仓库带 Claude Code 技能 `.claude/skills/anime-character-in-code/`。未安装、未运行。
- 官方文案说「四视图」。仓库有四向设定图，成片里也能看到代码和角色并排。

## 国产开源

- 仓库：https://github.com/ZSeven-W/op-nova ，OP Nova · 星启，MIT。已核对 license 为 MIT。
- 口播：华人团队刚 MIT 开源的 AI 原生 Rust 引擎；同台 M2 Pro 跑《第七泊位》弹道实机；左边星启 180.6 帧，比右边 Godot 4.7.2 快了三成多；一键导微信小游戏等七端；给 Codex 开了 CLI 和 MCP；自动跑四十九轮战斗，把大招伤害卡在 21 点通关。
- 屏上对比表（看图核对）：OP Nova 平均帧率 180.6，1% low 77.5，P95 帧时 8.5 ms，CPU 26.3%，内存峰值 0.93 GiB；Godot 4.7.2 平均 136.0，1% low 75.3，P95 9.6 ms，CPU 39.3%，内存峰值 0.97 GiB。180.6 / 136.0 − 1 ≈ 32.8%，和「快32.8%」对得上，这是用屏上两个平均帧率算出来的，不是另一次独立测试。
- 表下注释：全片逐帧测试三轮；数据包含 3D 绘制和读回，不含游戏逻辑、HUD 和编码；单核 CPU 满载记为 100%。场景标注 M2 Pro / Metal / 1920×1080，同一场景与弹道，4× MSAA，2048 阴影贴图。
- 仓库里公开的 `benchmarks/field/README.md` 是另一项测试：写明是离屏处理能力，不能外推到显示器帧率、任意 3D 游戏或整个引擎；其中 Godot 侧禁用了 3D。**没有在该文件里找到 180.6、136.0 或 32.8%。** 因此 3D 对比数字目前只核对到视频画面，没有核对到仓库里的同一组 3D 数据。
- 「七端」「49 轮」「21 点」只在口播/屏上出现，本次没有在 README 里逐项核对。README 能核对的是：MIT、Rust、CLI 和 16 个 MCP 工具、可打包微信小程序和微信小游戏等目标。
- 「国产」是视频标题和分段标题的说法。

## PixRenderer（第三段，简记）

- 仓库：https://github.com/Enderfga/PixRenderer ，代码和权重 Apache 2.0。
- 口播：论文、代码和权重一次放出；推理阶段砍掉传统 3D VAE；灰盒、语义图或动作骨架以 25.65 帧流式渲成写实视频；峰值显存比同级方案直降 46%；24G 显存能跑流式版；满帧仍要双卡工作站。
- README 核对：基于 Wan2.2-TI2V-5B，推理不用 VAE；流式比同模型加 3D VAE 快 2.1 倍、省 46% 内存；流式需要 CUDA 24 GB，离线模型 32 GB。并写明：论文里 25.65 FPS 背后的双卡、8-bit 权重引擎**还不在这次发布里**。这和口播「满帧仍要双卡工作站」方向一致，但当前公开版本不能直接当成已经能跑出 25.65 FPS。

## 坑

- 85 KB 针对的是铺石扫描的描摹数据，不是任意贴图的压缩比。树皮、草地不适用。
- 仓库已从 Matsynth 改名 MapSynth，旧链接会跳转。不要和 Hugging Face 数据集 MatSynth 搞混。
- 画面左侧标签是「Scan, 1k」，体积口径却是 4K 扫描 28 MB。对比画面的显示分辨率和体积口径不是同一件事。
- 视频没有给操作步骤。命令全部来自仓库，且本次未运行。
- 「没画一张贴图」与 anime-pilot 仓库里的三张小纹理不完全一致。
- 25.65 FPS 的双卡引擎，仓库写明尚未包含在当前发布中。
- OP Nova 的 32.8% 是视频里的 3D 对比；仓库公开 benchmark 文档是另一项、且声明不能外推到任意 3D 游戏。

## 相关链接

- 本条抖音：https://www.douyin.com/video/7723817197860179219
- MapSynth（原 Matsynth）：https://github.com/xirtus/Mapsynth （https://github.com/xirtus/Matsynth 跳转到此）
- anime-pilot：https://github.com/andrewtdiz/anime-pilot
- PixRenderer：https://github.com/Enderfga/PixRenderer
- OP Nova 星启：https://github.com/ZSeven-W/op-nova
- 旧作（不同作品）：作品 id 7719529216575819050
