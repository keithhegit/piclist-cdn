# 用 Charakuru + Codex + Tripo 把一张 OC 图做成可动 VRM 角色 - 抖音

## 一句话定位

作者八月用 Codex 驱动 Charakuru 套件，配合 Tripo AI 和 Blender MCP，把一张 OC 全身立绘做成可以预览动作、最后导出 VRM 的 3D 角色。她称这是从 0 到 1、对话级别的基础教学。

来源：抖音 @八月tryeverything，2026-10-27 11:23（Asia/Shanghai），时长 5 分 28 秒。
正式链接：https://www.douyin.com/video/7701182925781454122

## 准备（口播 + 开场 PPT）

1. 电脑上要有 agent。口播举例 Codex、workbuddy；开场 PPT 写的是 codex / workbuddy / kimi 等。作者自己用 Codex，其他 agent 她没试过，让观众自己试。
2. 电脑已安装 Blender，并且 agent 已下载、连接 Blender MCP。她说只要告诉 agent 下载路径，让它帮忙连接电脑上的 Blender MCP 即可。
3. 有一个 Tripo AI 账号。她说这个项目强依赖 Tripo AI。

画面里的项目是 https://github.com/nanocle/Charakuru 。该仓库公开可访问。视频里 Codex 下载的是 Charakuru 1.1.0；仓库当前 README 标注版本 2.0.0，步骤说明可能和视频不完全一致。

## 流程摘要（按视频顺序）

作者说模型创作一共 5 步。界面步骤栏是：图片拆分、模型生成、模型拆件、UV贴图、模型绑骨。

### 0. 把项目交给 Codex

1. 把 Charakuru 链接丢给 Codex，让它下载这个项目并做配置。
2. 让它阅读根目录，并用简体中文帮你用这套件制作角色。画面里的原话是：「请阅读根目录 AGENTS.md，使用简体中文帮助我用此套件制作角色。」
3. 把自己的 OC 图片丢给它。
4. 启动后，右边会出现 Charakuru 界面。界面会给出每一步的提示词，复制后发给 Codex 去做。

### 1. 图片拆分

1. 点「复制提示词」，发给 Codex。
2. 这一步是让 Codex 按上传的 OC 图拆分头部和身体，生成头部的四视图和身体的视图。字幕先说身体的三视图，后面又说身体的四视图。
3. 注意检查生成图。作者举例：她不需要耳朵，就让它去掉耳朵；脖子、具体服饰的问题，最好在这一步调整清楚。
4. 调整没问题后，右边 Charakuru 会给一个确认按钮。确认后会弹出「生成模型」的提示词，再发给 Codex。

### 2. 模型生成

1. 生成模型本质上是 Codex 去操作 Tripo AI：上传并生成模型。作者说它用的是 computer use。
2. 如果你自己会用 Tripo AI，可以自己上传图片再点生成。她说 agent 用 computer use 时一般很笨拙，她自己没耐心，都是直接自己上传。
3. 这一步根据第一步拆出的头部视图和身体视图，生成头和身子的基础模型。

### 3. 模型拆件

口播这里说「然后第二步是这个模型的拆件和UV贴图」，和她前面说的五步编号不一致；按界面，拆件是第三步。

1. 先完成模型的粗拆件。Codex 会生成 GLB 模型。
2. Tripo AI 支持上传 3D 模型。点「上传3D模型」，把 GLB 传上去。
3. 点「部件拆分」。不用管拆分结果，点一下拆分即可。
4. 点导出，格式选 FBX 和 Blender，然后导出。
5. 导出后发给 Codex。Codex 会把拆件结果合并、整理，分成头发、头部、躯干等零件，并对应生成这些零件的贴图参考。
6. 画面上，粗拆件要上传的是 head-segmentation.glb 和 body-segmentation.glb。

### 4. UV 贴图

1. 把对应的头发、头部、上肢、下肢文件拿去 Tripo。字幕把扩展名写成 FBS，画面上的文件是 hair-textured.fbx、head-textured.fbx、upper_body-textured.fbx、lower_body-textured.fbx。Codex 还会生成各零件前后参考图。
2. 在 Tripo 里同样点「上传3D模型」。
3. 点「智能UV」，等 UV 展开。
4. 点「纹理生成」，把前后参考图上传，再点生成纹理，得到该模型的贴图。
5. 每个零件都这样做。
6. 全部完成后，把 zip 再丢给 Codex。Codex 做检查和组装，组装成完整模型。

### 5. 在 Model editor 里检查

1. 全部拆分并贴图完成后，进入 Charakuru 的 Model editor。
2. 可以在这里调整头部和身体的躯干，也可以调整身高。

### 6. 绑骨

1. 下一步是绑骨。作者问这一步要在 Tripo 里做什么，然后自己操作。
2. Codex 会调整并合并「头部加身体」文件，让你在 Tripo 里上传这个 FBX 做骨骼绑定。画面上的文件名是 rig-upload.fbx。
3. 上传 3D 模型，点「绑定」。
4. 这时贴图崩掉了不用管，需要的是绑骨文件。点确认。
5. 再导出 FBX（Blender），发给 Codex。
6. Codex 根据骨架结果接入 Charakuru 工程，然后可以在里面预览。作者说绑骨完成后基本上就结束了。

### 7. 修问题并导出 VRM

1. 作者这边出现过手腕绑骨有问题。直接丢给 Codex 让它修。
2. 修完会重新加载到 Charakuru 项目里，再预览、再调整。
3. 调整到没问题，就可以直接生成 VRM 文件。

## 坑

- 图片拆分阶段的耳朵、脖子、服饰问题，最好当场改清楚，不要留到后面。
- agent 用 computer use 操作 Tripo 往往很笨拙。会自己上传的话，作者建议自己上传图片并点生成。画面里 Codex 也报告过 Chrome 控制连接不可用，导致模型候选没有生成。
- 部件拆分的结果不用管，点拆分后按 FBX + Blender 导出即可。
- 绑骨时贴图崩掉不用管，要的是绑骨文件。
- 手腕绑骨可能出错，交给 Codex 修，再回 Charakuru 预览。
- 字幕多次把 Tripo 写成 Triplea、tribo，把 FBX 写成 FBS，照做时以 Tripo 和 .fbx 为准。

## 视频没讲、但查到的补充

- Charakuru 仓库 README 写明：从一张角色全身图制作 VRM 1.0 角色；套件由本机浏览器里的制作应用和给 Claude Code 或 Codex 用的 Skills 组成。当前 README 把制作分成七步，和视频里作者说的五步不是同一套编号。
- README 的许可摘要：个人或工作可用；年收入或融资达到 1 亿日元及以上的企业，工作用途需另行约定；做出的模型可以出售和分发；目前不允许再分发套件，或把它做进其他产品或服务。这是仓库说明，不是视频内容，也不是法律意见。

## 适合谁

想用对话方式，把一张 OC 立绘做成可动 VRM 角色的人。需要本机 agent、Blender + Blender MCP，以及 Tripo AI 账号。
