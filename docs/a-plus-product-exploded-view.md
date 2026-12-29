# A+ 详情页商品爆炸图怎么做？先核零件，再画装配关系｜Flux Art

A+ 详情页商品爆炸图适合解释「这些零件在哪、怎样组合」，但只有同一 SKU 的拆分实拍或经批准的装配图能证明这个关系。如果手里只有整机正面照，就在 [Flux Art A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content)准备外观、规格或包装配件模块，不让模型从外壳猜内部。若买家只想知道开箱有什么，实拍配件平铺图更直接。

[A+ 详情页英文入口](https://flux-art.cn/en/ai-ecommerce/a-plus-content)

## 先决定买家要看什么

| 买家问题 | 用哪种图 | 成品依据 |
|---|---|---|
| 杯盖和滤篮安装在哪里？ | 有可信装配关系时才用分解示意 | 同款拆分实拍、经批准的装配图或说明书；逐项核对正反、先后和方向 |
| 这一款开箱会收到什么？ | 包装配件平铺图 | 同一在售 SKU 的实际装箱清单和实拍；选购件另列，不混进随箱清单 |
| 装好后有多大，哪里能看到接口？ | 整体照加尺寸或局部特写 | 已确认的测量对象、单位、接口照片；按[商品尺寸图指南](product-dimension-image.md)标注，不从分解图估算 |

## 用滤杯举例：先编号码，再排版

1. **对同一版本。** 假设要介绍一款带可取出滤篮的随行杯，先用整件照标明组装后的样子，再用同款资料核实本体、滤篮、杯盖是否都存在、分别在哪。如果资料没有独立密封圈，就不要为了让画面看起来更完整而添加。
2. **排零件，不重新画零件。** 给有依据的组件编号，用原始实拍裁切或批准好的零件图按关系排开。引线只指向一个部件；如果换角度会露出没有证据的一面，就改用现有视角或另一张原片。
3. **先验实物，再做 A+。** 分开画质与事实：版式可试无字底图，最终编号、零件名与数量用排版工具录入。若需要统一背景，可用 [GPT Image 2.5 中文图片编辑](https://flux-art.cn/zh/models/gpt-image-2-5)或 [English workspace](https://flux-art.cn/en/models/gpt-image-2-5)试一个明确的背景任务；不要据输出新增零件，也不要用它替代说明书。A+ 专用工具与选定模型的编辑入口是两条路径。
4. **按手机版位验收。** 缩到正常浏览尺寸，检查引线是否重叠、编号是否还能对上。如果必须放大才能读懂，拆成「整件定位」和「零件清单」两个模块。分解图中的距离为便于展示而拉开，不能理解为实际间距。[详情页模块与验收](05-detail-page.md)

交给审核同事时，可一起提供已排版图、同 SKU 资料版本及编号对照表。某个零件因型号更新而更换时，先检查该零件与邻接组件的关系，不沿用旧款的装配箭头。

## FAQ

**Q：只有完整商品图，可以让 AI 推断内部结构，只当示意吗？**

不能把推断当作该在售商品的结构。若不掌握内部资料，只展示能够确认的外观、可见部件和随箱物品；「示意」字样不能代替实物依据。

**Q：一张图里有随箱件也有选购件，能共用一组编号吗？**

优先分区，分别写明「随箱」与「另购」。如果场景图出现另购件，文字和版面也要让买家不误会当前 SKU 含该物品。

**Q：爆炸图可以直接当成安装说明吗？**

不可以默认替代。分解图适合交代部件关系；安装次序、方向、注意事项以对应型号的正式说明书为准。只需说明包装内容时，可直接使用实拍配件图。

## EN Summary

Create an A+ exploded product view only when verified photos or an approved assembly drawing establish the parts and their relationships for the exact SKU. Use a flat lay for box contents; show optional accessories separately. Keep verified parts as source images, add numbering in layout, and check the mobile preview. Do not infer hidden components or treat an illustrative view as installation instructions.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
