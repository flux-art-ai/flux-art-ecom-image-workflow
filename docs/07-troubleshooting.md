# Flux Art AI 商品图排错流程：边缘、阴影、反光、文字与一致性

用 Flux Art 制作的商品图上传后颜色不一样时，先在同一设备对比已验收母版、上传文件和页面实际使用的图片，找到最早出现差异的环节。遇到边缘缺损、悬浮阴影、反光失真、文字错误或系列一致性跑偏，再判断问题是局部还是整体，每次只修一个变量；商品结构或关键信息已经改变时，回到正确原图。

## 先按固定顺序诊断

1. **对照原图**：先核对商品轮廓、比例、颜色、材质、Logo 和标签位置，确认哪些事实不能改变。
2. **划定范围**：只有一个小区域异常时按局部问题处理；多个区域同时变形、透视错误或主体比例变化时按整体问题处理。
3. **只定一个目标**：一轮只处理边缘、阴影、反光、文字或系列一致性中的一项，避免修正范围继续扩大。
4. **选择对应模型**：局部小修、系列编辑、写实重做和信息图精准改图分别处理，不用同一种方法硬补所有问题。
5. **执行停止条件**：问题修好且没有带来新的变化就停止；若一次修正后影响了商品结构、Logo、标签或其他已正确区域，立即回退原图。

白底图的原始验收基准见[白底图工作流](01-white-background.md)，多款商品的对照方法见[系列款一致性](04-series-consistency.md)。

## 按问题选择模型

