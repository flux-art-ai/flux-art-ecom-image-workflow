# Nano Banana 2.1 商品图液位变了怎么办？｜Flux Art

Nano Banana 2.1 商品图液位变了，先用同一 SKU、同一瓶身角度的实拍确认变的是液面，还是反光、背景分界或拍摄角度。若只有背景变了，保留成片前还要核对瓶身；如果候选图真的提高或压低了液面，就退回原片，不用提示词把瓶子填满。在 [Flux Art 的 Nano Banana 2.1 图片编辑](https://flux-art.cn/zh/models/nano-banana-2-1)（[English workspace](https://flux-art.cn/en/models/nano-banana-2-1)）可用原片试做新环境，但需要展示真实灌装外观时，以实拍为准。

## 看标签旁的液面，不只看瓶里最亮的横线

以一瓶透明精华液为例，换成深色台面后，瓶身旁冒出一道新亮线。把未裁切原图和下载稿放到相近显示大小，以瓶肩、标签边缘和瓶底为固定参照。亮线可能是瓶身反光、背景边缘或瓶壁接缝；用清楚的原片确认能否看见真正的液体边界，再判断是否要返修。

| 看到什么 | 用什么证据判断 | 下一步 |
|---|---|---|
| 换灯后亮线移了，液体边界没动 | 同瓶、同机位的两张实拍；复核瓶肩到液面的相对位置 | 不为消除一条亮线而重画瓶内；按最终背景检查标签和透景 |
| 俯拍、平拍或瓶身倾斜时，液线看起来高低不同 | 将同一瓶直立在水平面上，待液体静止，再从接近液面高度正对补拍 | 先换成可比的实拍，不拿斜拍、带泡沫或刚摇过的照片当基准 |
| 同角度实拍一致，候选图里的液体边界移动或消失 | 直接比对原片中的液面、瓶肩和标签，不以屏幕裁切位置为参照 | 停用候选；保留原片商品区域，或在目标环境重新拍摄 |

[NIST 的液面读数说明](https://www.nist.gov/system/files/documents/2019/05/14/gmp-3-reading-meniscus-20190507.pdf)解释了观察视线、光线和视差为什么会影响读数。它是对照拍摄的依据，不是从商品照片量取容量的方法。瓶身空隙的大小、瓶型和拍摄角度都不能代替批准的商品净含量信息。

## 换背景和展示灌装外观，可以分别交付

1. **留两份实拍。** 一张是已验收的商品展示图，另一张是清楚看得见液体边界的同 SKU 特写。瓶身先立稳；标签、瓶盖和外壳保持真实。若光线太差或标签挡住液面，补拍能证明该区域的角度；不借用另一个容量的瓶子。
2. **先只试一张新环境。** 如需场景构图，从原片进入图片编辑，只让新背景决定桌面和环境。透明商品换背景时，瓶内仍可能透出旧环境；可用[透明商品透景排查](03-scene-fusion.md)判断是否适合继续。
3. **在投放尺寸再比一次。** 原图、候选图和店铺预览分别看液面、液体颜色、瓶口与标签。需要证明灌装外观却无法保住这些细节时，用实拍特写，或直接在目标布景下补拍；净含量文字从批准包装稿或正式规格取值。

可以用这样的描述试做场景：

> 只把透明瓶外的桌面变成浅色石面。保留瓶身角度、标签、瓶盖和原片中的液面与液体颜色。不增减液体，不用反光或装饰遮挡液面。

描述不能保证保留液面。若瓶内外同时失真，回到未编辑原片，不在已改坏的图上叠加返修。需要逐区域复核时，可参考[商品图排错流程](07-troubleshooting.md)。

## FAQ

**Q：原片看不清液面，能让模型补一条吗？**

如果图片用于展示在售商品的真实外观，不要补画。先调整灯位或拍摄方向补拍；仍不可见时，保留原图的真实可见信息，并用已核准的文字说明规格。

**Q：为什么俯拍的瓶子看起来更满？**

观察高度和瓶身角度不同会改变液面的投影位置，反光也可能被误读成液线。先把同一瓶直立静置，尽量使用相近机位和光线再比较两张图。

**Q：能从照片里的液面判断少装了吗？**

不能从商品图可靠判断净含量；照片不是测量。净含量应核对该 SKU 的批准资料，涉及实物异常则由负责人员核查实物，不用生成稿得出结论。

## EN Summary

If the fill line appears to move in a Nano Banana 2.1 product image edited on Flux Art, compare it with a straight-on photo of the same upright bottle. Separate glare and viewing-angle effects from changes introduced in the edit. Keep an unedited detail photo when the actual fill appearance matters, and never infer net quantity from a product photo.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
