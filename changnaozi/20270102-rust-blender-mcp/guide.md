# Rust 版 Blender MCP：让 AI 客户端驱动 Blender - GitHub

> 来源：GitHub 仓库 [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)（作者 EL4CTEO）
> 核对日期：2027-01-02（上海时间）。依据仓库 main 分支提交 `bac19e5`（2027-01-01 06:06 上海时间）的 README、`crates/server/src/instructions.md`、工具描述、安装代码、扩展面板代码、CHANGELOG 和 GitHub Releases。
> 版本：最新发布 v0.8.0（2027-01-01 06:06 上海时间发布）。许可证 Apache-2.0。主语言 Rust。核对时约 1,954 星、150 个 fork。
> 本文是代码仓库文档整理，不是视频，没有口播逐字稿。没有实际安装或运行，下面的命令都来自仓库说明。

## 一句话定位

一个用 Rust 写的 Blender MCP 服务器。它在 Blender 里加载一个原生桥接模块，让 Claude Code 等 MCP 客户端通过 21 个带类型的工具来查看、建模、上材质、做 UV、烘焙、动画、渲染和导出。README 自称“Blender MCP, in Rust. 30x faster tool calls.”，对比对象是 mcp-for-blender 2.4.1，测试环境是同一台 Windows 11 上的 Blender 5.3；这是作者自己的测试数据。

## 适合谁

- 已经在用 Claude Code 或其他 MCP 客户端，想让 AI 直接操作 Blender 的人。
- 做游戏资产、产品渲染、3D 打印前检查的人：仓库自带这三类提示词，外加一个只读的场景审查提示词。
- 需要后台渲染、多机或远程 Blender 的人：支持无头 Blender、多实例，以及经 SSH 隧道连接远程桥接。

环境要求（README）：Windows、Linux、macOS；Blender 4.2 或更新，并建议用最新稳定版。npm 包要求 Node 18 或更新。

## 安装与连接

README 给出的三步：

```sh
npm install -g @el4cteo/rust-blender-mcp   # 或：cargo install rust-blender-mcp
rust-blender-mcp install                   # 把扩展装进 Blender
claude mcp add --scope user blender -- rust-blender-mcp
```

其他 MCP 客户端用这段 JSON 配置：

```json
{"mcpServers": {"blender": {"command": "rust-blender-mcp"}}}
```

各步实际做了什么（来自安装代码）：

1. `install` 会找到 Blender，打包扩展 zip（Python 加载器、清单和原生桥接库），再用 Blender 的 `extension install-file` 装到 `user_default` 并启用。扩展名是“Blender MCP (Rust)”，随 Blender 启动。
2. `install` 还会把可执行文件和桥接库复制到用户本地数据目录下的稳定位置，并打印这个完整路径，供注册到 MCP 客户端时使用。如果客户端找不到 `rust-blender-mcp` 命令，就改用打印出来的完整路径。
3. 用 `cargo install` 安装时只编译服务器本身；首次使用会从 GitHub Release 下载同版本的桥接库，SHA-256 校验通过才会加载。
4. 装完后打开 Blender，直接向 AI 提需求。`rust-blender-mcp doctor` 会检查 Blender、扩展是否启用、桥接库和正在运行的实例。
5. 在 Blender 的 3D 视图按 **N** 打开侧栏，选 **MCP**，可以看到桥接状态（Stopped / Waiting for your AI app / Connected）、已连接的客户端、最近调用记录（History）、进程 ID 和版本。

命令行子命令：`serve`（默认，stdio 上的 MCP 服务器）、`install`（可用 `--zip` 只导出扩展包）、`uninstall`、`doctor`、`instances`（列出运行中的 Blender）、`launch [file]`（不安装扩展就启动一个带桥接的交互式 Blender）、`call`（发送一条原始 JSON 操作，用于调试）。

### 素材库密钥（可选）

- Poly Haven 不需要密钥。
- Sketchfab 和 Poly Pizza 需要你自己的密钥：在 Blender 侧栏 **MCP > Model Libraries** 里添加。密钥保存在只有当前用户可读的文件里，不写进 Blender 偏好或 .blend。
- 也可以用参数 `--sketchfab-token` / `--polypizza-key` 或环境变量 `BMCP_SKETCHFAB_TOKEN` / `BMCP_POLYPIZZA_KEY`，它们优先于面板里保存的密钥。Sketchfab 不填 token 也能搜索，但导入需要 token。

## 21 个工具

