## 1. 分支选择

所有现行分支都有基础色、金属／粗糙度、法线、AO、染色、SSS、清漆、单色／多色发光和可选镜头裁剪。区别在表面透明处理与剔除方式。

| SDK 一级选项 | 最终模板 | 表面处理 | 剔除 | 可见参数／贴图位 |
| --- | --- | --- | --- | --- |
| `ultra` → 背面剔除 | `ultra_cull_back` | 不透明 PBR | 背面剔除 | 19／5 |
| `ultra` → 关闭剔除 | `ultra_cull_off` | 不透明 PBR，正反面参与绘制 | 关闭 | 19／5 |
| `ultra_alphaclip` → 背面剔除 | `ultra_alphaclip_cull_back` | 按 AlphaMask 和阈值裁掉像素 | 背面剔除 | 20／6 |
| `ultra_alphaclip` → 关闭剔除 | `ultra_alphaclip_cull_off` | 按 AlphaMask 和阈值裁掉像素，保留背面 | 关闭 | 20／6 |
| `ultra_translucent` | `ultra_translucent` | 连续半透，多层颜色叠加，覆盖率弱影 | 背面剔除 | 19／6 |
| `ultra_translucent_depth_prepass` → 背面剔除 | `ultra_translucent_depth_prepass` | 先写深度，再画最近有效层的半透颜色 | 背面剔除 | 19／6 |
| `ultra_translucent_depth_prepass` → 关闭剔除 | `ultra_translucent_depth_prepass_cull_off` | 同上，背面也参与最近层选择 | 关闭 | 19／6 |

### 1.1 不透明 `ultra`

适合普通身体、装甲和不透明衣物。透明度不由贴图控制；Albedo 的 Alpha 只负责发光区域，AlphaMask 槽在编辑栏隐藏。

`cull_back` 用于常规闭合模型；`cull_off` 用于需要从两侧看见的薄片。关闭剔除会增加背面绘制。

### 1.2 贴图裁剪 `ultra_alphaclip`

适合镂空、网眼、蕾丝等需要明确孔洞的表面。第 6 槽 AlphaMask 的 R 通道与 `OpacityThrehold` 比较，保留部分仍按不透明表面绘制。灰度经过阈值成为保留／丢弃两种结果。

关闭剔除版本适合两面可见的薄衣料。

### 1.3 普通半透 `ultra_translucent`

适合希望前后多层都贡献颜色的连续透明表面。第 6 槽直接给出透明度：黑色 0、灰色介于 0 和 1、白色 1。多层重叠会叠色、加深，层间还保留当前透明排序表现。此分支固定背面剔除。

投影使用同一张 AlphaMask 生成 Bayer 覆盖率弱影。新建默认图为白色，因此默认外观接近不透明；需要替换为灰度或空间变化的透明度图。

### 1.4 深度预写半透 `ultra_translucent_depth_prepass`

适合单材质多层衣物希望呈现整体半透、减少内层叠色的情况。先把最近的有效表面写入深度，再绘制颜色；Alpha 大于 0 的表面参与最近层选择，Alpha 为 0 的孔洞允许看到后方表面。深度与颜色两遍采用相同裁剪和剔除条件。

内部被遮挡的层不再逐层累积透明颜色。关闭剔除时，前后朝向都可成为最近表面。这一分支增加完整深度遍。弱影仍沿用同源 AlphaMask 的投影链。

## 2. 创建、编辑与保存

1. 在 SDK 的“创建材质模板”中选择一级分支。
2. `ultra`／`ultra_alphaclip` 弹窗初始为“请选择”，选背面剔除或关闭剔除后才创建；深度预写半透也会弹出剔除选择，默认背面剔除。普通半透直接创建。打开或取消选择窗口不添加资源。
3. 新建后先替换前三张核心贴图，再按需要替换多色发光、镜头遮罩和 AlphaMask。
4. 修改参数，执行“保存材质”，再按 SDK 原流程关联模型并导出补丁。参数写入和贴图替换都应保存后使用。

创建会加入缺少的六张默认图，已有相同资源可复用。默认无发光、镜头裁剪关闭，基础外观为可见灰色表面。半透透明度默认 1。

参数按钮目前显示两位小数。例如 `LensScale` 实存 **0.037**，按钮显示 **0.04**；打开编辑时使用实际值。SDK 中文开关只改变标签，本文保留英文参数名便于对照。

## 3. 贴图位与通道

前五槽在全部现行分支显示，第六槽在裁剪／半透显示。除镜头遮罩外，制作贴图按模型 UV0 对齐。

