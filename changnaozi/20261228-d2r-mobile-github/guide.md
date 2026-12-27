# 暗黑破坏神 II 狱火重生移动端兼容层 - GitHub

作者/组织：jhaizhou-ops  
平台：GitHub  
原仓库名：jhaizhou-ops/d2r-mobile  
源链接：[https://github.com/jhaizhou-ops/d2r-mobile](https://github.com/jhaizhou-ops/d2r-mobile)  
许可证：MIT（GitHub 识别为 MIT，LICENSE 文件为 MIT License）  
主要语言：C  
版本：最新发布 v2.3.9，发布于 2026-12-07 22:51（Asia/Shanghai）；main 分支最新提交 13fe1ed，2026-12-07 22:49（Asia/Shanghai）  
核对时间：2026-12-28（Asia/Shanghai），当时 5519 星、1371 fork  
说明：仓库说明，无口播，不写逐字稿。内容依据仓库 `README.zh-CN.md`、LICENSE 与 GitHub 发布记录整理。  
弱网离线版 `.md`：[攻略](https://cdn.jsdelivr.net/gh/keithhegit/piclist-cdn@master/changnaozi/20261228-d2r-mobile-github/guide.md)

## 攻略摘要

### 一句话定位

D2R Mobile 是 jhaizhou-ops 开源的《暗黑破坏神 II：狱火重生》「术士君临」兼容层：用你自己购买的 Nintendo Switch 版游戏文件，让游戏在 iPhone、iPad、Mac、安卓和鸿蒙上原生运行。

### 它是什么 / 不是什么

- 是：游戏自己的 aarch64 程序直接在设备上执行，不模拟 CPU；平台服务由一个小型宿主提供，图形接口重新实现（苹果上用 Metal，安卓和鸿蒙上用 Vulkan）。整套操作按触屏重做，支持全面屏与 iPad 真全屏、手柄、省电模式、存档同步，以及中、英、西、俄、韩、葡六种语言。
- 不是：不是模拟器，也不是云游戏或串流。
- 不含、也不分发任何游戏内容。仓库里没有游戏程序、美术、文字、数据表或着色器，这些都要用你自己的游戏文件在自己的机器上做出来。
- 不支持联机，游戏完全离线运行，不需要联网账号。
- 独立的非商业项目，与暴雪娱乐、任天堂没有关联。必须拥有正版游戏，包括「术士君临」资料片。

### 支持平台与版本

- iPhone / iPad：iOS 26 起用默认构建；iOS 18 – 25 用旧接口版。
- Mac：Apple 芯片，macOS 26 及以上用默认出法；macOS 15 – 25 用旧接口出法。原生 macOS App，键盘、鼠标、手柄都能用。
- 安卓手机：ARM64，Android 12 起，Vulkan 1.1；社区移植，v2.0 起提供。
- 鸿蒙手机：HarmonyOS NEXT；社区移植，用发布页的未签名壳自己重签。README 写明鸿蒙暂时只支持游戏 1.0.34.0。
- Apple TV 4K（第三代 A15）：社区移植，开发者预览，只在作者实机上到过职业选择画面。
- 苹果设备最低要求 A14 / M1 及以后的芯片（图形层要用 Metal 3）。A13 及更早不支持。A16 及更早的机型要多做一份老机型补充包。4 GB 内存的设备内存很紧。
- 游戏版本：全面支持 Switch 版 1.0.35.0（对应 PC 版 3.4.95035）；1.0.34.0（对应 PC 版 3.3.94012）照样能用，工具按游戏文件自动认版本。其他版本会被拒绝。没有「术士君临」资料片的情况不支持、也没有验过。

### 上手顺序

先准备你自己购买的 Switch 版游戏文件：本体加「术士君临」资料片，更新到 1.0.34.0 或 1.0.35.0，准备方法见仓库的 `docs/GAME_FILES.zh-CN.md`。然后按设备选路线：

1. **iPhone / iPad，有 Apple 芯片的 Mac，最省事：用 S2Arm 一键出包（README 推荐）。** 在 Mac 上装 S2Arm，在 Xcode 里登录 Apple ID；把游戏包（.xci / .nsp）和 prod.keys 放进 S2Arm；在「导出」页勾 iPhone / iPad、点「开始导出」，确认页选「用 D2R-Mobile 方案」，做完点「装到 iPhone」。这条路目前只走通了 iOS 26 及以上；iOS 18 – 25、安卓、鸿蒙、Mac 原生版还没接进 S2Arm。
2. **iPhone / iPad，有 Mac，从源码构建：三步。**
   - 把游戏文件放进工作区（缺省 `~/dm-work`，或设 `DM_ROOT`）：`~/dm-work/data/switch/3.3.94012/Update/ExeFS/` 放 main、sdk、subsdk0，`~/dm-work/data/switch/3.3.94012/Update/RomFS/` 放 data/…。目录名固定用 3.3.94012，两版游戏都放这里。
   - 运行 `./setup.sh`，再 `source ~/dm-work/build/cache/dm/venv/bin/activate`。
   - 复制签名配置 `cp dm/ios/local.env.example dm/ios/local.env`，填 DM\_TEAM\_ID 与 DM\_BUNDLE\_ID（免费 Apple ID 另填 DM\_FREE\_ACCOUNT=1 与 DM\_IOS\_UDID），然后 `cd dm/ios && ./run.sh build`。
   - 装到手机第一次打开时，App 会要「游戏资源文件夹」，即游戏文件里的 18 个资源档案。
3. **在 Mac 上直接玩。** 同一份 `./setup.sh` 做完后，激活上面的 Python 环境，运行 `dm/tools/mac_app.sh`（macOS 26 及以上，产出 `~/dm-work/out/macapp/D2R Mobile.app`）；macOS 15 – 25 用 `DM_MAC_M3=1 dm/tools/mac_app.sh`。不需要开发者账号。
4. **安卓。** 准备游戏文件；在电脑上运行 `python3 dm/tools/d2rm_android.py <游戏文件的 Update 目录> <输出目录>` 做导入包；用 USB 把做出的 `android` 文件夹和游戏资源 `data` 文件夹拷到手机的 `Download/S2X/D2R Mobile/`；从发布页下载 `D2RMobile-android.apk` 装上，打开后允许「所有文件访问」。
5. **鸿蒙。** 需要华为开发者账号和 DevEco Studio。下载未签名壳 `D2RMobile-harmony-shell-unsigned.hap`，用自己的调试证书和 profile 重签（`hap-sign-tool sign-app`），再 `hdc install -r` 装机；在电脑上运行 `python3 dm/tools/d2rm_android.py --target ohos <游戏文件的 Update 目录> <输出目录>` 做运行包；手机上建「D2R Mobile」文件夹，`data/` 放游戏资源、`dm/` 放运行包，打开应用点「导入」。
6. **iPhone / iPad，没有 Mac。** 从发布页下载不含游戏内容的壳（`D2RMobile-shell-build-input.zip`；iOS 18 – 25 用 `D2RMobile-shell-ios18-build-input.zip`），加上自己的游戏文件，在 Windows 或 Linux 上做出安装包，再用自签工具签名装机。步骤见 `docs/NO_XCODE.zh-CN.md`。

### 要求与限制

- 签名用的 Apple 账号：付费开发者账号功能最全；免费 Apple ID 也可以，但没有 iCloud 存档同步，每 7 天要重新签名重装。
- 联机不在范围内。
- 安卓版有几处 iOS 触屏细节没做完：空技能格菜单、加点浮层、商店拖动跟手图。
- 用自签工具（Sideloadly、AltStore 等）签名装机没验过；Linux 上做包没验过（Windows 与 Mac 上验过）。
- 壳不能直接装来玩，它只是做安装包的原料。

### 坑

- `./setup.sh check` 是只读体检，会逐项报告电脑、工具、游戏文件和签名配置的状态。每次更新到新的提交后都要再跑一遍 `./setup.sh`。它会改写仓库里三个随工具指纹变化的文件（`dm/gfx/tools/dmsh_chain.lock`、`dm/gfx/nvn/dmsh_chain.h`、`dm/gfx/nvn/c1_full.tsv`），这是预期的，不要提交。
- 没有 Mac、走「壳 + 做包工具」这条路时，手机第一次启动要花约 7 分钟编译着色器（一次性）；用 Xcode 构建的包没有这一步。
- 安卓和鸿蒙的源码要与 APK / 壳是同一个发布版本；换新版本时两边一起换，存档保留。
- 核对发布附件时看到：最新发布 v2.3.9 只附带 `D2RMobile-s2arm-bundle.zip` 和 `SHA256SUMS.txt`。`D2RMobile-android.apk` 最近一次出现在 v2.3.8；`D2RMobile-harmony-shell-unsigned.hap` 最近一次出现在 v2.3.1。README 让安卓和鸿蒙用户从发布页下载这些文件，下载前要看清是哪个发布版。
- App 提示「这台设备要多做一步」（旧版本显示「暂不支持本机型」），说明是 A16 及更早的机型，缺老机型贴图包。

### 适合谁

适合已经拥有 Switch 版《暗黑破坏神 II：狱火重生》和「术士君临」资料片、想在手机、平板或 Mac 上离线原生游玩的人。iPhone / iPad 用户如果有 Apple 芯片的 Mac，README 推荐走 S2Arm 一键出包。
