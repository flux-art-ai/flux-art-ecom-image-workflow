# Seedream 5.5 商品换背景怎么选参考图？｜Flux Art

做 Seedream 5.5 商品换背景时，先在 Flux Art 的[图片编辑工作台](https://flux-art.cn/zh/models/seedream-5-5)（[English workspace](https://flux-art.cn/en/models/seedream-5-5)）上传一张同 SKU 实拍，用文字说明新背景。只有需要沿用某个具体布景时才加照片，并注明它只提供环境。若布景照片带着另一件商品、另一种材质或不随售道具，优先改用文字或上传裁去干扰项的布景副本。

## 文字能说清的背景，不必找第二张图

| 你要保留什么 | 建议输入 | 成品先检查什么 |
|---|---|---|
| 只是换成浅色墙面、木桌或影棚背景 | 一张同 SKU 实拍，加文字描述 | 台面接触、轮廓和真实配件 |
| 必须沿用某张图的桌面材质或光线 | 实拍加一张去掉其他商品的布景图，各写清用途 | 布景图里的品牌、道具和结构有没有被带入 |
| 原图看不清商品接缝，或没有拍到需要展示的一面 | 先补同 SKU 实拍，或者不用那个角度 | 不用生成结果证明未拍到的结构 |

如果需求只是从已有商品照快速试一个白底或新场景，也可打开独立的[一键换背景](https://flux-art.cn/zh/ai-ecommerce/product-background)（[EN](https://flux-art.cn/en/ai-ecommerce/product-background)）。需要按上传顺序区分主体和布景时，再用模型工作台的图片编辑。两个入口有各自的选项，不能把专用工具等同于 Seedream 5.5。

## 示例：场景图里有别款灯，先做无参考基准

要给一只实拍的黑色桌灯换成浅木书桌背景，但喜欢的场景照里正好有一盏白色桌灯。不要把两盏灯一起交给模型判断。先用黑灯实拍跑一张文字布景稿：

> 保留照片中黑色桌灯的灯罩、支架、底座、开关位置和拍摄方向。只将环境换成浅木书桌和灰白墙面，光从画面左侧来。桌面不新增其他商品或配件，底座和桌面的接触处完整可见。

如果结果已经符合版位，就不用再加图。若要复用特定桌面的纹理，裁一份有权使用的布景副本，移除白灯、线缆及其明显投影，只留需要的桌面或墙面。第二次从同一张黑灯原片开始，补一句「图一决定商品；图二只参考桌面与墙面，不借用器件、文字或配件」。没有干净区域可裁时，使用文字描述即可。

## A、B 两张怎么选？

1. 把原片、文字布景稿、追加参考的布景稿并排看。先查灯罩形状、底座、开关和随售配件；任一项成了别款，不进入选图。
2. 对通过的候选再比较台面、来光和画面是否适合产品用途。若加图只多出道具，没有改善要复用的布景，选文字布景稿。
3. 到目标版位的真实展示尺寸复核：底座未被裁掉，不随售的物品不会被误解为配件。商品颜色与零件仍保留实拍作为依据。[场景融合验收](../03-scene-fusion.md)和[白底图工作流](../01-white-background.md)适用于不同版位；也可参考 [Adobe 的商品摄影道具指南](https://www.adobe.com/creativecloud/photography/discover/product-photography-props.html)来判断什么该进入画面。

## FAQ

**Q：页面支持多张参考图，背景要多放几张才准吗？**

不必。页面列出的参考数量是能力上限，不是建议用满。只有当新增照片提供一种不能用文字说清、也无法从已有素材取得的信息时，才值得用一张样图验证。

**Q：场景稿很漂亮，但把商品底座加宽了，能缩回去吗？**

先退回同 SKU 实拍，拿掉最可能混入了外形的参考再试；如果还会改动底座，改用保留真实主体的人工合成。不要用已经改错的图补猜商品尺寸。

**Q：模型页的示例都能当作 Seedream 5.5 效果证明吗？**

不能。Flux Art 的模型页注明部分教程示意来自 Seedream 5.0 Pro，用于解释构图和布光；选型应以自己的单张样稿和已核验商品资料为准。

## EN Summary

To replace a product background with Seedream 5.5 on Flux Art, test one approved SKU photo and a text description first. Add a clean scene reference only if specific surroundings matter. Check both candidates against the original product before judging the background, and reject changes that introduce another product’s parts or imply props are included.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
