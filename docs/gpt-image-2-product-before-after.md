# GPT Image 2 商品前后对比图：怎样用实拍做出可信的对照？｜Flux Art

做 GPT Image 2 商品前后对比图，先拍到同一件商品的两个真实状态，再用 Flux Art 的 GPT Image 2 图片编辑尝试非关键背景或版式草图。比如展示折叠收纳架从展开到收起，用同一台相机拍两张照片，保留铰链、底部接触线和比例。不要把展开图交给模型生成一个从未拍摄的折叠状态；拿不出第二张实拍，就补拍或改用单图说明。

## 哪些可以编辑，哪些必须来自实拍？

| 要让买家看懂什么 | 应保留的证据 | GPT Image 2 可以辅助什么 |
|---|---|---|
| 同一件商品展开和收起的样子 | 两张实拍、相同的机位和可比较的尺度 | 试双栏留白；清理远离商品的背景干扰 |
| 安装前后的变化 | 同一现场、同一方向，保留固定点和配件 | 试标题位置；不补造固定件或遮住安装痕迹 |
| 承重、防水、清洁等效果 | 对应条件下的真实记录，而不是视觉草稿 | 只做不改变证据的外围版式；没有记录就不做效果对比 |

要比较两件不同商品的规格，请用 [A+ 同系列商品对比图指南](a-plus-product-comparison.md)。这里比较的是一件商品的真实状态，不能把不同型号、颜色或配件组合混在一组图里。

## 从两张实拍到手机详情页

1. **先划定比较条件。** 拍折叠收纳架时，在桌面标记架脚位置，相机固定在同一高度和角度，尽量保持光线一致。两张都留出架脚与台面交界。需要表达尺寸时，用已核准的数据标注，不从生成图反推。
2. **先排原图，再判断哪里需要改。** 在排版文件中分别放入原片，用可复用画框排列。对照共同参照物，不把收起后的架子单独放大到与展开状态一样高。如果只是两边背景杂乱，可以从 [GPT Image 2 中文模型页](https://flux-art.cn/zh/models/gpt-image-2)或 [English model page](https://flux-art.cn/en/models/gpt-image-2)进入图片编辑，分别从原片尝试一次背景整理。文案由排版工具加在图外。
3. **成对验收，再检查真实版位。** 在原图与编辑稿之间来回切换，检查架脚、铰链、孔位和比例有没有变。用「展开」「收起」这样明确的标签，不只靠左右位置区分。最终在手机页检查两张图是否都读得全；改为上下排时，状态标签仍须紧贴对应图片。[A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content)适合继续安排详情模块；如果目标版位不接受合成图，改用符合该渠道要求的实拍或单栏展示。

### 参考图编辑提示词：只清理远处背景

> 以这张折叠收纳架实拍为参考，只清理画面上方远处背景中的杂物。保留相机角度、商品在画面中的大小和位置、铰链、架脚、孔位、台面边缘及自然接触阴影。不折叠或展开商品，不新增配件，不生成文字。若无法保留商品边缘和台面交界，保留原画面。

给下一位编辑者交两张实拍、两张选定成片和一个排版文件。如果编辑前后出现结构或尺度变化，回到原片做排版，不用另一张生成图把差异磨平。

## FAQ

**Q：只有展开照片，可以用 GPT Image 2 画收起后的样子吗？**

可以尝试内部草图，但不能作为商品实际状态的证据。公开展示需要补拍同一商品，或仅展示现有实拍可证实的内容。

**Q：两张照片光线差很多，能只修较暗的一张吗？**

如果要比较颜色、材质或使用效果，先用一致条件补拍；单边提亮可能让读者误以为商品发生了变化。只是做非关键背景清理时，也要对照原片验收。

**Q：对比图为什么缩小后容易被看成两件套？**

缩略图可能看不清文字。让两个标签跟随各自图片，并写明「同一件商品的两种状态」；仍易误读时拆成前后两张详情图。

## EN Summary

Use two real photographs of the same product to show its before-and-after states. In Flux Art, GPT Image 2 can assist with incidental background edits or layout drafts, but should not synthesize missing product states or evidence of performance. Keep framing and scale comparable, label each state, and review the pair in the actual mobile placement.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