| 类别 | 工具 | 作用（据工具描述） |
|---|---|---|
| 看 | `scene` | 场景概览：设置、集合、每个物体一行；也可管理视图层。建议从这里开始 |
| 看 | `inspect` | 只读查询：某个数据块的属性、当前 Blender 版本的 Python API 文档（`action=docs`）、网格数据 |
| 看 | `look` | 返回一张图：多角度标注图、场景相机、用户视口、剖面、图片对比等；可切换 clay、face_orientation、material_id、uv_checker、wireframe 诊断着色 |
| 看 | `measure` | 世界坐标下的空间信息：包围盒、距离、射线、重叠、剖面、摆放；`action=check` 按目标（general、game、print、scene、heavy）检查网格问题 |
| 建 | `object` | 创建基本体、灯光、相机等，变换、复制、删除、父子关系、合并、原点、集合、散布等 |
| 建 | `modifier` | 修改器栈：列出、添加、修改、应用、删除、排序；几何节点输入按名称设置 |
| 建 | `mesh_edit` | 网格处理：按距离合并、重算法线、三角化、减面、细分、体素重网格、补洞、布尔、对称、挤出、倒角等；`set_geometry` 直接用顶点和面建网格 |
| 建 | `set` | 按名称设置任意数据块的属性，是 `inspect` 的写入对应项 |
| 材质 | `material` | 用简单数值建 Principled 材质，分配、替换、贴图管理、修复导入的 FBX/OBJ 材质 |
| 材质 | `nodes` | 以 JSON 读写节点树：着色器、世界、几何节点、合成器 |
| 材质 | `uv` | 智能投影、按缝展开、各种投影、重排、对齐，以及只读的 UV 审计 |
| 材质 | `bake` | 用 Cycles 烘焙法线、AO、漫反射等，可从高模烘到低模 |
| 材质 | `assets` | 从 Poly Haven、Sketchfab、Poly Pizza 搜索并导入素材，回复里给出许可证要求的署名 |
| 动画与渲染 | `animate` | 关键帧、读取和清除动画通道、帧范围和帧率；`camera_path` 做环绕、穿越或沿曲线运动 |
| 动画与渲染 | `stage` | 一次调用布置相机、灯光、地面、色彩管理和渲染设置；可保存视点 |
| 动画与渲染 | `render` | 正式渲染：静帧或动画，后台任务可查进度、取图、取消；多相机、渲染通道；`settings`/`configure` 读写渲染配置；`post` 做后期 |
| 文件与会话 | `file` | .blend 的打开、保存、另存、副本、校验、差异等，以及导入导出（unity、unreal、godot、web、print 预设） |
| 文件与会话 | `undo` | 撤销或重做，并报告变化 |
| 文件与会话 | `session` | 管理 Blender 实例：列出、切换、启动（窗口或无头）、关闭无头实例 |
| 其他 | `exec` | 以事务方式运行 Python，失败会回滚 |
| 其他 | `batch` | 一次往返执行多步调用，默认原子执行，任一步失败全部回滚；README 写明最多 200 步 |

另外有 4 个提示词：`game_asset`、`product_render`、`print_ready`、`review_scene`；3 个资源：`blender://scene`、`blender://file`、`blender://instances`。

## 最小使用流程

按服务器发给模型的说明（`instructions.md`）整理：

1. **确认连接**：运行 `rust-blender-mcp doctor`；在 Blender 侧栏 MCP 面板看到 Connected。
2. **看现状**：让 AI 先调用 `scene` 看有什么；需要细节时用 `inspect`，需要位置关系时用 `measure`。如果没有 Blender 在运行，用 `session action=launch` 启动一个。
3. **改场景**：优先用专门工具（`object`、`set`、`modifier`、`material`、`mesh_edit`、`uv`、`nodes`、`animate`、`assets`、`file`），覆盖不到的再用 `exec`。说明建议多次小步、每步可验证，而不是一次写一大段脚本。
4. **每改一步就看**：每次有意义的修改后调用 `look`，检查比例、穿插、悬空、翻面、缺材质；用 `shading=face_orientation`、`material_id` 或 `uv_checker` 查翻面、材质分配和 UV，`labels` 标注物体名，`crop` 放大细节。发现问题就修，再看一次。
5. **出图**：用 `stage` 一次设好相机、灯光和地面，再 `render`。`render action=settings` 查看将使用的设置，`action=configure` 修改；`action=post` 对已保存的图片做降噪、调色和曝光变体，不改场景。
6. **交付前检查并导出**：`measure action=check` 按目标选 profile，用 `mesh_edit` 修复报告的问题，再 `file action=export` 用对应预设导出。

可以直接用的提示词示例（仓库原文）：

- `game_asset`：参数示例 “a wooden crate for Unity”。步骤是先看场景、按米制比例建模、原点放底部中心，每步 `look`，上材质前先 `uv method=smart`，高模到低模可烘焙，应用旋转和缩放后用 `measure action=check` profile game 检查，最后按引擎预设导出。
- `product_render`：`stage` 用 camera=iso、lighting=studio、ground=plane、engine=CYCLES、samples 约 128、分辨率 1920x1080，再用 `look view=camera shading=rendered` 判断构图和光线。
- `print_ready`：`measure action=check` profile print，按 merge、delete_loose、degenerate、fill_holes、normals 的顺序修，必要时体素重网格，复查到水密且零错误，再用 print 预设导出 STL（毫米）。
- `review_scene`：只检查不修改，按重要性列出问题，并给出修复用的工具调用。

