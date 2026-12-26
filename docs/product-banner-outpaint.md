# 商品图扩图：方形商品图怎么改成横幅？｜Flux Art

商品图扩图适合已有一张完整的方形商品图，只差横幅文案位的情况。在 [Flux Art 智能扩图](https://flux-art.cn/zh/ai-tools/outpaint)里选 16:9，把方图放到画布一侧，让另一侧续出背景。先确认商品全貌已在原片里；若杯柄、瓶盖等已经被裁掉，就换一张完整实拍，别让 AI 补猜商品结构。扩图也可能改动原图内的字和细节，成品要和原片比对。

[智能扩图英文入口](https://flux-art.cn/en/ai-tools/outpaint) · [官网更新说明](https://flux-art.net/zh/changelog#image-expander)

## 先判断：需要扩背景，还是只要重新排版？

| 手头素材与目标 | 怎样做 |
|---|---|
| 商品完整，另一侧需要延续现有墙面或台面 | 用智能扩图做一张无字横幅底图，先试一侧。原场景地平线、台面接缝和光向都要接得上。 |
| 只需要纯色留白，商品及标签必须和原图完全一致 | 用排版工具新建横画布，按原比例放置已验收商品图，再填纯色或拼接背景。无需再生成商品。 |
| 要换布景、调整商品在图片里的表现，而不是加画布 | 用[一键换背景](https://flux-art.cn/zh/ai-ecommerce/product-background)处理布景；要指定参考图编辑内容时用 [GPT Image 2.5 中文工作台](https://flux-art.cn/zh/models/gpt-image-2-5)或 [English workspace](https://flux-art.cn/en/models/gpt-image-2-5)。这是和智能扩图分开的入口。 |
| 原片已经裁掉商品一部分 | 回素材库找完整的同 SKU 原片或补拍。只有空白背景能用想象补齐，商品外观要有实拍依据。 |

## 例：杯子放右边，文案留左边

1. 选一张杯口、杯把和杯底都完整的无字方图。保留原图作为参照，先确定横幅需要哪一侧排字。
2. 打开智能扩图，选择 16:9。把原图大小设为 100%，将原图拖到画布最右端。生成前看高亮范围：只想往左续背景时，左侧应有高亮，右侧不应再露出要生成的空隙。
3. 查看出图设置里的实际导出宽高。先做一张无字底图；拿不准版位时，先看渠道模板的桌面和手机版裁切，再决定需不需要缩小原图或另做窄版。
4. 用「对比原图」检查商品和画布接缝，下载后再看实际像素。只有底图和文案位都通过，才加经审核的标题。跨版位交付见[商品图横竖版交付指南](product-image-responsive-handoff.md)。

## 哪些变化会让这张图不能用？

- **商品变了**：杯把多出一道缝、瓶盖重画、标签字或 Logo 改了，都不能因为背景更好看就通过。回到原片；如果需要保留的细节不能随生成变化，用原片合成。
- **背景接不上**：沿原边缘检查墙角、层板和商品接触阴影。只要平坦色块就改用排版；需要真实台面和复杂反光且接不好时，优先换更宽的原片或补拍。
- **横幅有留白，页面没有**：把成品放进实际版位预览，检查手机版是否裁去标题位或缩得看不清。可单独导出窄版，别覆盖已经验收的宽幅母版。[白底与商品边缘的验收检查](01-white-background.md)也适用于构图调整后的成品。

## FAQ

**Q：只向左边扩，为什么上下也出现高亮？**

先检查原图是否缩小了。重新按官方方图示例设为 100%，拖到最右端，直到高亮只落在需要续画的位置，再提交一张。

**Q：商品区没有高亮，标签就一定不变吗？**

不一定。工具可能生成完整画面，不能按高亮范围推断原图区域像素不变。用对比滑杆看标签、轮廓和配件；要求原样保留时用原片做合成。

**Q：选 2K，能直接按固定像素交付吗？**

不能只看 2K 标记。导出宽高还随画幅与原图设置变化，以工具显示和下载文件为准。页面再裁切时，以实际版位预览为准。

## EN Summary

Use Flux Art Image Expander to turn a complete square product photo into a 16:9 banner when one side needs extra background for copy. Position the source photo to one side and inspect the highlighted area before generating. Compare the output with the source, especially the label, outline and joining edges. If the product is cropped in the source or its pixels must remain unchanged, use a complete photo and compose the banner without regenerating the product.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