| 槽 | 名称／SDK 标签 | 通道注释 | 制作方式与作用 |
| --- | --- | --- | --- |
| 1 | `AlbedoEmissive`／BaseColor/Emissive Mask | **RGB** 基础色；**A** 发光区域遮罩 | RGB 按 sRGB 颜色制作，A 为线性遮罩。A=0 无发光，A=1 完整发光；表面透明度另用槽 6 |
| 2 | `RMO`／Roughness/Metallic/AO/TintMask | **R** 粗糙度；**G** 金属输入 M；**B** AO；**A** 染色遮罩 | 四通道均为线性数据。R 越大越粗糙；G 先平方；B 白色为中性 AO；A=1 完整应用 TintMaskColor，A=0 保留原色 |
| 3 | `Nsv`／Normal/SSS/Varnish | **RG** 法线 XY；**B** 独立 SSS 遮罩；**A** 清漆遮罩 | 线性数据。平法线为 RG=(0.5,0.5)。B 在“接管次表面散射”>=1 时启用；清漆还需非零强度 |
| 4 | `MultiColor`／EmissiveColor | **RGB** 多色发光颜色；**A** 未使用 | RGB 按 sRGB 制作。多色发光开关>=1 后使用，仍乘槽 1 的 A 和 EmissiveIntensity |
| 5 | `CutOutMask` | **R** 镜头平面裁剪遮罩；GBA 未使用 | 线性数据，R>=0.5 的区域可裁剪。坐标来自镜头平面投影，见第 6 节 |
| 6 | `AlphaMask` | **R** 表面透明度／裁剪遮罩；GBA 未使用 | 线性数据。裁剪版比较阈值；半透版取 sat(R)，同时驱动投影；普通不透明版不使用 |
| 7 | 保留槽，原名 BloodTiler | 当前工作流未使用 | SDK 隐藏，保留绑定及资源引用 |
| 8 | 保留槽，原名 SclarFieldOpacity | 当前工作流未使用 | SDK 隐藏，保留绑定及资源引用 |
| 9 | 保留槽，原名 WoundNormal | 当前工作流未使用 | SDK 隐藏，保留绑定及资源引用 |
| 10 | 保留槽，原名 WoundData | 当前工作流未使用 | SDK 隐藏，保留绑定及资源引用 |
| 11 | 保留槽，原名 WoundDerivative | 当前工作流未使用 | SDK 隐藏，保留绑定及资源引用 |
| 12 | 保留槽，无当前制作标签 | 当前工作流未使用 | SDK 隐藏，保留绑定及资源引用 |

槽 7–12 的保留绑定不提供伤口功能。模板内部仍保留这些槽，制作时不必填写，也不要手工删除隐藏参数或绑定；SDK 保存仍可能根据资源引用带入相应资源。

颜色空间由材质采样约定决定。RMO／Nsv 等数据图直接保留通道值，按线性数据制作。

> 如果无需染色遮罩，SSS，清漆之类的东西，材质只需要填充基础色，RMO以及法向，其他功能若不使用可以保持默认，多色发光、SSS接管、镜头裁剪功能还应该在材质参数中启用，否则不会生效。


### 3.1 新建默认图

六张均为 4×4、1 mip、RGBA16F，以下是文件中的 RGBA 通道值。

| 槽 | 默认 RGBA | 初始效果 |
| --- | --- | --- |
| 1 | (0.5, 0.5, 0.5, 1) | 灰色基础色，发光区域全开，实际发光仍由强度 0 关闭 |
| 2 | (0.5, 0, 1, 1) | 中间粗糙输入、无金属、AO 中性、完整染色遮罩 |
| 3 | (0.5, 0.5, 0, 0) | 平法线、独立 SSS 与清漆遮罩为 0 |
| 4 | (1, 1, 1, 1) | 多色发光颜色为白色 |
| 5 | (1, 1, 1, 1) | 镜头有效矩形内遮罩全白，裁剪开关默认关闭 |
| 6 | (1, 1, 1, 1) | 裁剪版全部保留，半透版透明度为 1 |

## 4. 参数解释

以下为七个现行模板共同的 **19 项可见参数**，按 SDK 顺序排列。数值按便于编辑的十进制记录，0.31／0.46／0.7 的实际存储为相应 float32。

