# 商品图智能点选误选怎么修？把道具和商品边缘分开｜Flux Art

商品图智能点选误选怎么修？在 Flux Art 的[智能消除](https://flux-art.cn/zh/ai-tools/object-remover)（[EN](https://flux-art.cn/en/ai-tools/object-remover)）或[局部重绘](https://flux-art.cn/zh/ai-tools/local-repaint)（[EN](https://flux-art.cn/en/ai-tools/local-repaint)）中，点选只是起点：多选到商品就用擦除，目标有遗漏就用手动涂抹。道具如果遮住实售商品的边缘或文字，收窄选区也不能找回未拍到的信息；先换一张同 SKU 的清晰原片。

## 先看是选区不准，还是照片没拍到

| 在原图上看到什么 | 提交前怎么处理 | 哪个入口合适 |
|---|---|---|
| 要移走的道具与商品分开，但点选多圈了近处的一段商品边缘 | 放大后擦掉误选，检查是否还漏了道具的可见部分 | 只需要移走并补背景，用智能消除 |
| 道具轮廓能看清，点选漏掉边角或它投在空桌面上的阴影 | 在不碰商品的前提下，补到要移除或替换的区域 | 要明确换成另一物件，用局部重绘并描述目标 |
| 道具挡住了实售件的扣件或包装字，原图里没有完整细节 | 不猜被遮住的内容，换同 SKU、同包装版本的清晰图或补拍 | 不用生成式补全证明实物结构 |

智能消除与局部重绘都支持智能点选和手动涂抹。点选编辑器中的「应用选区」只保存范围，不等于商品图已修改。与普通参考图上用箭头给出修改意图也不同；参阅[参考图圈选与标注](12-fine-edit-annotations.md)。

## 示例：桌面的便签碰到了计时器，不要把底座一起选上

1. 用未编辑的实拍确认计时器底座和按钮位置。若便签只是贴近底座，没有盖住它，可先点选便签。
2. 放大检查交界。擦掉落在底座边缘或按钮上的误选；如果便签在空桌面上的一小角未选上，再只补这一角。底座自身的接触阴影和便签的投影分开处理，分不清的地方不要盲目圈进去。
3. 去掉便签可用智能消除，并补充要求：「移除计时器旁的蓝色便签，沿原来的方向补齐桌面纹理；保留计时器、按钮和底座接触阴影。」如要换成指定物件，另用局部重绘描述替代物及位置。
4. 生成后与实拍同倍率对照，检查底座轮廓、按钮、商品文字和桌面纹理，再看目标展示尺寸。若底座变形，回到未编辑原图，不能在变形的结果上反复补画。[常见返修与退回条件](07-troubleshooting.md)

## FAQ

**Q：一张图里有两个互不相邻的道具，可以一次点选吗？**

官网更新说明支持连续点选多个物体。但临近商品的道具容易误选；要准确定位返修原因时，可先单独处理一个，在原图和候选之间比较。

**Q：选区没碰到商品，生成后还要检查整张图吗？**

要。选区说明本轮要处理哪里，不能替代实际验收。先查交界，再复核商品外形和应保留的其他部分；不要只看道具是否消失。

**Q：被便签盖住的包装字可以直接补出来吗？**

不要把推测生成的文字当作商品信息。用同版包装的正面实拍或核准的印刷资料；缺少依据就不交付该图。

## EN Summary

When click selection includes both a prop and the product in Flux Art, erase the selected spill and brush in any missed parts before submitting. Use Object Remover for removal and Local Repaint for a specified replacement. A selection cannot reveal a hidden product feature: use a clearer photo of the same SKU and verify the export against it.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
