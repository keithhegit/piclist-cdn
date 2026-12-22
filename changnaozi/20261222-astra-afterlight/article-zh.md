# GPT-6.3 Astra 做照片级浏览器游戏 Afterlight - OpenAI

> 官方文章中文全译。原文标题：*Building a photorealistic browser game with GPT-6.3 Astra*（下行为译文标题）。

## 用 GPT-6.3 Astra 做照片级浏览器游戏 Afterlight

> 原文：[Building a photorealistic browser game with GPT-6.3 Astra](https://developers.openai.com/blog/building-afterlight-with-astra)  
> 作者：Thomas Ricouard · 发布：2026-12-13 · 栏目：Codex · OpenAI Developers  
> 可玩演示：[Afterlight on ChatGPT Sites](https://afterlight-piscine-des-ormes.openai.chatgpt.site/)  
> 说明：提示词与代码块保留英文原文，段落后附中文说明。专名：Afterlight（作品名）、Astra / GPT-6.3 Astra、ChatGPT Sites、Persistent mode。

我想看看能把 [GPT-6.3 Astra](https://developers.openai.com/codex/whats-new/gpt-63-astra) 推到什么程度。它能不能做出一个照片级真实、还能让我在浏览器里四处走动的地方？我让它从第一性原理实现[全局光照（global illumination）](https://en.wikipedia.org/wiki/Global_illumination)，既要算直接照到表面的光，也要算从周围环境弹回来的光。

对我来说，废弃建筑是很好的考题。到处是杂物，一半窗玻璃没了；傍晚太阳可能从墙洞打进来，正好照到一堆碎石上。我希望转过身，还能看见同一面墙上的涂鸦被地面反弹回来的阳光照亮。

在 Astra 为我建好的车间里走动时，我开始想到水。想象自己站在抽干的市政泳池池底，低头看高窗映在脚边积水里的倒影。

这类倒影，是我一直很难让模型做对的细节。就算贴图不错，如果湿地砖和干混凝土受光方式一模一样，还是会一眼假。GPT-6.3 Astra 让我吃惊的地方在于：它能把对物理和数学的理解，真正用到我们渲染引擎的代码里。我可以说清楚哪里不对，再走回那个房间，就能看到改动。试想法的速度因此快了很多。

![午后阳光穿过高拱窗，照在抽干泳池的台阶上；阴影区的积水倒映着窗户。](https://developers.openai.com/images/blog/building-afterlight-with-astra/cover.webp)
*Afterlight 里从台阶顶往下看的视角。*

我把 Afterlight 挂到了 [ChatGPT Sites](https://developers.openai.com/codex/sites) 上，你可以直接[进泳池里走一圈](https://afterlight-piscine-des-ormes.openai.chatgpt.site/)。建议戴耳机。

站在台阶顶就能看见全局光照在起作用。午后阳光从破窗进来，在泳池里落下一块块亮斑。窗正下方的墙其实在深影里，但仍有一部分光从地面弹回去照亮它。

走到池底，面向那面墙，按 `G` 开关反弹光。触屏则在暂停菜单里用 **Bounced light**。阳光直射的亮斑亮度不变；变的是阴影里涂鸦和瓷砖绿色能看清多少。

网格、相机和 WebGL 渲染器用的是 [Three.js](https://threejs.org/)。Afterlight 的光照系统由 Astra 编写，包括用来提前算反弹的 C++ [路径追踪器（path tracer）](https://pbr-book.org/4ed/Light_Transport_I_Surface_Reflection/Path_Tracing)，以及会随你走动更新水坑倒影、并估算手电筒一跳反弹光的 JavaScript 与 GLSL 着色器。

[跳到我今天会用来起步的提示词](#你今天可以试什么)



## 技术札记 · 全局光照怎么工作

阳光打到池底。一部分弹到墙上，再从那里回到房间。[全局光照](https://docs.godotengine.org/en/stable/tutorials/3d/global_illumination/introduction_to_global_illumination.html)同时处理直射光，以及表面之间传来的间接光。

所以阴影里的白墙，会被附近被晒到的瓷砖染上一层绿。楼梯底下到达的光更少，同一面墙就更暗。颜色和亮度上的这些变化，帮你看清房间形状。

用**烘焙光照（baked lighting）**时，我们提前算好光并存结果。Afterlight 里太阳位置固定，所以可以一次追踪多跳反弹，走路时反复复用。要是屋顶再开个新洞，就要重新烘焙。

用**实时光照（real-time lighting）**时，游玩过程中会更新计算。把手电筒从瓷砖扫到天花板，反弹光跟着变。为了跟上帧率，引擎对手电筒只估算一跳。



## 拿到第一个可玩场景

下面是我让 Astra 做的事。提示词已按对话整理、删减以求清晰。



**第一条提示词（First prompt）：**

```text
Build a photorealistic first-person scene in the browser with global illumination and high dynamic range (HDR). I'd like an abandoned building with graffiti and signs that people have been living there. It's golden hour outside. Sunlight comes through broken walls and windows and lights up parts of the interior.

It should feel like walking around with a body camera. Start in an empty project and leave the neighboring projects alone. Use reference images, inspect what you render, and split up the work among agents where it helps.
```

中文大意：在浏览器里做照片级第一人称场景，要有全局光照和 HDR；废弃建筑、涂鸦、有人住过的痕迹；室外是黄金时刻，阳光从破墙破窗打进室内局部。感觉要像戴执法记录仪走动。从空项目开始，别动旁边项目。用参考图、检查渲染结果，合适时把活分给子代理。

Astra 开始建车间并写光照代码。我想看看它走到哪了。



**本地预览（Local preview）：**

```text
Anything I can try locally?
```

中文大意：有什么我可以在本地先试的吗？

### 在 Persistent 模式里给 Astra 掌舵

Astra 还在 [Persistent mode](https://developers.openai.com/codex/long-running-work?surface=app#app-use-persistent-mode) 里继续干时，我打开它给的本地 URL，在车间里走了走。光太平、杂物几乎没有，窗外楼也很简陋。我把反馈发回去，让它把房间做大，并放进一个抽干的泳池。

Persistent mode 是在 Codex 里用 GPT-6.3 Astra 跑长任务的推荐方式。它会逼 Astra 更用力、干更久，过程中你还能提问或纠偏。这次我改了整栋楼的设定，却没有推倒重来；我仍然要它从零写全局光照系统。



**光照简报（Lighting brief）：**

```text
This is a tech demo for a custom implementation of global illumination. Use whatever other techniques help make the scene more photorealistic.
```

中文大意：这是自定义全局光照实现的技术演示。凡是有助于更照片级的其他手法都可以用。

### 把参考图变成可玩的泳池

我描述泳池时，Astra 用 [ChatGPT Images](https://developers.openai.com/codex/image-generation) 生成了下面第一张图，然后直接开工。那张图给了台阶位置、午后阳光如何穿过拱窗的参考。我在对话记录里看到、觉得好，就让 Astra 继续跑。

![废墟游泳馆概念图：左侧高拱窗、通往抽干池底的台阶、右侧廊道。](https://developers.openai.com/images/blog/building-afterlight-with-astra/pool-study.webp)
*Astra 生成的参考图。*

![游戏内同一角落：拱窗阳光横扫池底与台阶。](https://developers.openai.com/images/blog/building-afterlight-with-astra/cover.webp)
*Afterlight 里泳池的同一角落。*

两者有多接近，我现在还是会吃惊。看过两边锈栏杆后面：池底残留积水里，都能看见拱窗的倒影。

如果你手头已有想建地点的照片，可以直接当 Codex 参考。要拿这个泳池试，可用 ChatGPT 桌面端对这些图做 [Appshot](https://developers.openai.com/codex/appshots)。

我不断让 Astra 推高模型细节与材质贴图质量。一旦能在泳池里走动，我就能精确指出哪里不爽。下面是几条后续提示词的合并版。



**后续提示词（Follow-up prompts）：**

```text
Put as much detail into modeling the yard I can see through the hole in the wall as you put into the pool. It should be just as cluttered out there.

The wall textures are too repetitive. We need a lot more variation. And can we give the tiles a proper glossy finish? I want to see how they reflect the light as I walk past.

Can we have 100 times as much clutter and rubble?
```

中文大意：墙洞外院子的建模细节要和泳池一样多，外面也要一样乱。墙体贴图太重复，变化要多很多；瓷砖要有真正的光泽，走过时能看见反光。碎石和杂物能不能再多 100 倍？

你会明白我为什么老盯着院子：从这个角落看，它只占画面一丁点；走到墙洞前，它就占了大半。

### 花了多久？

我回看了对话。在 Persistent mode 里发出第一条提示词约 **28 分钟**后，Astra 就给我发了可玩车间的链接。我提出要泳池后，不到一小时，Astra 已在用 4K 测它。

再往后，大量提示词来自「边玩边提」。开工不到一个半小时，我就在给 Astra 发湿地板上奇怪方格的截图。它修的时候我还能继续逛，再回到同一地点看变化。

现在最长的等待，往往是 Mac 在 CPU 上烘焙光照，或在 GPU 上渲 4K 视频帧。这些任务跑起来本身不消耗模型 token。原泳池后期有一次光照烘焙大约 **41 分钟**——而我在 **28 分钟**时就已经有一整间房可以走。

## 搭建光照引擎

把整款游戏定在黄金时刻的好处之一是：太阳永远不用动。地板上一块阳光照亮墙的方式，不取决于我站在池边还是池底。但水坑里窗户的倒影，每走一步都会变。

往常我会先选引擎，再看自带光照工具能逼近多少。这次我可以直接向 Astra 描述这两种效果，让它建全局光照系统，工具选型交给它。

Astra 想出了混合方案：可以把建筑里漫反射反弹光提前算好，把浏览器每帧腾出来处理水坑倒影这类事。

和 [Void Explorer](https://developers.openai.com/blog/how-to-build-games-with-astra) 一样，Astra 选了 Three.js：管网格和相机，用 [WebGL 2](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API) 画场景，也允许自带着色器并把[视图渲到纹理](https://threejs.org/manual/pages/rendertargets.html)。我们用最后这项画水面倒影。

Astra 写了泳池建模代码、用来算光线如何穿过场景的 C++ 路径追踪器，以及用这些结果在浏览器里照亮场景的 [GLSL 着色器](https://developer.mozilla.org/en-US/docs/Games/Techniques/3D_on_the_web/GLSL_Shaders)。构建用 [Vite](https://vite.dev/guide/)，贴图预处理用 [sharp](https://sharp.pixelplumbing.com/)，检查运行中的游戏用 [Playwright](https://playwright.dev/)。

### 把日光反推回洞口

要看 Astra 怎么算反弹光，回到墙上的涂鸦。路径追踪器跑在 CPU 上，用建筑几何和简化材质。

追踪器从涂鸦上一点往房间里发射线。碰到地板时，检查阳光能否穿过墙洞到达那一点。如果能，阳光角度和地板颜色都会影响弹回涂鸦的红绿蓝光量。

追踪器也会跟多表面反弹的路径。结果存进覆盖墙、地等表面的 [lightmap（光照贴图）](https://docs.godotengine.org/en/stable/tutorials/3d/global_illumination/using_lightmap_gi.html)。原泳池平均每个 lightmap 像素 **768** 个样本，每条路径最多 **五跳**。提前算并存光，叫 _烘焙（baking）_。房间里还有一格 [light probes（光照探针）](https://docs.unity3d.com/Manual/LightProbes.html) 网格，给没有自己 lightmap 的物体用。

追踪器把直接来自天空的光，与在房间里反弹过的光分开存。这样我们才能关掉反弹光，单独看它贡献了什么。

![池深端视角：左侧明亮日斑，右侧窗下是暗墙。](https://developers.openai.com/images/blog/building-afterlight-with-astra/bounce-off.webp)
*反弹光关。直射阳光与天光仍开。*

![同一视角：窗下阴影里的绿砖与涂鸦变得可见。](https://developers.openai.com/images/blog/building-afterlight-with-astra/bounce-on.webp)
*反弹光开；相机与曝光固定。*

看右侧水深标记：周围瓷砖的绿和下面的涂鸦都能辨认。泳池另一侧的直射阳光斑位置完全不变。

浏览器下载游戏时一并拿到烘焙光照。还会从太阳视角把原大厅渲一遍，记录什么挡住了阳光。你走动时，着色器查那张 [shadow map（阴影贴图）](https://learn.microsoft.com/en-us/windows/win32/dxtecharts/common-techniques-to-improve-shadow-depth-maps#shadow-depth-maps-review) 判断日照位置，再查烘焙光，并按当前视角算高光与反射。你可以转身看房间另一侧，而不必重算那些反弹。

取舍出现在过滤室新开一道门时：必须重新烘焙日光以计入开口。改太阳角度也一样。若我要昼夜循环或可拆墙，会写进第一条提示词——那会改变 Astra 能提前算多少光照。

### 让光照响应移动的手电筒

太阳不动。手电筒必须跟着我。我跟 Astra 要手电筒时，希望看见光束里的灰尘，以及它指到哪里、光就从哪里弹回来。

Astra 用第二视角——这次从手电筒——采样光束里的表面。每个被照亮的小块都像小光源。引擎估算这些小块回灌进房间的光量、检查遮挡，并更新光束附近一小格光样本。这是跑在 GPU 上的一跳近似。对准彩色墙时，光束外一点点的表面也能染上那种颜色。

第一次测试里，空气亮到把墙遮住了。Astra 降低了[空气散射光](https://www.pbr-book.org/4ed/Volume_Scattering/Volume_Scattering_Processes)量，直到灰尘和砖缝都能看见。可用 `F` 试用。

### 向 Astra 要照片级材质

墙体贴图穿帮的地方，是一块破石膏：我站在泳池一头，能看见同一块破损一路重复到大厅尽头。

我喜欢 Astra 在我要求更多变化时的做法：它用建筑本身决定磨损会出现在哪。窗下能看见雨水顺墙流下的痕迹；金属件下方有锈渍；沿老水位线整片整片缺砖。

然后我走下池底。



**画质与瓷砖反射（Image quality and tile reflections）：**

```text
Can you make the picture crisper? It looks scaled down on my 4K display. I also want the tiles to look more photorealistic, especially the way they reflect light.
```

中文大意：画面能不能更锐？在我的 4K 屏上看像被缩小过。瓷砖也要更照片级，尤其是反光方式。

我当时用的画质上限大约 235 万像素；3840×2160 约 830 万。Astra 加了原生分辨率选项，并在菜单里显示实际像素尺寸，我一眼就知道自己在什么分辨率下玩。

有趣的是：我要光泽瓷砖时，Astra 生成贴图的提示词里反而明确写了 _不要反光_。下面是它给象牙色陶瓷的图像生成提示词节选。



**Astra 的图像生成提示词（节选）：**

```text
Just ONE continuous surface, absolutely NO tile divisions, no joints, grout, edges […] Flat uniform diffuse light, no shine or shadows.
```

中文大意：只要一整块连续表面，绝对不要砖缝、勾缝、边缘……均匀漫射光，不要反光或阴影。

这张图给了釉色，细到发丝裂纹和黄水渍。Astra 另写着色器铺砖、凹下勾缝、变化表面粗糙度，这样引擎才能随我移动算出高光该在哪。

![破碎泳道砖、碎石，以及池底积水里两扇拱窗的倒影。](https://developers.openai.com/images/blog/building-afterlight-with-astra/underfoot.webp)
*站在池底往下看。黑色泳道线仍透过破砖与积水可见。*

试着一边侧移一边低头：完好釉面上，窗的倒影跟着你动；在缺口和勾缝处碎开；积水处又锐很多。若把高光画死在贴图里，它会钉在原地。



#### 技术札记 · 为什么斜看瓷砖更「亮」

正对釉面砖时，你能透过釉看见颜色。沿地面朝窗户看，倒影几乎能盖住颜色。角度越浅，釉反射越多。这就是 [Fresnel（菲涅尔）效应](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-fresnel-in-your-unreal-engine-materials)。

**Roughness（粗糙度）** 改变倒影有多锐。光滑砖上也许能辨出窗棂；磨损处把反射光打散到更多方向，窗棂就糊了。缺口边缘表面倾斜，反射的是房间另一部分。

这是[基于物理的渲染（PBR）](https://dev.epicgames.com/documentation/en-us/unreal-engine/physically-based-materials-in-unreal-engine)的例子。Astra 的着色器用每点的颜色、粗糙度与朝向算反射。你可以改砖的表面工艺，而不改提供颜色的那张图。

这里 Astra 也组合了两种手法。墙砖：在若干点存房间视图，着色器用这些 [reflection probes（反射探针）](https://docs.godotengine.org/en/stable/tutorials/3d/global_illumination/reflection_probes.html) 近似不同角度在釉里会看到什么。地板水坑：引擎用镜像相机随时重渲，做 [planar reflection（平面反射）](https://dev.epicgames.com/documentation/en-us/unreal-engine/planar-reflections-in-unreal-engine)。

至于「碎石多 100 倍」：Astra 做了生成器，在大堆周围放约 **240 万** 小碎片。渲染器跳过其他房间里看不见的、或远到看不清的碎块。只有较大碎片单独参与阴影与光照烘焙。这样我低头能看见单片碎砖，却不必从大厅另一头也把它们全画出来。

### 发截图，并说清自己怎么动的

我给 Astra 发了一张湿地板上奇怪方格的截图。它在图里找到暖气片并复现了视角。

![窗与暖气片下方，反射被深色方块打断。](https://developers.openai.com/images/blog/building-afterlight-with-astra/floor-before.webp)
*修复前。倒影局部呈方块状消失。*

![同一湿地面视角：暖气片下倒影连续。](https://developers.openai.com/images/blog/building-afterlight-with-astra/floor-after.webp)
*把地板下的混凝土地基降低之后。*

混凝土地基顶面与完工地板刚好同高。渲染器无法稳定判断哪一层在前——这叫 [z-fighting（深度冲突）](https://docs.godotengine.org/en/stable/tutorials/3d/3d_rendering_limitations.html#depth-buffer-precision)。Astra 把地基降低，并从三个位置复查倒影。我原先把它当成光照算错了。

另一张截图只配了一句观察。



**走廊闪烁（Corridor lighting）：**

```text
The light blinks in this corridor as I walk in and out.
```

中文大意：我在这条走廊进进出出时，光会闪。

截图里看不见闪。图告诉 Astra 是哪道门，「进进出出」告诉它如何复现。曝光是稳的；引擎在你跨门槛时切换了邻室哪些部分、哪些光柱要画。

Astra 写了浏览器测试：把相机放在门槛两侧、相距十微米，关掉运动与颗粒后比帧。两边视野应几乎相同；再反向比一次。

修复之一是改引擎对「门洞可见性」的判定。画湿地面倒影时，它从地板*下方*的虚拟相机看场景，邻室有一部分视线会从门槛以下穿过。Astra 为该可见性检查把开口向下延；还改了射线穿过各房间雾气的路程计算。

我们保留了这个测试。后来建的房间也抓到同类闪烁。如果你给 Astra 发这类问题的截图，我会写上自己站在哪、朝哪看，再让它存视角，修好后按同样动作再走一遍。


## 设计第二个仍「开着」的泳池

我花了太多时间让 Astra 砸砖、往地上铺碎石，开始好奇：同一套光照，放在还在营业的泳池里会怎样。我希望淋浴还在流、玩具在水上漂，像所有人几秒前刚消失。



**第二泳池与声音（Second pool and sound）：**

```text
Walk me through the transition and what I'd see and hear room by room. I want it pristine, full of pool toys, and increasingly eerie. Don't implement it yet.

Rework the sound in both areas. No music, and nothing physically hunting the player. I want to hear the pool, the machinery, and once in a while a strange cracking sound.
```

中文大意：先一间一间讲过渡时我会看见、听见什么。要干净、堆满泳池玩具、越来越诡异。先别动手实现。两边区域重做声音：不要配乐，也不要有实体在追玩家。我要听见泳池、机械，偶尔一声奇怪的开裂。

Astra 按房间写出了整段散步。它建议从旧过滤罐后面走通道：走得越远，建筑越干净；你会在看见泳池很久之前，就听见管道里流水声。

我喜欢这个主意。让它开干时我又加了一句：「水、泳池玩具和光照要极其照片级。」Astra 把房间、水、玩具、光照、声音分给了子代理。

![珐琅指示牌 Bassin n° 2，从破败过滤室指向干净明亮的瓷砖通道。](https://developers.openai.com/images/blog/building-afterlight-with-astra/passage.webp)
*第二泳池入口，在过滤罐后方。*

游戏里你可以跟着 Bassin n° 2 的牌子绕到罐后。流水声响起，石膏让位给干净瓷砖。穿过更衣室、经过还在流的淋浴、再过浅洗脚池。门另一边，泳池满是水和充气玩具——却没有人。

![充气圈与玩具漂在有阳光的室内泳池，有泳道线与黄色滑梯。](https://developers.openai.com/images/blog/building-afterlight-with-astra/teaching-pool.webp)
*Bassin n° 2。可走右侧楼梯下到干廊，从吃水线以下往池里看。*

玩具又给了烘焙+动态光混合的理由：浮具漂过时影子必须跟着动。Astra 给移动物体加了单独阴影贴图，房间仍用烘焙光。

在两翼之间走动时，手电筒出了问题：新翼隔墙挡不住它的反弹光，因为代码还只检查旧翼的墙。Astra 把检查扩展到两翼。

同一次走动的录像里，脚步有时盖过机械声。Astra 听了素材并调了混音。

脚步也能「感觉」到：每次落地，相机会轻轻一震。游戏通过碰撞检测后的实际移动距离来对齐声音与震动。走进墙还按前进键，就不会继续迈步。跑步后，相机起伏会随你喘匀而放慢。

声音在浏览器里用 [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) 合成。机械声从通向它的开口传来，回声随房间切换而变。偶尔一声开裂或身后水花，会让你停下来回头——仍然没有东西在追你。

### 用同一张图做天窗与它投下的光

第一泳池里我一直看阳光穿破窗。Astra 做第二泳池时，我想：同样的光，如果穿过彩色玻璃会怎样。



**大理石泳池（Marble pool）：**

```text
I'd love a pool with a mosaic skylight that casts colored light throughout the room, with sculptures, stone columns, and marble.
```

中文大意：想要一个有马赛克天窗的泳池，彩色光洒满房间，还有雕塑、石柱和大理石。

![彩色玻璃天窗下的室内大理石泳池，柱上有色光，远端一对天鹅雕塑。](https://developers.openai.com/images/blog/building-afterlight-with-astra/iris.webp)
*Bassin des Iris，从嬉水池岔出的拐弯通道尽头。*

Astra 在代码里画了天窗：中央花朵周围八朵鸢尾，四角蜻蜓。同一张图既给玻璃上色，又在烘焙里过滤光线，还在运行中把图案投到大理石上。这个房间里故意改了光束方向，好把图案打到想要的位置。

![天窗花纹映在涟漪水面，透过水还能看见池底马赛克。](https://developers.openai.com/images/blog/building-afterlight-with-astra/reflection.webp)
*低头看天窗倒影；也能透过水看见池底马赛克。*

这就是能摸到引擎时我喜欢的地方：我们可以在同一次对话里改图纸、改玻璃框几何、改光怎么穿过它。你也可以[直接从大理石浴池开局](https://afterlight-piscine-des-ormes.openai.chatgpt.site/?start=iris)，从玻璃看到柱子再低头看水。

若显示器与浏览器支持，Afterlight 可用 WebGPU [以 HDR 显示高光](https://developer.chrome.com/blog/new-in-webgpu-129)。本文配图仍是标准动态范围。



#### 技术札记 · HDR 在你屏幕上改变了什么

水面反光的阳光可以比旁边白砖亮许多倍。Afterlight 在计算里保留这个亮度范围，即使你在普通显示器上玩。

引擎再把这些值映射到屏幕能显示的范围，叫 [tone mapping（色调映射）](https://dev.epicgames.com/documentation/en-us/unreal-engine/color-grading-and-the-filmic-tonemapper-in-unreal-engine)。普通屏会把最亮的值挤得更近；HDR 输出时，高光可以亮很多，而白砖大致不变。

两种屏上你都能看见相机调 [exposure（曝光）](https://dev.epicgames.com/documentation/en-us/unreal-engine/auto-exposure-in-unreal-engine)：面向亮窗时画面很快压暗，转回室内再较慢提亮。所以反弹光那两张对比图我们固定了曝光——否则相机会提亮暗图，把差异藏起来。



## 你今天可以试什么

若你想试着搭自己的 3D 引擎，下面是一条可改写的提示词。我在做完 Afterlight 后分享过一个版本。



**示例提示词（Example prompt）：**

```text
Build me the most photorealistic first-person experience you can get running in a browser. I want to see how far we can push a custom game engine with HDR and a global illumination system built from first principles.

I’m imagining an abandoned municipal swimming pool. It’s been empty for years. Broken tiles, graffiti, a little water left in the deep end, traces of people who’ve been living there. It’s filthy. But outside it’s a beautiful sunny day, late in the afternoon. Low sunlight comes through the broken windows and holes in the roof. I want to see it hit the wet tiles and light up a wall the sun never touches.

I want to feel like I’m walking through this place with a body camera. Let me walk right up to things, look down at my feet, and turn around. The view back into the room should be just as convincing as the opening shot.

Study real photos for scale, materials, and light. Build the scene in code. Work out what you can bake ahead of time and what needs to react as I move.
```

中文大意：在浏览器里尽量做最照片级的第一人称体验；想看自定义引擎 + HDR + 从第一性原理做的全局光照能推多远。场景是废弃多年的市政泳池：碎砖、涂鸦、深端一点残水、有人住过的痕迹，很脏；但外面是美丽晴朗的傍晚，低角度阳光从破窗和屋顶破洞进来，要打在湿地砖上并照亮阳光永远直射不到的墙。体感要像戴执法记录仪：能凑近、低头看脚、转身，回头看房间也要和开场镜头一样可信。研究真实照片的尺度、材质与光；用代码建场景；想清楚哪些能提前烘焙、哪些要随我移动实时响应。

挑一个你想逛的地方，告诉 Astra 你要在那里做什么。先要一个能玩的版本。在第一间房里走动，给我的灵感比我能写进提示词的还多。

我还想在日出时走进那个泳池，看光一整天掠过瓷砖。每次从墙洞望出去，都想继续往前走。GPT-6.3 Astra 能不能把整片街区做到和这一间房一样细？也许下次试试。
