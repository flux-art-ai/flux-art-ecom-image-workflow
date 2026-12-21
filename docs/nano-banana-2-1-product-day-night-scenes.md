# Nano Banana 2.1 商品日夜场景图怎么做？｜Flux Art

做 Nano Banana 2.1 商品日夜场景图时，用同一张经核对的商品实拍分别做白天版和夜晚版。换的是桌面、背景和环境光，不是商品颜色、材质或配件。可从 [Flux Art 的 Nano Banana 2.1 图片编辑](https://flux-art.cn/zh/models/nano-banana-2-1)（[English workspace](https://flux-art.cn/en/models/nano-banana-2-1)）试做两个方向；不要用已经改过色的白天成片再生成夜晚版。

## 先定共同实拍，再写两份布景

以一件浅灰哑光陶瓷花盆为例，白天版放在窗边，夜晚版换到有暖灯的室内边桌。先锁定用于对照的实拍：花盆口沿、盆身纹理、底托形状和浅灰本色要清楚。布景如果需要灯或植物，只把它们当作环境道具，放离商品一定距离，不让它们遮住盆口，也不把它们暗示为随商品附送。

| 两版都固定 | 白天版可变化 | 夜晚版可变化 |
|---|---|---|
| 同 SKU 原片、拍摄角度、主体大小、口沿、底托、表面纹理 | 浅木窗台、窗外散射光、明亮背景 | 深色边桌、画面之外的暖色灯、较暗背景 |
| 展示用途和检查表 | 亮处仍看得出浅灰和哑光纹理 | 暗处仍能看清底托和边缘；商品本身不发光 |

环境色可以让物体看起来偏暖。若盆身纹理、底托或颜色已看起来像另一款，回到原图，不把偏色解释成新 SKU。用于说明选款颜色时，另外保留一张中性光下的实拍。Adobe 的[色温与白平衡说明](https://helpx.adobe.com/lightroom/mobile/adjust-light-and-color/adjust-colors.html)可帮助区分照明造成的偏色和商品本身的颜色，但不能替代同一 SKU 的实物核验。

## 两条可以直接试的描述

**白天版：**

> 使用这张浅灰哑光花盆的实拍，保留原角度、盆口、盆身纹理与底托。只将周边换成浅木窗台和柔和的白天窗光，让花盆和底托完整可见。不新增包装、文字或随附部件。

**夜晚版：**

> 使用同一张花盆实拍，保留原角度、盆口、盆身纹理与底托。只将环境换成室内深色边桌，让画面外的暖灯照亮桌面。花盆仍是浅灰哑光，本身不发光；不要新增附件或遮住盆口。

需要用图片描述布景时，可另备一张没有别款商品的场景图；明确哪张说明真实商品、哪张只说明环境。分配参考角色的方法见[不同参考图的分工](nano-banana-2-1-reference-color-conflict.md)和[场景融合工作流](03-scene-fusion.md)。

## 用同一张原片验收，不只比较日夜两张

1. 在同一显示环境并排打开实拍、白天版、夜晚版，分别核对盆口两侧、底托与外壳纹理。两版之间看着一致，也可能同时改错某处。
2. 到实际投放尺寸检查夜晚版。若缩图中底托变得不可见，先调整背景明暗或图位；若盆口或配件本身被改，不再从失败图返修。
3. 分别保存场景稿与中性实拍。日夜版用于展示布景；买家辨认颜色、数量或标准配置时以真实照片和批准商品资料为准。

## FAQ

**Q：可以从白天成片直接改成夜晚吗？**

如果要保持真实商品细节，优先从同一张原片分别编辑。白天成片已经过一次处理，直接接着改会把其中的结构或颜色偏差带进下一版。

**Q：夜晚版偏暖一点，一定要退回吗？**

不一定。先对照中性光实拍检查色号和材质仍可辨认；如果画面会被误解成另一个颜色款，调环境或换用实拍，不用于选款。

**Q：普通商品在夜景里能不能做发光表现？**

非发光商品应由环境灯照亮，不把它画成光源。即使商品实际会发光，生成场景也不能作为亮度、色温或续航的实测依据。

## EN Summary

For day and night product scenes in Nano Banana 2.1 on Flux Art, start both edits from the same approved photo. Change the surroundings and ambient light while checking the actual color, finish and parts against the source. Keep a neutral product photo for variant selection and use the styled images only to show the setting.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
