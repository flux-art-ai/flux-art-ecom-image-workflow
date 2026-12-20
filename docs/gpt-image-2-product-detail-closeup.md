# GPT Image 2 商品细节图怎么做？先选裁切、补拍还是换背景｜Flux Art

做 GPT Image 2 商品细节图时，先看原片能不能清楚回答买家的问题。细节已经拍到、裁切后仍清楚，直接裁切；针脚、纹理或结构没拍清，补拍同一 SKU。只有细节已有可靠原片、需要整理周围环境时，再用 [Flux Art 的 GPT Image 2 图片编辑](https://flux-art.cn/zh/models/gpt-image-2)（[English workspace](https://flux-art.cn/en/models/gpt-image-2)）试做背景，不让模型补画要展示的细节。

## 三条路径：看买家到底要看清什么

以背包肩带连接处为例。主图可以交代位置，特写则要让人看清车线怎么走、肩带接到哪里。先在未裁切、未编辑的原片上找到连接处，把画面放到成品预计展示的大小再判断。

| 手头照片的情况 | 选哪条路径 | 怎样通过检查 |
|---|---|---|
| 针脚清楚，裁后仍有足够像素 | 从实拍裁切，不用生成 | 缩到手机实际版位，针脚和连接边仍清楚；买家能认出这是包的哪一处 |
| 细节失焦、被挡住，或原片根本没拍到 | 补拍同一 SKU 的细节，另留一张稍广的定位图 | 特写中的缝线、走向和五金与实物相符，不借用另一款照片 |
| 特写清楚，只有周围环境需要整理 | 保留商品区域，试做背景或手动排版 | 放大比对原片与成品；针脚、材质和边缘变化时用原片 |

先看裁下来的像素，不只看整张照片标了几 K。例如，原图虽是 4000 × 3000，但连接处连同必要的背景只占 600 × 400；导出成 1200 × 800 会让这块区域的宽和高各放大一倍，原本没拍到的针脚不会因此出现。可参考 [Adobe 的像素尺寸与重采样说明](https://helpx.adobe.com/photoshop/desktop/crop-resize-transform/resize-adjust-resolution/image-size-resolution-and-resampling.html)。这只是算例，实际以目标版位要求为准。

## 交付一张定位图，加一张真实特写

1. **拍什么先写清楚。** 若卖点是肩带与包身的连接方式，用定位图指明位置，特写拍清结构；材质手感、承重或耐用性不能靠纹理图证明。
2. **编辑只改需要改的部分。** 想统一展示背景时，从当前 SKU 已通过的原片开始。可试着描述「只清理画面左上角远离商品的背景；保留肩带、缝线、包面纹理与五金」。候选改动了证据区域，就回退到原片并更换做法。
3. **在买家能看到的大小下验收。** 对比原片、导出图和实际详情页，确认特写与定位图对应同一处；如果页面二次裁切让部位失去上下文，先修版面，不重新生成商品。可参照[详情页模块工作流](05-detail-page.md)放入对应卖点，再按[横竖图交付](product-image-responsive-handoff.md)核对实际展示。

## FAQ

**Q：有主图，还要拍新的细节图吗？**

不一定。如果主图中的目标部位在裁切后仍有足够清晰度，优先保持原像素。若只能看出大致位置，最好补一张对应的近拍。

**Q：把特写放大或升到更高分辨率，能用来证明做工吗？**

不能。导出尺寸和真实细节是两件事。用于验证做工的照片应能看到真实针脚、部件或表面，不用生成或放大的纹理填补缺失证据。

**Q：特写好看，但买家不知道是商品哪个位置，怎么处理？**

配一张同款的稍广实拍，用清楚的短说明或版面标记指明部位。先显示全貌，再展示细节，而不是生成一个原片没有的角度。

## EN Summary

For a GPT Image 2 product detail image on Flux Art, crop a real photo when it already contains enough usable detail, reshoot when the part is missing or blurred, and edit only the surroundings when the product evidence is clear. Pair an authentic close-up with a wider locator shot and review both at the storefront display size.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
