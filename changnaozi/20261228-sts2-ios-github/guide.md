# 杀戮尖塔 2 的 iPhone 原生移植工具链 - GitHub

作者/组织：jhaizhou-ops  
平台：GitHub  
原仓库名：jhaizhou-ops/sts2-ios  
源链接：[https://github.com/jhaizhou-ops/sts2-ios](https://github.com/jhaizhou-ops/sts2-ios)  
许可证：GitHub 的 license 字段为 NOASSERTION；仓库 LICENSE 文件是 MIT License，README 写明原创工具、补丁与文档以 MIT 发布，不涉及游戏本身和第三方专有库  
主要语言：C#  
版本：没有 releases，也没有 tags；main 分支最新提交 be11442，2026-07-15 15:36（Asia/Shanghai），提交说明「fix: 通读修复主流程断点 + 几处装机坑；仓库改名 sts2-ios」  
核对时间：2026-12-28（Asia/Shanghai），当时 130 星、44 fork  
说明：仓库说明，无口播，不写逐字稿。内容依据仓库 `README.md`、`AGENTS.md`、LICENSE 与 GitHub 元数据整理。  
弱网离线版 `.md`：[攻略](https://cdn.jsdelivr.net/gh/keithhegit/piclist-cdn@master/changnaozi/20261228-sts2-ios-github/guide.md)

## 攻略摘要

### 一句话定位

sts2-ios 是一套开源工具链、补丁与移植说明，用来把你自己拥有的 Steam 版《杀戮尖塔 2》搬到 iPhone 上原生运行，非串流、非模拟器。

### 它是什么 / 不是什么

- 是：Mono.Cecil 静态织入器（把移植补丁织进你自己的游戏 dll）、iOS 移植补丁源码、iOS 构建工程（NativeAOT 导出契约、pck 处理脚本）和移植技术文档。
- 不是：不是游戏本体、破解版或免费获取游戏的途径，不是反编译的游戏源码，也不包含 FMOD、Spine 等第三方专有库和游戏资产。
- 本仓库不含游戏本体。使用者需自备正版 Slay the Spire 2（Steam）。
- 与 MegaCrit 无任何关联、未获其背书。
- 技术上，iOS 禁止 JIT，运行时打补丁的方案不可用，所以改用 Mono.Cecil 在编译期把补丁静态织进游戏程序集，再用 NativeAOT 把织入后的 `sts2.dll` 提前编译成 iOS 原生库 `sts2.framework`，顺着 Godot 官方 iOS 导出流程插入替换点。
- 移植附带的手机端增强：四倍速、一键重开、时光回溯 / 快照、选牌 AI 助手、双端存档同步。README 写明这些补丁只读游戏状态、不改战斗数值。

### 支持平台与版本

- 目标设备：iPhone。
- 构建必须 macOS：Xcode、Godot iOS 导出、NativeAOT 编 ios-arm64、编 FMOD/Spine 的 iOS 库、首次签名都是 macOS 独占，没有 Windows 路径。没有 Mac 时见 `docs/BUILD_WITHOUT_MAC.md`（租云 Mac / GitHub Actions）。
- 安装和永久续签跨平台：iLoader（Windows/macOS/Linux）加 SideStore、LocalDevVPN，不需要 Mac。
- 存档迁移 / 同步：仓库脚本是 macOS（`devicectl`）；Windows/Linux 可用 pymobiledevice3 或 iMazing/3uTools，见 `docs/SAVE_SYNC.md`。
- 依赖版本（README 与 `AGENTS.md`）：.NET 9 SDK、Godot 4.5.1 (mono)；第三方库 FMOD 2.03、Spine 4.2，官方地址见 `docs/THIRD_PARTY_LIBS.md`。
- 仓库没有发布版本号。

### 上手顺序

README 的用法是：把仓库交给 AI 编码助手（Claude Code / Cursor 等），让它读 `AGENTS.md`。`AGENTS.md` 是从环境检查、填配置、一键构建到签名装机的 runbook。下面的步骤和命令来自 `AGENTS.md`：

1. 检查环境：macOS + Xcode、.NET 9 SDK、Godot 4.5.1 mono 及同版本 iOS 导出模板、自己的正版游戏、Spine 与 FMOD 的 iOS 库。
2. 填配置：`cp ios-export/config.example.sh ios-export/config.sh`，填入自己的签名身份。取值命令：`security find-identity -v -p codesigning`、`xcrun devicectl list devices`。
3. 一键构建：`bash ios-export/build-ios.sh`。顺序是织入、组装托管依赖、放 GDExtension iOS 库、NativeAOT、Godot 导出 Xcode 工程，再做 pck 处理并写内存 entitlement。
4. 首次 Xcode 构建 + 签名：打开 `ios-export/build/StS2.xcodeproj`，选团队并勾自动签名，加 Increased Memory capability，连上 iPhone 点 Run。这一步装上的是空壳基座，还不是游戏。
5. 装瘦身版并推素材包，顺序不能反：先 `bash ios-export/deploy-slim.sh`，再 `bash ios-export/push-pck.sh`。两步都完成后启动才有游戏内容。

### 要求与限制

- 一台 Mac + Xcode；免费 Apple ID 可用，7 天签名周期。
- 自备正版游戏文件，以及 FMOD iOS SDK、Spine 运行时 iOS 库（仓库不转发二进制）。
- 构建需要 Mac 一次；之后的安装、续签、存档，Windows 用户都能自理。

### 坑

- 装机必须覆盖安装，绝不 uninstall，否则会清空 App 的存档容器。增量更新用 `deploy-slim.sh`。
- 签名身份等个人值只进 `ios-export/config.sh`（已被 .gitignore 忽略）。
- 免费账号命令行签不了，首次必须走 Xcode 图形界面。
- 不加 Increased Memory 会因内存超限被系统结束。
- 只跑 push-pck 而没跑 deploy-slim，App 仍读空壳，不会加载素材包。
- `config.sh` 的 `STS2_BUNDLE_ID_SIGNED` 必须是手机上实际已装 App 的 bundle，否则会推错容器。
- 想免每周插 Mac、永久续签，见 `docs/RENEWAL.md`（SideStore + LocalDevVPN + iLoader）。

### 适合谁

适合已在 Steam 拥有《杀戮尖塔 2》、有 Mac（或愿意用云 Mac）和 Apple ID、想在自己的 iPhone 上原生玩这份游戏的人，也适合交给 AI 编码助手按 `AGENTS.md` 代为执行的人。