## 选项

| 参数 | 环境变量 | 含义 |
|---|---|---|
| `--exec off\|guarded\|full` | `BMCP_EXEC` | 脚本能做什么，默认 `guarded` |
| `--read-only` | `BMCP_READ_ONLY` | 拒绝任何修改场景或写文件的操作 |
| `--blender <path>` | `BLENDER_PATH` | 指定 Blender 可执行文件 |
| `--pid <n>` | | 只连接这个 Blender 进程 |
| `--factory-startup` | `BMCP_FACTORY_STARTUP` | 服务器启动的 Blender 不加载用户插件和启动文件 |
| `--connect <host:port>` | `BMCP_CONNECT` | 通过 TCP 连接远程桥接 |
| `--token <token>` | `BMCP_TOKEN` | 远程桥接的 token（实例文件里的 `token` 字段） |
| `--tcp-listen <host:port>` | `BMCP_TCP_LISTEN` | 让服务器启动的 Blender 同时监听 TCP |

远程 Blender：桥接默认只监听本地套接字。用 `BMCP_TCP_LISTEN=127.0.0.1:19876 blender` 启动后才接受 TCP。README 要求保持在回环地址，并通过 SSH 隧道访问，因为 token 是唯一的保护，而且是明文传输：

```sh
ssh -N -L 19876:127.0.0.1:19876 render-box &
rust-blender-mcp --connect 127.0.0.1:19876 --token <token from the instance file>
```

## 限制与坑

- **更新扩展前先关 Blender**：如果有交互式 Blender 已加载桥接，`install` 会拒绝执行，因为原生模块在使用中不能替换。
- **默认 guarded 的限制**：脚本不能导入 `sys` 或 `subprocess`（`os` 只剩路径辅助函数），不能打开文件，不能重置或还原场景，不能保存文件，也不能调用会运行脚本、打开网址或退出 Blender 的操作符。0.8.0 起还拒绝 `bpy.ops.wm` 里重置、打开、还原、恢复或保存文件和偏好的操作符。读写磁盘请用 `file`、`bake`、`render` 工具。要放开需重启服务器并加 `--exec full`。
- **单位和角度**：默认单位是米，Z 向上，-Y 为正面。`object` 的旋转用角度；`set`、`animate`、`exec` 里的原始属性用弧度。
- **多实例和多代理**：每个工具都可以带 `instance`（Blender 进程 ID）。多个代理共用一个服务器时，各自启动自己的实例，并在之后每次调用都带上 `instance`。当前活动实例是所有使用者共享的；活动的 Blender 退出后，调用会失败，直到用 `session use` 或 `launch` 选另一个。`--connect` 模式只有一个 Blender，不接受 `instance`。
- **交互式会话里用户也可能在改**：`batch` 可以传 `expected_revision`（`scene` 和 `file` 会报告修订号），场景在读取后被改过就拒绝执行；`dry_run` 只校验不执行。
- **不要丢掉未保存的工作**：`file` 在有未保存修改时会拒绝打开或重置，除非明确允许。`save_copy` 做检查点而不动工作文件；`atomic=true` 让失败的保存不损坏已有文件；`file validate`（`cold_reopen=true`）验证 .blend 能在新的 Blender 里打开。
- **batch 的范围**：步骤只能是 object、set、modifier、material、mesh_edit、nodes、uv、animate、stage、scene、inspect、measure、file、exec，以及 `render` 的 settings 或 configure。
- **exec 的写法**：脚本以一个表达式结尾才能拿回它的值。不确定 API 时先用 `inspect action=docs`，它读取正在运行的 Blender 的 API。`bpy.data` 和 `bmesh` 比 `bpy.ops` 可靠。只读脚本用 `read_only=true`，因为可写调用总会把文件标记为已修改并增加一个撤销步骤。
- **npm 平台**：没有对应平台的预编译包时，npm 启动脚本会提示改用 `cargo install rust-blender-mcp`，并提醒不要用 `--omit=optional` 安装。
- **UV 审计变严**：0.7.0 起 `uv method=audit` 会报告岛内重叠和叠放的副本，以前能通过的布局现在可能被报出来。
- **导入集合**：0.7.0 起，非 .blend 文件的导入会放进指定的 `collection`；`link`、`objects`、`collections` 只对 .blend 有效。
- **形状键**：`mesh_edit op=set_geometry` 会拒绝带形状键的网格。
- 与 Blender 基金会无关联；Blender 是 Blender 基金会的商标。

## 从源码构建（可选）

```sh
cargo build --release
cargo test
cargo test --release -p rust-blender-mcp --test e2e -- --ignored   # 需要 Blender
```
