# A+ 详情页商品对比图怎么做？先让买家看懂两个型号的区别｜Flux Art

A+ 详情页商品对比图要让买家知道「该选哪一款」。先用同系列各型号的实拍和批准规格列出真正影响选择的差异，再决定用平台原生对比表还是做一张并排图。在 [Flux Art A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content)可以准备独立的视觉模块；型号、配件、规格和使用条件从商品资料取值，不能由生成的画面决定。

[English A+ workspace](https://flux-art.cn/en/ai-ecommerce/a-plus-content) · [详情页资料与验收](05-detail-page.md)

## 先做对比表，还是先出图？

| 买家需要判断什么 | 先做什么 | 不要怎么做 |
| --- | --- | --- |
| 两款分别带什么、适用什么配件 | 用同一行比较相同字段；每列放各自的型号和随附清单 | 一列写随箱件，另一列写选购件，却都标成「配件」 |
| 外观、开合方式或接口位置有什么区别 | 并排用相近角度的实拍，各自标名；必要时加同一处的细节图 | 把两款合成一张新商品，或用照片里的大小暗示实际尺寸 |
| 需要比较多个型号或精确参数 | 优先使用渠道的原生表格；没有就删减到影响决定的项目，并保留文字规格 | 把整张规格表压进一张手机看不清的图片 |

面向 Amazon 时，先看自己的 A+ 编辑器是否有可用的对比表模块。[Amazon 的 A+ 设计指南](https://sell.amazon.com/blog/a-plus-content-design-guide)把型号、尺寸等列为对比表可表达的信息；账户、站点和模块选项以实际编辑器为准。Flux Art 负责制作视觉素材；Amazon 的原生模块要在 Amazon 的编辑器里创建和提交。

## 用两款露营杯举例

假设同系列只有「固定把款」和「折叠把款」。左栏和右栏分别放两款的实拍：固定把款拍清把手与杯身的连接处，折叠把款加一张把手收起的细节图。先核对各自的真实型号与装箱单，再决定是否列杯盖这一项。若批准资料显示两款都带同一种杯盖，这一行可以从对比图省掉，仍可在产品规格里保留。不要从示意图推断哪款更小、更耐热或更结实。

如果看上去只有背景风格不统一，可以在 [GPT Image 2.5 中文工作台](https://flux-art.cn/zh/models/gpt-image-2-5)或 [English workspace](https://flux-art.cn/en/models/gpt-image-2-5)选择 Flare 或 Sunburst，以各自原片逐款尝试背景编辑。先做一款，核对把手连接点、杯口、配件和标签。若这些区域被改动，用原片排版；不要为了画风统一让两款看成同一型号。数值与型号名最后排字，不让模型猜写。

## 手机端验收：看这三件事

1. **哪款是哪款？** 在正常浏览尺寸下，型号名不能被裁掉。若两栏堆成上下顺序，顶端名称仍要与各自图片相邻。
2. **差异能不能读懂？** 把手细节若太小，单独给一张图；规格数字若看不清，移到文字表。涉及尺寸时先按[商品尺寸图指南](product-dimension-image.md)核对测量对象和单位。
3. **买家会不会以为两款一起卖？** 并排图属于详情页比较，不拿它替代只展示实售商品的首图。在目标店铺预览当前型号，同时核对对比图与页面各选项；有可点击商品时，逐个打开核对实际型号。

## FAQ

**Q：容量不同，照片里要把一款画得更大吗？** 不要从图中推断容量或尺寸。拍摄比例不一致时标注实际参数，必要时用可验证的等尺度实拍。

**Q：只有一款的照片，可以先让模型补另一款吗？** 可以先用空白布局试排，不把缺实拍的型号画成在售商品。发布版本用已核验的图片，或者先只提供文字对比。

**Q：改了折叠把款的配件，两栏都要重做吗？** 如果固定把款资料和排版仍正确，只改折叠把款的那一栏。复查改过的型号、配件和文字指向，保留另一栏原文件。

## EN Summary

Build an A+ comparison around the differences that change which model a shopper should choose. Use verified specifications and separately labeled product photos. Prefer the marketplace's own comparison table for detailed attributes when it is available. If you use an image instead, check the final mobile view and make sure the two models do not look like items sold together.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