| 参数 | 中文 | 默认值 | 作用与调节方法 |
| --- | --- | --- | --- |
| `TintMaskColor` | 色调遮罩颜色 | (1,1,1) | 按 RMO.A 给基础色乘色；白色中性，黑色使遮罩区域变黑 |
| `MetallicScale` | 金属度倍率 | 1 | 乘在 M² 之后，再限制到 0–1；0 将最终金属度归零 |
| `RoughnessScale` | 粗糙度倍率 | 1 | 缩放 RMO.R，与 Bias 一起决定基础粗糙度 |
| `RoughnessBias` | 粗糙度偏移 | 0 | 对粗糙输入加偏移；正值整体变粗糙，负值整体变光滑 |
| `NormalStrength` | 法线强度 | 1 | 缩放法线 XY 偏离平法线的幅度；0 为平法线，1 为原强度 |
| `MicroAoIntensity` | 微环境光遮蔽强度 | 0.31 | 控制视角／粗糙度相关的微 AO 修正；0 取消此修正，RMO.B 的 AO 继续生效 |
| `SubsurfaceOverrideEnabled` | 接管次表面散射 | 0 | <1 时 SSS 遮罩读 RMO.G；>=1 时改读 Nsv.B。保留原金属与 SSS 门控 |
| `SubsurfaceIntensity` | 次表面散射强度 | 0.46 | SSS 初始权重倍率；0 关闭基础 SSS |
| `SubsurfaceDiffusion` | 次表面散射扩散 | 0.7 | 控制散射扩散形状／编码，具体随 Advanced 与半透近似路径而异，见第 5 节 |
| `SubsurfaceThickness` | 次表面厚度 | 0 | Advanced 世界路径的厚度编码；半透近似路径控制透射衰减。用 Intensity 关闭 SSS |
| `ClearcoatIntensity` | 清漆强度 | 0 | 乘 Nsv.A 的清漆权重；使用清漆时同时准备非零 A 遮罩 |
| `ClearcoatRoughness` | 清漆粗糙度 | 0 | 独立清漆层的粗糙程度。Advanced 路径的 0 映射到 0.045 |
| `ClearcoatNormalMix` | 清漆法线混合 | 0 | 0 保留基础法线细节，向 1 调整时清漆法线趋向平面／几何法线 |
| `LensCutoutEnabled` | 镜头裁剪启用 | 0 | >=1 启用；0 关闭 |
| `LensScale` | 镜头缩放 | (0.037,0.037) | 局部镜头平面 X／Z 两方向的有效矩形尺寸；宜使用正值，调大扩大范围 |
| `LensOffset` | 镜头偏移 | (0,0,0) | 模型局部空间的镜头平面位置；Y 移动平面，X／Z 移动孔径中心 |
| `MulticolorEmissionEnabled` | 多色发光启用 | 0 | >=1 使用槽 4 的 RGB；<1 使用单色 EmissiveColor |
| `EmissiveColor` | 自发光颜色 | (1,1,1) | 单色模式的 RGB，参与原生亮度整形；多色模式直接使用槽 4 |
| `EmissiveIntensity` | 自发光强度 | 0 | 单色或多色发光结果的倍率；0 关闭发光 |

`LensCutoutEnabled`、`MulticolorEmissionEnabled`、`SubsurfaceOverrideEnabled` 都是 **>=1 才开启**，0.5 保持关闭。它们在 SDK 中以数值参数编辑。

裁剪分支另有第 **20 项**：

| 参数 | 中文 | 默认值 | 作用 |
| --- | --- | --- | --- |
| `OpacityThrehold` | 不透明度阈值 | 0.5 | 仅保留 AlphaMask.R **大于**此值的像素；等于阈值也丢弃 |

半透分支通过贴图表达透明度，没有额外的统一 opacity 参数。希望整体约 0.65 透明度时，将 AlphaMask.R 设为 0.65。

## 5. PBR 与发光的关键公式

记 `A=sample(AlbedoEmissive)`、`R=sample(RMO)`、`N=sample(Nsv)`、`M=R.g`，`sat(x)=clamp(x,0,1)`，`lerp(a,b,t)=a+(b-a)t`。颜色 RGB 按第 3 节的采样约定取得；以下是材质输入及局部算法，最终画面还经过场景光照、曝光、色调映射与 Bloom。

### 5.1 基础色、金属与粗糙度

```text
Albedo = A.rgb × lerp((1,1,1), TintMaskColor, 染色遮罩)
Metallic = sat(M × M × MetallicScale)
r_input = sat(R.r × RoughnessScale + RoughnessBias)
Roughness = 0.045 + 0.955 × r_input
```

