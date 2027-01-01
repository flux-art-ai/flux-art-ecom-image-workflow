# Nano Banana 2.1 商品图摩尔纹怎么排查？｜Flux Art

遇到 Nano Banana 2.1 商品图摩尔纹，先把相机原片、Flux Art 下载成品和店铺缩略图放在一起，找出多余波纹第一次出现在哪一份。原片就有彩色波纹，先换距离或角度补拍；只有缩略图有波纹，先检查导出尺寸和店铺实际加载的图片。原片干净、下载成品却改了条纹时，应退回原片做背景编辑，不让模型重画真实布纹。

## 三份图分别查什么？

细条纹衬衫、格纹围巾和细密织物拍成数码图后，可能出现实物上没有的波浪或彩色干涉纹。[Adobe 对摩尔纹的说明](https://www.adobe.com/creativecloud/photography/discover/anti-aliasing.html)建议把改变拍摄距离或角度作为拍摄阶段的排查方法。以细条纹衬衫为例，先选门襟旁同一块布面，不要拿弯折袖口与平铺衣身直接比条纹宽度。

| 波纹或错纹首先出现在哪 | 怎么确认 | 下一步 |
|---|---|---|
| 相机原片 | 用原始像素查看，并对照同款在另一距离或角度重新拍的近照；波纹会变而实物条纹仍在 | 保留两张原片，挑能看清真实条纹的那张做编辑基准 |
| AI 编辑稿 | 用同一倍率对照原图与下载成品，检查门襟、口袋边和布面；排除仅由查看倍率造成的差异 | 若条纹在编辑后加粗、增减、跳色或断裂，废弃该候选，从原片重新做背景，必要时手工合成 |
| 店铺缩略图 | 原片与下载图可辨，只有商品卡片在特定大小出现波纹；看店铺实际加载的图及其显示尺寸 | 用已通过的成品重做目标尺寸导出，再看实际版位；不先改布纹或换模型 |

## 换背景时怎样保留条纹？

1. 从 [Nano Banana 2.1 图片编辑](https://flux-art.cn/zh/models/nano-banana-2-1)（[English](https://flux-art.cn/en/models/nano-banana-2-1)）打开工作台。用无明显干涉纹的同款实拍当主参考；条纹近照用来复核真实花型，不用带波纹的页面截图当参考。
2. 一次只改一项。例如衬衫平铺图只需把桌面换成浅灰时，可以写：

   > 仅把衬衫周围的桌面替换为均匀浅灰背景。保持衬衫布面与原图一致，包括条纹的颜色、宽度、走向，以及它在门襟、口袋缝和下摆处的衔接。不重绘衣服，不改变纽扣和缝线。

3. 下载出图，按同一倍率核对门襟、口袋和下摆三个位置，再分别检查详情页大图与商品卡片。如果背景合适但条纹已变，保留原片中的整件商品，以蒙版合成布景；原片本身看不清真实花型，就先补拍。

## FAQ

**Q: 放大一看波纹就没了，算成品有问题吗？**

先分开记录原始像素视图和目标版位。原始文件的花型正确，不代表缩略图一定合格；如果买家在实际商品卡片上仍会看到多余波纹，就调整交付的缩图并复看页面。

**Q: 可以把有摩尔纹的细条纹直接生成成平滑织物吗？**

如果要销售同一件商品，不可以用光滑画面替代真实花型。先用同款清晰近照确认条纹；无法验证时不要用编辑结果作为面料展示图。

**Q: 要靠换分辨率或换模型去摩尔纹吗？**

先定位来源。拍摄时已出现的波纹优先补拍，只出现在商品卡片的波纹先查缩图。只有编辑步骤改坏原有条纹，才需要回到原片调整编辑范围；提高分辨率不等于找回真实花型。

[服装缝线与图案验收](09-model-photo.md) · [商品图横竖版交付检查](product-image-responsive-handoff.md)

## EN Summary

When troubleshooting moiré in a Nano Banana 2.1 product image on Flux Art, compare the camera original, the downloaded edit, and the live listing thumbnail. Retake the photo if the interference is already in the capture. If the edit changes real stripes, return to the accepted source and change only the backdrop. If the issue appears only in the thumbnail, check the actual image served at the listing size before touching the fabric.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