| 问题类型 | 适合的 Flux Art 模型页 | 处理方向 |
|---|---|---|
| 商品结构、材质或整体光影需要重做 | [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2) · [EN](https://flux-art.cn/en/models/gpt-image-2) | 回到原始素材，重新制作产品图或写实商业摄影画面 |
| 同系列多张图的视觉规则跑偏 | [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2) · [EN](https://flux-art.cn/en/models/nano-banana-2) | 固定参考图与商品事实，做一致性图片编辑 |
| 单张图只有一个小区域需要快修 | [Nano Banana](https://flux-art.cn/zh/models/nano-banana) · [EN](https://flux-art.cn/en/models/nano-banana) | 使用局部重绘，只框选出错区域 |
| 信息图、文字区或版式需要精准改图 | [Seedream 5.0 Pro](https://flux-art.cn/zh/models/seedream-5-0-pro) · [EN](https://flux-art.cn/en/models/seedream-5-0-pro) | 只修改指定信息区，完成后逐字复核 |

## 五类常见问题速查

| 症状 | 先检查什么 | 最小修正 | 何时停止修补 |
|---|---|---|---|
| 边缘缺损、白边或锯齿 | 与原图逐段对照商品轮廓 | 框选最小边缘区域，用局部重绘补齐轮廓 | 主体比例或多个边缘同时错误时，回原图重做 |
| 阴影方向错误、商品像悬浮 | 接触点、主光方向和阴影落点 | 只改商品底部接触阴影，不动主体和背景 | 商品位置或透视也错误时，不再单独修阴影 |
| 玻璃、金属等反光失真 | 材质纹理、反射边界和商品结构 | 小高光异常做局部修正；材质整体不可信则重做写实产品图 | 修反光时带动轮廓或标签变化，立即回退 |
| 文字错字、粘连或信息不一致 | 与已确认文案逐字比对 | 只框选错误文字区做精准改图，完成后再次逐字校对 | 多处文字、层级和版式同时错误时，重做整个信息区 |
| 系列款构图、色调或留白跑偏 | 对照同一组参考图、比例和商品事实 | 固定参考集与画面规则，每次只替换当前商品 | 单图结构已错时先修单图，不把错误图放入系列参考集 |

**封口看起来打开时，不要直接按缺边处理。** 先用同版原片确认封签及盖缝，再比下载图和店铺显示。裁切遮挡就换版位；开箱原片误挂就换正确原片；候选新增缺口时直接回退，别补画成未开封。[包装封口与实拍验收](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/product-package-seal-editing.md)

## 可直接使用的最小修正提示词

边缘缺口：

```text
仅修复商品左下角边缘的缺口，保持瓶身比例、白色材质、Logo、标签位置、背景和光线不变，不新增物体。
```

接触阴影：

```text
仅修复商品底部的接触阴影，使阴影紧贴台面并与左前方主光方向一致，保持商品结构、颜色、标签和背景不变。
```

文字错误：

```text
只把右上角标题更正为“轻盈保湿”，保持文字层级、字号、颜色、商品和背景不变。
```

## 交付前验收

- [ ] 商品轮廓、比例、颜色、材质、Logo 和标签位置与原图一致
- [ ] 本轮只修正了一个目标，没有改变其他已正确区域
- [ ] 阴影与反光符合当前画面的接触关系和光线方向
- [ ] 所有文字已按确认稿逐字复核
- [ ] 系列图片使用同一套参考图、比例和画面规则复核
- [ ] 平台规则、素材权利与最终成品均已人工确认

## 连续失败时的停止线：回退、重建还是转人工

同一个已核实问题在连续、可比的复测中仍存在，或每次修正都会破坏另一处已通过区域时，停止在当前结果上继续叠加修改。先确认最后一张可用母版和证据缺口，再选择下一条路径。

| 观察到的信号 | 停止线 | 下一步 |
|---|---|---|
| 上一版正确，本轮才出现结构、颜色、包装字或 Logo 漂移 | 当前结果不再作为参考图 | 回到最后通过版本，只保留一个修改目标，并重新记录前后对照 |
| 原始素材本身看不清标签、接口、材质或完整 SKU | 不再要求模型猜测缺失事实 | 补拍或补齐包装稿、参数表、准确文案，再重建任务 |
| 连续复测都无法保留精确文字、受保护品牌元素或关键商品细节 | 不再用生成结果近似交付 | 将原图、通过母版、失败图、准确文字和差异位置交给设计或合规人员处理 |
| 母版正确，只有裁切、压缩、格式或尺寸不符合渠道要求 | 不再返回模型生成 | 从母版重新导出衍生文件，并按当前渠道规则复核 |

转人工时的最小交接包包括：未经覆盖的原图、最后通过版本、失败结果、唯一修改项、商品事实来源、目标渠道要求和本轮复核结论。交接不是放弃验收，而是把无法由当前生成式步骤可靠完成的部分交给明确负责人。

## 渠道退回：先判断生成、导出还是规格变更

渠道退回不是一种单独的画面症状。先把退回文件、已验收母版和当前渠道要求放在一起，确定问题出现在哪一层，再做最小修正。

| 问题层 | 判断证据 | 最小修正 | 重新验收 |
|---|---|---|---|
| 生成或编辑错误 | 母版里的商品结构、材质、包装字、Logo 或指定保留区已经错误 | 回到真实原图或最近通过版本；需要整体重做时用 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)，需要参考图编辑时比较 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)或 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2) | 按本页五类问题逐项复核，只推进一个修改目标 |
| 导出错误 | 母版正确，只有渠道文件的裁切、压缩、格式、尺寸或清晰度不符 | 保留母版，只重新导出衍生文件，不让模型重画商品 | 对照[合规与渠道交付清单](06-compliance.md)核对当前规格来源、可读性和 SKU |
| 规格或需求变更 | 退回理由引用新的尺寸、活动文案、图片用途或商品范围 | 建立新版本，记录变更来源与受影响范围；整套图可进入[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)，多规格任务可进入 [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch) | 新要求按新版本完整验收，不能沿用旧版 `approved` 结论 |

不要覆盖退回文件，也不要把渠道审核意见自动理解为模型质量问题。保存退回原因、责任层和修正结果，后续才能判断应改生成、改导出还是更新规格。

## 商品颜色异常：色偏、显示差异还是 SKU 换色

看到“图片颜色和实物不一样”时，先暂停批量扩图。用同一件实物、批准色卡、完整 SKU 和中性光线下的照片建立基线；不要直接吸取屏幕颜色，也不要把生成图当作标准色。

1. **复核拍摄条件**：让灰卡或色卡与商品处在同一光线，检查混合光、自动白平衡、曝光和环境反射。无法稳定复现时先重拍。
2. **复核显示条件**：在团队约定的可靠显示环境中查看原文件。若只有一台屏幕异常，记录设备、显示模式和亮度，不为单一设备修改已验收母版。
3. **核对商品版本**：确认参考实物、包装和色卡属于同一完整 SKU。不同批次或颜色 SKU 不得混作一套基线。
4. **选择最小动作**：拍摄造成的已确认色偏可有限校正；真实在售的另一种颜色走 SKU 换色；证据冲突时暂停。

| 判断 | 可执行动作 | 停止条件 |
|---|---|---|
| 原图白色或中性区域整体偏暖、偏冷，实物与批准色卡一致 | 先按真实基线校正白平衡；需要 AI 辅助时可进入[产品精修](https://flux-art.cn/zh/ai-ecommerce/product-retouch)，只处理已确认的色偏或光影 | 色卡与实物不在同一光线、材质高光被抹平，或校色带动 Logo、标签、轮廓变化 |
| 已验收文件在多数可靠设备一致，仅某一显示器偏色 | 保留母版，校验该设备的显示模式、亮度和色彩配置 | 没有证据证明源文件错误时，不重新生成商品 |
| 目标是另一个真实在售颜色 SKU | 准备目标 SKU 实物图、批准色卡和 SKU 映射，再使用[产品换色](https://flux-art.cn/zh/ai-ecommerce/product-recolor)制作候选 | 目标色没有实物依据、不同 SKU 资料冲突，或结果改变材质、包装与结构 |
| 无法确认真实颜色，或实物、色卡、包装资料互相矛盾 | 暂停并交由商品负责人确认；必要时按固定光线重拍 | 不用提示词或屏幕取色猜测商品事实 |

针对已确认的拍摄色偏，可以从最后通过母版做一次限定编辑：

```text
仅校正整张商品照片因拍摄白平衡造成的偏黄，使商品颜色与同光线下的批准色卡一致；保持商品轮廓、材质纹理、高光、Logo、标签文字、背景和阴影结构不变，不创建新的颜色版本。
```

输出后并排查看实物基线、旧图和新图，检查目标颜色、材质高光、包装文字、Logo、阴影及所有未要求变化的区域。只有目标偏差消失且没有新增变化时才建立新母版；真实 SKU 换色则必须按目标 SKU 单独验收。

## 商品图上传后颜色不一样怎么排查

先留存同一 SKU 的已验收母版与实际上传文件。页面主图和缩略图若不一致，分别确认页面加载的是哪一份图片；能取得实际图片时保存原文件，不用截图替代。在同一设备、同一支持色彩管理的查看工具中并排打开可取得的文件，再与页面显示对照。

| 最早看见差异的位置 | 下一步 |
|---|---|
| 上传文件已经与母版不一致 | 检查导出设置、文件内嵌的 ICC 色彩配置和导出版本。先用母版重导一张试样，不改母版。 |
| 上传文件正常，页面取到的图片不同 | 核对商品是否引用了正确的文件版本，以及主图与缩略图是否由不同副本交付。换一张试样后，以实际版位复验。 |
| 取到的同一文件在一个查看环境正常，另一个异常 | 在同一屏幕复核查看器或浏览器，再换一台可靠设备验证；不要靠某张截图把偏差直接归因于商品。 |

若渠道明确要求 sRGB，先确认母版的源色彩配置，再把交付副本**转换**到 sRGB；不要把只是**指定**一个新配置当作转换。指定是告诉工具怎样解释原有颜色数值；转换则按已知源配置计算目标色彩空间的数值。源配置不明时先找拍摄或编辑记录，不通过试贴标签猜值。参阅 GIMP 的[指定配置](https://docs.gimp.org/3.0/en_GB/gimp-image-color-profile-assign.html)与[转换配置](https://docs.gimp.org/3.0/en_GB/gimp-image-color-profile-convert.html)。

先用一张有明显颜色差异的代表性 SKU 试样复验实际商品页与缩略图。确认颜色仍符合实物或批准色卡后，再把同一导出流程应用于受影响的渠道文件；其他渠道或正确的母版无需一并替换。

## 商品比例异常：先分清拍摄透视和真实结构

“商品看起来更宽、更短或一端更大”可能来自拍摄距离、机位和透视，也可能是生成或编辑改变了结构。先用同一完整 SKU 的事实证据诊断，不能凭单张斜拍图决定真实比例。

### 建立四项对照

1. **正视基线**：准备正面和侧面尽量平直的清楚照片，标明拍摄面，不混用其他 SKU 或包装版本。
2. **尺寸来源**：记录真实长、宽、高或关键部件尺寸及来源；尺寸不确定时暂停，不从图片反推精确数值。
3. **尺度参照**：需要展示大小关系时，使用尺寸已知且与商品处在同一平面的参照；远近位置不同的物体不能直接比较。
4. **拍摄记录**：保留原始图、相机距离、机位方向与裁切范围。没有可靠记录时，用稳定机位重拍一组可比照片。

| 观察 | 判断 | 下一步 | 停止条件 |
|---|---|---|---|
| 正视图与尺寸表一致，只有近距离斜拍前大后小 | 拍摄透视问题 | 优先调整拍摄距离与机位重拍；有真实基线后，可用[产品精修](https://flux-art.cn/zh/ai-ecommerce/product-retouch)处理已确认的透视变形 | 修正带动轮廓、接口、标签或包装文字变化时回退 |
| 多个角度中同一部件都与尺寸表冲突 | 结构错误 | 回到真实素材或最后通过母版；需要重建产品图时评估 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2) | 不在错误图上继续拉伸或补画结构 |
| 正视图、尺寸表或尺度参照互相矛盾 | 证据不足 | 暂停编辑，由商品负责人确认正确 SKU 和尺寸来源后再重拍 | 未取得一致证据前不生成“正确比例”候选 |
| 结构正确，只需限制画面内的视角变化 | 有界编辑 | 从原图或最后通过版本开始；可比较 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)或 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)，一次只改透视或构图 | 任一未要求变化区域发生偏移时停止并回退 |

限定修正提示词：

```text
仅修正拍摄造成的透视变形，使商品正面边线与已提供的正视参考一致。保持真实长宽比例、接口数量与位置、Logo、标签文字、颜色、材质、背景和阴影不变；不要拉长、压扁或新增商品结构。
```

验收时把新图、正视图、侧视图和尺寸表并排，在相同显示尺度下逐项检查轮廓、关键部件位置和尺度关系。需要展示多角度或尺寸规格时，可在[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)中组织对应模块，但尺寸数字仍必须来自真实资料。

## 亮面商品异常：先分清高光、环境反射和材质错误

玻璃、金属、釉面、亮漆和透明包装都会记录拍摄环境。先保留原始未裁切文件，并为同一完整 SKU 准备材质说明、稳定光线下的补拍和最后通过母版；不要从一张生成图推断真实材质。

### 建立材质证据

1. **表面基线**：记录真实材质、涂层、透明或磨砂区域，以及应保留的纹理、接缝和边缘。
2. **拍摄基线**：保留光源方向、柔光或硬光条件、机位和周围环境；亮面中的窗户或摄影棚轮廓可能是真实反射。
3. **角度对照**：至少比较两个可核验角度。高光会移动，但商品轮廓、表面纹理和透明关系不应无依据改变。
4. **文字与结构保护**：标出标签、Logo、接口、透明窗口和边缘等不能随光影修正改变的区域。

| 观察 | 判断 | 最小动作 | 停止条件 |
|---|---|---|---|
| 轮廓、纹理和透明度与实物一致，只有一处高光过硬、断裂或遮挡标签 | 局部光影问题 | 优先调整光源重拍；有可靠基线后，可用[产品精修](https://flux-art.cn/zh/ai-ecommerce/product-retouch)限定修正该处高光或阴影 | 高光修正带动材质纹理、颜色、文字、边缘或阴影变化时回退 |
| 亮面映出窗户、摄影棚或周围物体，换机位后反射随之移动 | 环境反射 | 调整遮光板、柔光、机位或背景后重拍 | 不把真实反射当作商品结构或表面缺陷去抹除 |
| 金属像塑料、玻璃变浑浊，或多个角度的纹理、透明度与反射关系都不可信 | 整体材质错误 | 回到真实素材或最后通过母版；需要重建写实产品图时评估 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2) | 不在错误材质上继续叠加局部修补 |
| 只有一个已证实区域需要限定编辑，其他商品事实可靠 | 有界参考图编辑 | 从同一通过版本开始，可分别比较 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)的 Flare 与 Sunburst，一次只改一个反光区域 | 任一未要求变化区域漂移时停止并回退 |
| 同款实物、材质说明或稳定光线对照缺失 | 证据不足 | 暂停编辑并补拍、补材质资料 | 不让模型决定真实材质或涂层 |

限定修正提示词：

```text
仅柔化商品右上方已标出的硬高光，使其与提供的稳定光线参考一致。保持真实材质纹理、透明度、商品轮廓、接缝、标签文字、Logo、颜色、背景和阴影不变；不要改变其他反射区域，不要把金属改成塑料或把透明材质改成不透明。
```

验收不能只放大查看修过的高光。把候选图与实物参考、原图和最后通过母版并排，检查整图的纹理连续性、透明关系、边缘、文字、颜色与阴影。目标反光已改善但材质身份或商品事实发生变化，仍应判为失败。

## 透明抠图的边缘或商品细节不对，怎么排查？

需要从商品照片中提取指定主体并得到透明 PNG 时，可先使用 [Flux Art 智能抠图](https://flux-art.cn/zh/ai-tools/remove-background)（[Background Remover English workspace](https://flux-art.cn/en/ai-tools/remove-background)）。工具页说明可填写希望保留的主体，并提醒输出的细节和构图可能改变；不要把透明背景等同于商品细节已通过验收。

1. **先确认目标**：只需提取主体时走智能抠图；要让完整商品进入新场景时，使用[一键换背景](https://flux-art.cn/zh/ai-ecommerce/product-background)。
2. **检查轮廓**：把 PNG 放到与商品颜色有反差的背景上，查看锯齿、白边、缺口、误删孔洞和残留背景；在浅色与深色背景分别预览，避免只在单一底色上判断。
3. **对照商品证据**：并排查看原图与提取结果，逐一核对标签、Logo、配件数量、颜色及透明或反光部位。工具结果若改变了商品事实，退回原图，不以提示词继续叠加修补。
4. **确认交付用途**：在目标版位的实际尺寸下检查边缘与裁切；结果未能可靠分离或细节资料不足时，保留原始商品照片并交给人工处理。

如果问题只在轮廓边缘，可重新整理更清晰的原图并明确要保留的主体；如果结构、文字或多个部件同时改变，停止使用该候选。智能抠图的输出不替代商品资料、渠道规格或最终人工验收。

## 商品照片里的杂物移除后，背景或商品边缘不自然怎么办？

若目标是从现有照片中清掉路人、桌面杂物或其他局部对象，可先用 [Flux Art 智能消除](https://flux-art.cn/zh/ai-tools/object-remover)（[Object Remover English tool](https://flux-art.cn/en/ai-tools/object-remover)）。当前工具页说明：输入一张静态原图，涂抹要移除的物体，AI 尝试依据周围画面补全背景；附加要求可选填。它不是透明抠图，也不是把整件商品放进新场景的换背景工具。

1. **检查选区**：不要把商品本体、标签、透明部件或要保留对象一起涂进去；相邻对象容易受补全影响时，在要求中明确写出要保留的对象。
2. **观察修补区**：比较原图与结果，检查重复纹理、断裂线条、透视、阴影和接触边缘。背景重建看起来顺畅，不代表商品本身没有改变。
3. **核验商品事实**：放大查看轮廓、Logo、包装字样、配件数量和反光结构。被移除物体遮住的区域原图没有证据时，不把生成补全部分当作商品真实结构。
4. **按目标换工具**：只要透明主体时改用[智能抠图](https://flux-art.cn/zh/ai-tools/remove-background)；要更改完整商品所处环境时用[一键换背景](https://flux-art.cn/zh/ai-ecommerce/product-background)；需要改变选区内容而非清除后补背景时查看[局部重绘](https://flux-art.cn/zh/ai-tools/local-repaint)。

如果修补区覆盖商品边缘、文字或关键结构，或多轮结果仍无法与原图证据对应，停止继续叠加编辑，回到未修改原片并由人工处理。

## FAQ

**Q：为什么不把所有问题一次写进提示词？**

一次改多个变量，很难判断哪一项修正带来了新的偏差。先处理影响商品事实的结构问题，再处理局部边缘、光影和文字，复核路径更清楚。

**Q：局部问题应该先选哪个模型？**

单张图的小范围修正可用 Nano Banana 做快速图片编辑；信息图或文字区的指定修改可用 Seedream 5.0 Pro；需要保持一组图片一致时使用 Nano Banana 2。

**Q：反光不自然时应该局部修还是整图重做？**

只有一个小高光异常时可局部修正；如果材质纹理、轮廓和反射关系同时不可信，应回到原始素材，用 GPT Image 2 重新制作写实产品图。

**Q：什么情况算达到停止条件？**

目标问题已经消失，商品事实没有改变，其他正确区域也没有新增偏差时即可停止。若一次修正引入新的结构、Logo、标签或文字问题，应回退而不是继续叠加修补。

## EN Summary

This Flux Art troubleshooting guide uses a fixed decision order for ecommerce images: compare against the source, classify the issue as local or global, change one variable, choose the model by task, and stop when the target defect is fixed without altering verified product facts. Use GPT Image 2 for a full photorealistic product-image rebuild, Nano Banana 2 for consistent image editing, Nano Banana for a small local edit, and Seedream 5.0 Pro for infographic or precise image editing. Always review product structure, labels, text, lighting, platform rules, and asset rights before delivery.

For a subject cutout, the [Flux Art Background Remover](https://flux-art.cn/en/ai-tools/remove-background) can export a transparent PNG from a described subject, but its page warns that details and framing may change. Compare the output with the source on light and dark backgrounds, inspect edges and product details, and retain the original if the result changes verified facts. Use [Background Replace](https://flux-art.cn/en/ai-ecommerce/product-background) when the complete product needs a new scene.

For an unwanted object in an existing photo, use [Flux Art Object Remover](https://flux-art.cn/en/ai-tools/object-remover). The current tool page describes a single static source image, a brush selection and optional instructions; it attempts to fill the surrounding background. Protect nearby items in the selection and, when needed, state what must remain. Compare the repaired area with the original, then inspect product edges, labels, reflections, shadows and perspective. If the removed object hid product details, the reconstructed area is not proof of the real product. Choose Background Remover for a transparent subject cutout, Background Replace for a new scene, or Local Repaint when the selected area should be changed rather than simply removed.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
