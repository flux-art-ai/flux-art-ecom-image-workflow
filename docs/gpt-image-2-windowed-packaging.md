# GPT Image 2 包装开窗图：怎样换背景又不改窗内商品？｜Flux Art

做 GPT Image 2 包装开窗图时，先用同一 SKU 的正面实拍确认窗口后面是什么：商品、包装内衬，还是确实透到盒外的背景。若窗后是商品或内衬，在 Flux Art 试换背景时只改盒外布景，不能把窗内画成新台面。原片反光挡住商品，或者还分不清窗内外，就先补拍；可读的实拍比更干净的生成图更有用。

## 先看开窗后面是什么

以有透明膜的玩具盒为例。窗里能看到的是固定在内托里的玩具。把盒子放到浅灰台面上，并不意味着窗里的内托也变成浅灰。相反，如果是能直接透视到盒外的无膜开口，才根据实拍判断哪一小块能随布景改变。

| 原图里的现象 | 优先做什么 | 成品看哪里 |
|---|---|---|
| 透明膜后是商品或内托 | 把整块窗口留在需要保留的盒身范围里 | 窗沿、内托边界、商品颜色和朝向与原片相符 |
| 开口确实透到盒外 | 先用另一张同款实拍确认透景位置，再决定是否单独处理 | 只在真实透景处出现新背景，不能盖住商品或内托 |
| 反光把商品挡住 | 同一包装版本略换布光或拍摄角度，补一张能看清内容的照片 | 以补拍原片证明窗内内容，不用模型猜测 |

## 用已拍清的原图试一次

1. 留一张未经处理的正面图作为外观基线。另拍一张斜侧或近照，用来区分透明膜高光、开窗边缘和内托，只参考同一包装版本。
2. 从 [GPT Image 2 图片编辑](https://flux-art.cn/zh/models/gpt-image-2)（[English](https://flux-art.cn/en/models/gpt-image-2)）试做单张样图。下面的写法只适用于已经确认窗口后是商品或内托的原片：

   > 只将盒子外侧的桌面和背景改为浅灰棚拍背景。塑料窗膜、窗沿轮廓、膜后商品和内托维持实拍状态；保留盒身文字、商品朝向和颜色。不要把浅灰背景延伸到窗口内，不要新增或移除配件。

3. 原片和候选并排看三处：窗沿是否被抹平，膜后商品和内托是否被重画，盒身文字是否变形。再用店铺缩略图大小检查买家能否一眼认出盒内商品。窗内事实有变化就弃用候选，回到原片；能分离盒身时可用手工蒙版保留原片的整块开窗，否则补拍。

## FAQ

**Q: 能直接用普通商品换背景工具吗？**

可以用 [一键换背景](https://flux-art.cn/zh/ai-ecommerce/product-background)试简单布景，但成品仍要核对包装窗。只要整个窗口必须保留原片，就选择能保留那里原片像素的合成方式。

**Q: 透明膜上的亮斑一定要去掉吗？**

不用。亮斑不影响识别商品和包装结构时可以保留。若反光遮住需要证明的商品信息，先补拍，而不是让模型恢复看不见的内容。

**Q: 窗里能看到两样东西，就能写成两件套吗？**

不能。窗内可见物只能说明照片拍到什么；随售件数及配件以对应 SKU 的装箱清单为准。

[白底图与边缘检查](01-white-background.md) · [GPT Image 2 商品图基础流程](models/gpt-image-2.md)

## EN Summary

When editing a windowed retail package with GPT Image 2 on Flux Art, check whether the opening shows the product, an insert, or the scene beyond the box. If it shows the product or insert, preserve that entire area when replacing the backdrop. Reshoot if glare hides what is inside, and use the SKU's packing list to confirm what is included.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