制作时染色遮罩使用 0–1；半透路径显式使用 `sat(R.a)`。金属倍率位于平方之后，例如 M=0.5、倍率=1 时金属度为 0.25，倍率=2 时为 0.5。默认粗糙输入 0.5 映射到 0.5225；粗糙输入 0 的下限为 0.045。
> 为什么要使用金属平方处理？  
> 原版高级材质给出的金属度槽位要单灰度图，这让所有作者在制作时只导入了单金属度贴图，而实际上该位置的贴图规定是`金属／SSS／清漆／染色遮罩(TintMask)`,导入 R=G=M 的既有灰度图，原Advanced得到 sat(M²)；灰度0.5对应金属度0.25，而不是0.5。这里为了保留原生一直以来的观感决定将错就错，但若认为这样不对可自行对材质进行修改拓展

UI 的 Advanced 光照路径还依据法线屏幕导数增加有效粗糙度，以减轻高光锯齿：

```text
r_eff = sqrt(min(Roughness² + min(0.15×(|ddx(Nworld)|²+|ddy(Nworld)|²),0.04),1))
```

相同输入在 UI 与世界视图的后续处理存在差异。

### 5.2 法线

```text
xy = (N.rg × 2 − 1) × NormalStrength
z  = sqrt(1 − sat(dot(xy,xy)))
n_tangent = (xy.x, xy.y, z)
```

随后按对应路径的切线基／屏幕导数基转换并归一化。Nsv.B 留给 SSS，不存法线 Z。法线 XY 仍须按模型既有切线与方向约定制作。

### 5.3 次表面散射 SSS：接管开关与严格门控

```text
SSSMask = (SubsurfaceOverrideEnabled >= 1) ? N.b : M
s0 = (1 − M) × SSSMask × SubsurfaceIntensity
s  = (Metallic > 0 或 s0 <= 0.01) ? 0 : s0
```

默认关闭接管用于保留原灰度金属工作流的 SSS 遮罩来源；开启后由 Nsv.B 独立指定区域。金属计算始终保持 M²。若需要非金属皮肤的独立 SSS，可将对应 RMO.G 设为 0、Nsv.B 画入遮罩、接管设为 1，再调整强度。

门控使用最终 `Metallic > 0` 的严格比较。纹理压缩／滤波产生的微量正金属值也会关闭该处 SSS，44 实测诊断曾出现分类突变。制作此类皮肤时需检查转换后的金属通道；`MetallicScale=0` 可用于排查并保持最终金属为零。

Advanced 世界路径将厚度／扩散分别以 `abs(value)^0.75` 量化为 4／6 bit 数据供后续读取；Advanced UI 的扩散参与散射瓣并限制到 0.5–1，代表 UI 路径未消费厚度。透明 donor 路径的具体近似见 5.6。

### 5.4 微 AO 与清漆

Advanced 世界路径在已冻结的零细节曲率条件下，微 AO 可写为：

```text
f = 1 − MicroAoIntensity × (1 − sat(2 × r_input))
ao = R.b × [1 − abs(Nworld·V) + abs(Nworld·V) × f]
```

随后进行 AO 编码。V 为视线方向，Nworld 为参与该路径的世界法线。军械库中该参数可能没有同样的响应，制作时分别观察军械库和任务效果。

Advanced 清漆的核心控制为：

```text
coat0 = N.a × ClearcoatIntensity
coat  = (coat0 <= 0.01) ? 0 : coat0
coat_roughness = 0.045 + 0.955 × sat(ClearcoatRoughness)
```

Advanced 清漆在已施加 NormalStrength 的 RG 上执行 `lerp(RG,(0.5,0.5),ClearcoatNormalMix)`，再走原空间转换；该混合权重沿用直接输入，制作时使用 0–1。只提高强度而 Nsv.A 全黑时，清漆权重仍为 0。

### 5.5 单色与多色发光

单色模式保留原亮度整形：

```text
C = EmissiveColor × A.a
Y = dot(C, (0.212,0.715,0.072))
E = clamp(C × (2Y − Y²) × EmissiveIntensity, 0, 65504)
```

多色开关>=1 时替换为：

```text
E = clamp(sample(MultiColor).rgb × A.a × EmissiveIntensity, 0, 65504)
```

两者都受槽 1 的 A 遮罩和发光强度控制。单色的遮罩先进入 C，再参与 Y 和非线性整形；多色直接相乘。发光颜色与基础色分开制作，发光强度从低值开始调整较方便。

### 5.6 半透 ／simple UI 的局部近似

不透明／裁剪使用 Advanced 核心。半透颜色路径中，两类 Advanced UI 保留该核心；其余 10 类 donor／simple UI 保留原透明光照、混合与权重结构，并用下列局部公式接入微 AO、SSS 和清漆。七项相关参数的反应据此解释。

记 `L` 为 原生半透受光颜色、`G` 为几何法线、`V` 为视线、`Nw` 为采样后的法线、`nv=sat(abs(Nw·V))`：

