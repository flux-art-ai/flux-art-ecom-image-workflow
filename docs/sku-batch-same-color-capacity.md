# SKU 批量图同色不同容量怎么做？｜Flux Art

SKU 批量图同色不同容量时，可以共用背景、机位和版式，但不能把一款杯子的照片改个容量数字就当成另一款。先为每个完整 SKU 准备对应实拍和批准规格；用 [Flux Art SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch)（[English workspace](https://flux-art.cn/en/ai-ecommerce/sku-batch)）整理成一致的展示图，再逐款核对下载文件和买家选中该规格时看到的页面。

## 同色只省布景，不省规格证据

以同色保温杯的 350 mL 和 500 mL 两款为例。两款可以用同一个浅灰背景和相同拍摄方向，但杯身高度、标贴位置或杯盖可能不同。主图做居中裁切以后，两只杯子会看起来一样大；买家若需要比较实际尺寸，应使用同尺度实拍或已核准的尺寸表，不能从两张各自裁满的主图推算。

| 可以共用 | 应按规格独立准备 | 看到什么就退回 |
|---|---|---|
| 背景、光线方向、版式、文字样式 | 每款的正面实拍、标贴近照、批准容量和单位 | 同色正确，杯身或杯盖是另一款 |
| 文件命名规则、导出尺寸、验收顺序 | 完整 SKU、文件版本、商品页对应选项 | 文件名称对了，实际图片或页面却仍引用旧规格 |
| 系列场景的构图参考 | 要展示相对大小时，同机位与同尺度的两款实拍 | 图片用自动拉伸或放大暗示容量差异 |

容量是资料字段，不是由杯身高度或图片里的液面推导出来的数字。标贴看不清时，使用正式规格做独立文字层，或补拍该款实物；不要在别款成片上换数字。

## 从两个样本开始，再放进同一系列

1. **给每款建立一行。** 记录完整 SKU、真实容量与单位、原片文件、图位、导出文件和验收人。示例：`cup-gray-350ml` 对应 350 mL 的原片和主图；`cup-gray-500ml` 另列。已有编号规则可沿用[系列款 SKU 文件映射](04-series-consistency.md)。
2. **分别确认原片，再统一画面。** 在工具中填写完整 SKU 标签，不把「灰色」和「350 mL」拆成两个标签。试一张后查看主体、杯盖和原有标贴。如果一批里不能清楚对应哪张实拍属于哪款，就按规格分开做代表图；不依赖上传顺序、标签或模板自动认款。
3. **检查导出，也检查选款结果。** 打开每个文件核对画面和数字，再从买家实际会进入的商品页选 350 mL、500 mL 各看一次，检查主图、缩略图和规格文字是否切到对应版本。Google 的[商品数据建议](https://support.google.com/merchants/answer/7380908?hl=en-EN)也强调让买家到达对应变体；具体图位规则仍按所用渠道确认。

适合共享的制作说明：用同一浅灰背景、相近机位和一致留白，不改变商品外壳；品牌标志、杯盖和容量标贴分别以各自实拍为准。需要跨规格并排说明时，另外做[商品对比图](a-plus-product-comparison.md)，不要把两款在同一张选款图里呈现成一套发货。

## FAQ

**Q：同色、不同容量，但两张图很像，能直接复用主图吗？**

先查两个 SKU 的实际外观和渠道规则。若有可辨的外壳、标贴、杯盖或包装差异，就为各款使用自己的原片。即使交付同一风格，两条商品记录的规格和图片绑定仍要分别验收。

**Q：500 mL 只有旧图，能把 350 mL 放大再替换标签吗？**

不能靠放大或替换文字证明真实外观。先回收该款的合格原片，或按实际商品补拍；等资料对齐后再复制版式。

**Q：两份下载图都对，店铺切到 350 mL 却没换图，要重做吗？**

先查商品选项绑定的图片和实际预览。正确文件已存在时应修复绑定或发布状态，不必重新生成。

## EN Summary

For same-color SKUs with different capacities, reuse the background and layout, not another variant's product photo. In Flux Art SKU Batch, enter each full SKU separately and review its export against an approved photo and capacity record. Test the actual storefront selection as well as the downloaded file.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
