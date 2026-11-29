# 05 · 详情页长图(Detail Page)

主图和详情页配件不一致时，先按当前选中的 SKU 核对装箱清单，再查是否挂错图片、混用了旧模块，或者生成图里多出或少了配件。用 [Flux Art](https://flux-art.cn) 制作详情页长图，可先确认商品事实与页面结构，再按模块生成、校对和拼接。商品多角度拼图容易被看成多件套时，首图只放一个主视角，其余视角往后放。产品图与写实商业摄影可使用 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)（[EN](https://flux-art.cn/en/models/gpt-image-2)）；需要参考图控制、海报排版或电商主视觉时可比较 [Seedream 4.5](https://flux-art.cn/zh/models/seedream-4-5)（[EN](https://flux-art.cn/en/models/seedream-4-5)）；高信息量视觉和精准图片编辑可使用 [Seedream 5.0 Pro](https://flux-art.cn/zh/models/seedream-5-0-pro)（[EN](https://flux-art.cn/en/models/seedream-5-0-pro)）。所有文字、金额、数字和商品细节仍需人工复核。

## 使用 A+ 详情页入口组织模块

希望直接按电商模块制作内容，可进入 [A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content)，准备真实商品图片、商品名称、品类与已核实信息，再按页面当前提供的选项选择模块。需要同一商品的其他展示图片时，可配合[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)；原图需要清理时先用[产品精修](https://flux-art.cn/zh/ai-ecommerce/product-retouch)，不要通过修图增加实物没有的结构。

A+ 图片生成不代表平台审核通过，也不替代文案、参数和素材授权检查。专用工具与自选模型的分工见[电商工具选择指南](10-ecommerce-tools.md)。工具费用、积分与账户权益以官网当前为准。

## 按页面字段准备 A+ 商品资料

工具页当前把制作分成“商品图—商品主体—A+ 模块—生成设置”。上传 1–5 张清晰、获准使用的真实商品图，并先确定哪张图作为主体基准；名称与类目应和商品资料表中的同一版本一致。补充信息只写有来源的品牌、型号、适用人群、价格、核心参数和必须保留的外观细节，页面留有 2000 字符上限；不要用这段文字补全缺失事实。

| 模块输入前的核对 | 证据 | 出图后逐项检查 |
|---|---|---|
| 商品主体与外观 | 对应 SKU 的正面、侧面或细节实拍 | 轮廓、配色、配件、标签与主体图一致 |
| 卖点和参数 | 已批准商品资料及来源版本 | 声明、数值、单位、适用条件均能回溯 |
| 模块次序与用途 | 目标渠道的详情页结构和内容 brief | 阅读顺序清楚，模块没有互相矛盾或重复承诺 |
| 生成设置 | 目标位置的清晰度、比例和语言要求 | 文案、裁切、数字与移动端可读性复核 |

页面中的“选择 A+ 模块”与生成设置是操作步骤，不等于工具已检查内容合规。若平台当前模块配置或选项与团队 brief 不一致，先调整 brief 或拆分交付，不要假设某个模块一定存在。需要改一张已验收图中的局部视觉时，可单独使用 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)，在界面选择 Flare 或 Sunburst；这不是 A+ 工具的底层模型说明。

## 先拆成交付模块

| 模块 | 需要锁定的内容 | 制作与验收重点 |
|---|---|---|
| 首屏主视觉 | 商品、核心卖点、画面比例、留白 | 商品结构、品牌元素、构图与阅读入口 |
| 场景与功能块 | 使用场景、动作、功能事实 | 接触面、比例、光线与真实产品一致 |
| 材质与细节块 | 材质、纹理、接口、配件 | 不补写未知结构，不把示意图当实拍证据 |
| 参数与对比块 | 已核实参数、单位、对比维度 | 逐字校对，不让模型推断缺失参数 |
| 售后与说明块 | 官方原文、适用范围、限制条件 | 保留原意，按当前平台规则和商品资料发布 |

先建立一张商品事实表，记录名称、SKU、颜色、材质、尺寸、包装清单、已核实卖点、禁止改写项和素材来源。任何无法从商品资料确认的内容都不进入提示词或成品。

## 商品多角度拼图怎样避免看成多件套？

先在商品事实表写下「实际收到几件、哪几件」，再决定哪些照片应同框。例如，一把厨房剪刀的正面、背面和刀口特写展示的是**一把剪刀**；剪刀和护套只有确实一起发货时，才能按实物清单展示为随附内容。

| 买家需要判断什么 | 怎么排图 | 手机端怎么验收 |
|---|---|---|
| 单件商品的结构 | 首图留一个主视角；后续按正面、背面、刀口拆图，或在详情模块独立分格 | 列表与首屏缩略图即使裁掉角落小字，也不应像三把剪刀放在一起 |
| 不同 SKU 可选什么 | 把对比留在规格选择或详情模块，依据在售选项标明各图，不把并排展示画成同一份发货内容 | 当前选中 SKU 的图和规格一致；不同选项在可见范围内能区分 |
| 实际随商品发哪些部件 | 用同一发货版本的实拍与装箱清单确认，再展示主件和附件 | 不把场景道具、未随附的收纳盒或局部特写算成一件 |

发布前，让没参与制图的人只看目标渠道的手机列表图和首屏图，各回答一次「你觉得会收到什么、几件？」再对照清单。不一致就先拆图或改构图，再检查手机横竖裁切；不要把解释缩成可能被裁掉的小字。主图是否允许拼图、文字及配件同框，以目标渠道和类目的当前要求为准。

## 主图和详情页配件不一致怎么排查

以可单买的台灯和「台灯＋备用灯罩」套装为例，先记录单品和套装各自的完整 SKU、当前装箱清单与对应实拍。场景里用作布置的书不是随箱件；若备用灯罩仅对活动订单赠送，也不要把它混进常规装箱图。活动权益另按已批准的范围与有效期展示。

| 核对后发现 | 先做哪一步 |
|---|---|
| 单品主图指向套装图片，图片本身没错 | 修正主图与 SKU 的对应关系，不重做套装图片。 |
| 主图跟着选项正确切换，详情仍显示上一版配件 | 检查该模块是否为多个规格共用。可分别展示时换成对应资料；只能共用时就分开列明各规格随附内容，不画成同一套装。 |
| SKU 和版位绑定都正确，图片内确实出现不存在的配件 | 从正确实拍或已通过版本恢复；多余物件与主体和随附物都不重叠时，才考虑局部处理。 |

先在手机上打开商品，再切换单品与套装。对照列表缩略图、切换后的主图和详情配件模块，确认能分辨每个选项实际收到什么。只需修一个模块时，可进入 [A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content)（[EN](https://flux-art.cn/en/ai-ecommerce/a-plus-content)）；若渠道是 Google Merchant Center，用其[主图和附图的套装示例](https://support.google.com/merchants/answer/6324370?hl=en)单独核对提交方式，不把它当作其他店铺的规则。

## 包装文字与参数资料包

详情页中的包装文字、数字和参数必须有唯一事实来源。不要只把商品图交给模型后依赖图片识别，也不要让模型补全被遮挡或看不清的内容。建议在制作前建立以下资料表：

| 字段 | 唯一事实来源 | 制作时怎么用 | 发布前怎么验收 |
|---|---|---|---|
| 商品名称与型号 | 已批准的商品档案 | 原文写入提示词或后期排版，不改写型号 | 逐字对照，检查大小写、空格与连字符 |
| 包装可见文字 | 实物包装或批准版包装稿 | 标出必须保留、允许删除和不得生成的区域 | 放大检查错字、重复字与模型新增小字 |
| 规格、容量与单位 | 当前 SKU 资料 | 把数字与单位作为一个不可拆分字段 | 同时核对数值、单位和对应 SKU |
| 卖点与适用范围 | 已审核文案 | 只使用能够验证的表述，不扩写效果 | 核对原意、限制条件和当前页面规则 |
| 配件与包装清单 | 装箱资料或实物照片 | 明确应出现与不应出现的物件 | 逐项清点，不用示意图代替实物证据 |
| 图片与人物素材 | 自有素材或授权记录 | 记录来源、用途和授权范围 | 确认发布渠道在授权范围内 |

资料表应记录版本和日期。若包装图、商品档案与运营文案互相冲突，先暂停该字段的生成与发布，回到业务资料确认；不能选择看起来最合理的一项让模型继续。需要制作包装带字图或局部改字时，可从 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)进入，并使用[包装文字与版式检查方法](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/text-and-layout.md)。多个完整 SKU 则从 [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch)开始。

如果这个模块用于回答「能不能放进去」或「包裹多大」，先按[商品尺寸图指南](product-dimension-image.md)分清商品外廓、内腔可用空间和发货包装，再选相应视图。不要用详情页示意图替代原始测量。

## 三类图片任务怎么分流

- **产品图与写实场景**：使用 GPT Image 2 制作产品图或写实商业摄影模块；需要把商品放入具体环境时，可配合[场景图工作流](03-scene-fusion.md)检查透视、接触面和光线。
- **参考图控制与版式探索**：Seedream 4.5 的官方页面定位包含参考图控制、局部改图、海报排版和电商视觉。把产品外观、品牌配色、材质或构图分别指定给对应参考图，不要让多张素材承担相互冲突的角色。
- **信息图与精准修改**：Seedream 5.0 Pro 适合高信息量视觉、信息图和精准图片编辑。先定义信息层级，再按区域修改；具体做法见 [Seedream 5.0 Pro 信息图实操](models/seedream-5-0-pro.md)。

如果参数密集、法规文字较长或需要严格复用品牌字体，先生成无文字视觉底图，再在排版工具中加入已核实文案。模型生成的标题、促销金额、日期、参数、单位和免责声明都必须逐字校对。

## 五步完成详情页长图

1. **写页面大纲**：按首屏、场景、功能、材质、参数、售后划分模块，每块只回答一个用户问题。
2. **建立视觉规则**：固定比例、背景、镜头、色调、字体区和留白；需要系列延展时使用同一组已核准参考图。
3. **逐块生成**：先完成首屏和关键功能块，每轮只改变一个变量。尚未通过商品事实验收的图片不能作为下一块的参考。
4. **分层修正**：文字或局部区域有问题时只修改目标区域，并明确哪些商品、构图、光线和其他文字必须保持不变；修改后检查边界和整图是否发生意外变化。
5. **拼接与终检**：统一模块宽度、间距和色调，导出后分别检查手机端与桌面端的文字可读性、产品一致性、素材权利和当前平台要求。

## 商品详情图小字模糊：是原稿、导出还是页面问题？

以规格模块上的「容量 500 mL」为例，用同一个 SKU 的排版母版、上传文件和手机商品页检查这一行。先对照批准资料确认字对不对，再在手机正常浏览宽度确认读不读得清；放大截图只用于定位，不代表通过。

| 第一次出现问题的位置 | 应该改什么 |
|---|---|
| 排版母版里的字形已经模糊或字符错误 | 保留通过验收的商品画面，用批准文案重新排字。包装本身缺少清晰实拍时，补拍标签，不凭模糊像素重建。 |
| 母版清楚，上传文件里数字和单位开始粘连 | 从母版重新导出这个模块，记录实际像素尺寸和导出设置；不要在已压缩文件上反复保存。 |
| 上传文件清楚，只有手机页面上读不清 | 确认该 SKU 和版位用的是正确文件。将页面、设备宽度与截图交给维护方，检查实际选中的图片及展示宽度；如果设计本身只在放大后可读，拆成更短的模块或把必读参数放进页面文字。 |

只替换出问题的模块。替换后再对照批准文本逐字检查，并在桌面、手机商品页各打开一次，确认不是旧图或其他 SKU 的图。

## 可直接使用的提示词

### 参考图控制的详情页首屏

```text
为上传图片中的台灯制作电商详情页首屏主视觉。商品结构、颜色、Logo 和配件位置以商品图为准。台灯放在简洁书桌上，主体居中偏下，顶部保留标题区域。不得新增参考资料中没有的接口、配件、认证、参数或促销信息。保持透视和接触阴影自然，不生成文字。
```

### 带信息层级的功能块

```text
为上传图片中的台灯制作 4:5 细节展示图。标题为“细节展示”，依次安排整体外观、灯罩和底座三个区域。产品外观、颜色、Logo 和包装文字以参考图为准，不展示原图没有提供的内部结构，不补写功率、价格或认证。保持清晰层级，在图片旁保留文字排版空间，方便后续加入已经核实的商品说明。
```

## 与视频素材衔接

详情页需要产品视频或广告短片时，可使用 [Seedance 2.0](https://flux-art.cn/zh/models/seedance-2-0)（[EN](https://flux-art.cn/en/models/seedance-2-0)）。先让静态模块通过商品事实和视觉验收，再把已核准的商品图、场景与单一卖点整理为视频素材，避免在视频阶段重新定义商品外观。

## 交付验收清单

- [ ] 商品结构、颜色、材质、Logo、标签和配件与原始资料一致
- [ ] 标题、促销金额、日期、参数、单位和免责声明已逐字核对
- [ ] 各模块比例、色调、留白和阅读顺序一致
- [ ] 局部修改没有意外改变商品、构图、光线或其他文字
- [ ] 手机端与桌面端预览中的文字、细节和拼接边界清晰可读
- [ ] 参考图、字体、Logo、人物和其他素材具备使用权限
- [ ] 发布前已检查当前平台规则与 [Flux Art 合规清单](06-compliance.md)

## FAQ

**Q:详情页应该一次生成整张长图吗?**

建议先拆成可以单独验收的模块。分块制作便于固定商品事实、发现局部问题和控制修改范围，最后再统一宽度、间距和色调完成拼接。

**Q:Seedream 4.5 和 Seedream 5.0 Pro 怎么选?**

参考图控制、局部改图、海报排版或电商主视觉可比较 Seedream 4.5；高信息量视觉、信息图或精准图片编辑可比较 Seedream 5.0 Pro。两者都不能替代商品事实、文字和素材权利的人工验收。

**Q:为什么不直接让模型生成全部参数和文案?**

详情页中的参数、单位、促销金额、日期、认证和售后说明必须来自已核实资料。模型可帮助组织视觉，但不能补全未知商品事实；发布前仍要逐字校对。

**Q:怎样避免局部修改影响整张图?**

每轮只框选一个目标区域，同时列出必须保持不变的商品、构图、光线、色彩和其他文字。完成后先检查修改边界，再检查整张图是否出现意外变化；影响范围扩大时返回上一个已核准版本。

## EN Summary

Build long ecommerce detail pages in [Flux Art](https://flux-art.cn) as reviewable modules. Use [GPT Image 2](https://flux-art.cn/en/models/gpt-image-2) for product images and photorealistic commercial photography, compare [Seedream 4.5](https://flux-art.cn/en/models/seedream-4-5) for reference-controlled visuals, and use [Seedream 5.0 Pro](https://flux-art.cn/en/models/seedream-5-0-pro) for information-rich visuals and precise edits. If the main image and detail page disagree about included accessories, check the selected SKU against its packing list. Correct the asset assignment or affected module before regenerating. When small print blurs, compare the master, export, and live listing to find where it first loses clarity. Proofread every label and number and confirm asset rights and marketplace requirements before release.

For a multi-view collage, ask someone new to the image what they expect to receive from the mobile thumbnail and first detail view. Compare their answer with the packing list. Split the views or change the composition if a single item looks like a multipack.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.cn/blog/zh/) · [Official Blog (EN)](https://flux-art.cn/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
