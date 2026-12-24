# 商品批量抠图怎么选主体？自动识别、全局指定与单独指定｜Flux Art

商品批量抠图怎么选主体？一张图里只有一个明显商品，用自动识别；整批都要保留同类商品和相同配件，用全局指定；同批要留的部件因图而异，用单独指定。在 Flux Art 的[批量抠图工具](https://flux-art.cn/zh/ai-tools/batch-cutout)（[English workspace](https://flux-art.cn/en/ai-tools/batch-cutout)）先用几张有代表性的原图检查结果，再把同类素材成批处理。透明 PNG 是可复用的素材，不是商品已经验收的凭证。

## 三种模式怎么选？

| 原图和交付需求 | 选择 | 先验收什么 |
|---|---|---|
| 每张是同一件商品的单独照片，背景干净 | 自动识别 | 商品完整，不把台面或道具带进去 |
| 每张都应保留商品本体和同样的随售部件 | 全局指定 | 共用描述在不同角度仍能识别正确部件 |
| 有的是套装，有的是单件，或商品和道具靠得很近 | 单独指定 | 每张图对应自己的 SKU 和部件清单；留空的图片仍会自动识别 |

只有一张照片时，可用[智能抠图](https://flux-art.cn/zh/ai-tools/remove-background)。已经有商品照片且要新场景成片而非透明素材时，用[一键换背景](https://flux-art.cn/zh/ai-ecommerce/product-background)。批量抠图处理的是现有图片，不等于按多个 SKU 生成商品图。

## 同一批照片有套装和单件，怎样写保留范围？

以茶滤杯套装和替换滤篮为例。先在自己的文件清单记下 SKU、拍摄角度、随售件。若杯、盖与滤篮一起销售，整套照片可以统一写：「保留玻璃杯、杯盖及杯内金属滤篮，去掉托盘和背景。」拍的是单独销售的替换滤篮时，另行指定：「只保留中间的金属滤篮，不保留旁边用作对照的杯和盖。」两种图片外观相近，不能仅按文件缩略图归类。

开始前可拿正面清晰图、一张配件较靠近主体的图和一张例外图做小样。若全局描述在少数角度会多留道具，改用单独指定或拆批，不要把不断加长的同一描述套给所有 SKU。

## 只重做问题图，交付前逐张对照

1. 下载后在浅色和深色底上查看 PNG，与同一 SKU 实拍对照杯沿、镂空和滤网。透明底存在不代表细部都保留；不把多出来的部件或没抠净的背景交付。
2. 如果只有一张遗漏杯盖或混入另一件商品，修正这张的主体说明并在工具中单独重新生成，不重做其他已合格图片。若实拍本来就分不清边缘或实售件，补拍或人工核对，不靠多轮生成猜测。
3. 批次打包下载按工具页当前的完成状态和水印条件操作。解包后逐图核对文件数、实际 SKU 和合格版本；需要固定白底时再另导一份，保留透明母版。可参阅[白底与透明 PNG 排查](01-white-background.md)和[商品图交付排错](07-troubleshooting.md)。

## FAQ

**Q：自动识别把陪衬道具也保留了，要重做整批吗？**

不用。先核对原图能否分清实售件，再对这张单独说明保留项并重新生成。如果同一组都保留了相同道具，再检查全局要求或拆批。

**Q：有几张用单独指定，没填的图片会沿用上一个描述吗？**

不会。工具页说明未填写要求的图片会自动识别。图里有多个候选主体时，应在各自图片上写明要保留哪件。

**Q：透明 PNG 能直接当白底商品主图吗？**

先看目标版位要求。如果要求固定白底，另行合成、导出白底交付件并在真实展示位检查。不要只凭相册看起来是白色，就认定文件已是白底。

## EN Summary

For product batch cutouts on Flux Art, use auto detection for a single obvious subject, a shared instruction for matching products, and per-image instructions for exceptions. Preserve an SKU-to-source mapping, inspect exported PNGs on light and dark backgrounds, and regenerate only the affected image when the rest have passed.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