```text
micro = sat(1 − MicroAoIntensity × (1−nv) × (1−r_input))
result = L × sat(R.b) × micro

transmission = exp2(−max(SubsurfaceThickness,0))
wrap = sat(1−nv) ^ [1 / (1+max(SubsurfaceDiffusion,0.001))]
result += Albedo × s × transmission × wrap / π

CN = normalize(lerp(Nw,G,sat(ClearcoatNormalMix)))
fresnel = 0.04 + 0.96 × (1−sat(abs(CN·V)))^5
coat = sat(N.a × ClearcoatIntensity)
gloss = 1 − sat(ClearcoatRoughness)
result += coat × fresnel × (0.25+0.75×gloss)
          × max(dot(L,(0.212,0.715,0.072)),0)
result += E
```

这里的 `s` 使用 5.3 的同一接管与门控公式。原生半透清漆使用上述饱和权重，没有套用 Advanced 的 0.01 清漆截止。后续仍使用原透明输出与权重链；选择半透时应按这套近似校调外观。

## 6. 镜头平面裁剪

此功能用于瞄具筒身等局部镜头开口，保留模型原 PBR。槽 5 的坐标由射线与模型局部 **Y 平面**相交生成。

设模型局部表面位置为 P、相机为 C、从相机指向表面的射线方向为 D、偏移为 O=LensOffset：

```text
仅继续处理 P.y >= O.y 且 D.y > 0 的表面
t = −(C.y − O.y) / D.y，要求 t >= 0
H = (C − O) + t × D
q = (H.x, −H.z) / LensScale
要求 abs(q.x)<0.5 且 abs(q.y)<0.5
uv_mask = q + 0.5
若 LensCutoutEnabled>=1 且 sample(CutOutMask, uv_mask, mip0).r>=0.5：丢弃
```

使用顺序：先保持裁剪关闭并确认模型局部轴，再设置 Offset 将平面移到实际镜头位置，开启后逐步调 Scale。Scale 是矩形完整尺寸，白色遮罩代表矩形内全部可裁剪；圆孔可在遮罩画圆形白区。

这条链满足几何条件时均可裁剪。Scale 过大时未开镜也可能裁到筒身；模型末端遮挡也会使开口变化不易看见

## 7. Alpha 裁剪、半透与弱影公式

### 7.1 贴图 Alpha Clip

```text
a = sample(AlphaMask,UV0).r
若 a <= OpacityThrehold：丢弃
否则：绘制不透明表面
```

例如阈值 0.5 时，0 和 0.5 都丢弃，1 保留。使用过渡灰度时，应同时检查 mip／距离变化后的边缘。

### 7.2 连续半透与深度预写

```text
opacity = sat(sample(AlphaMask,UV0).r)
```

该值进入原透明颜色混合及相关权重。普通半透保留多层贡献；深度预写版的两遍都先丢弃 `opacity<=0`，第一遍只写深度、关闭颜色目标，第二遍保留原半透颜色链，受最近深度约束。

### 7.3 同源透明度弱影

投影 PS 用同一 opacity 与 8×8 Bayer 阈值比较。令 B 为 0–63 的 Bayer 序号：

```text
threshold = (B + 0.5) / 64
若 opacity < threshold：丢弃投影样本
否则：保留该投影深度样本
```

完整周期内，0 保留 0／64，0.5 保留 32／64，0.65 保留 42／64，1 保留 64／64。这是投影深度覆盖率；游戏滤波后的亮度随场景和光照变化。

## 8.材质功能拓展

若要以Ultra及其分支为基础自行拓展功能实现自定义渲染，强烈建议利用Agent协助完成，除非你想硬读DXBC


## 9. 常见现象与排查

| 现象 | 优先检查 |
| --- | --- |
| 新建半透看起来不透明 | AlphaMask 默认白色，换成灰度图并保存 |
| 多色图没有发光 | 多色开关设为 1、EmissiveIntensity>0、Albedo.A 非零，确认保存 |
| 基础色透明通道未裁掉模型 | 表面裁剪使用槽 6 AlphaMask，并选择 alphaclip 分支 |
| SSS 接管后无效果 | 检查 Nsv.B、强度、最终金属是否严格为 0，以及 0.01 截止 |
| 清漆无效果 | 检查 Nsv.A 和 ClearcoatIntensity；粗糙度单独调整不会开启清漆 |
| 细薄布料背面看不见 | 选择支持关闭剔除的对应分支 |
| 多层半透重叠太深 | 按目标选择深度预写版，使最近有效层贡献颜色 |
| 镜头开口位置不对／改尺寸不明显 | 先调 Offset、确认局部轴和模型遮挡，再调 Scale |
