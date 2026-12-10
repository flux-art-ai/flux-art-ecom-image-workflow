# Nano Banana 3 商品图拆层：透明 PNG 和可编辑源稿怎么选？｜Flux Art

Nano Banana 3 商品图拆层要先问：接手的人只是换底色，还是要挪商品、改标题？只要一个透明商品素材时，可在 [Flux Art 智能抠图](https://flux-art.cn/zh/ai-tools/remove-background)尝试导出透明 PNG。要分别改商品、背景或文字，则应交付能独立操作的素材或源文件，不能只交一张预览图。Flux Art 已接入 Nano Banana 3；请从[中文图片工作台](https://flux-art.cn/zh/ai-image)或 [English image workspace](https://flux-art.cn/en/ai-image)检查账号中可选的型号和输出，不能把 Google 的全部选项当成 Flux Art 的工作台或 OpenAPI 功能。

[Google 的 Nano Banana 3 公告](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)介绍透明背景、把平面图拆成多个元素，以及在指定渠道输出可编辑 SVG。它也指出，拆层时可能补画被遮挡的区域。补画的商品部位不等于实物，原片和批准资料仍是核对依据。

## 先按接手的人要改什么选择交付物

| 对方要做什么 | 交付什么 | 交付前怎样验 |
| --- | --- | --- |
| 把商品放上不同底色，不改画面里的文字 | 一张核准的透明 PNG，附原图 | 放在浅色和深色背景上检查孔洞、轮廓和底色是否透出；导出件不是因后缀是 PNG 就一定有透明区域 |
| 商品和背景需要分开移动或替换 | 各自独立的素材，或在接收方能打开的源文件中分层 | 隐藏商品层，看商品是否真的消失；单独移动商品时，背景和标题不应跟着走 |
| 后续同事要改文案或做地区版本 | 可编辑的文字层、批准文本和源文件；再另存一份成品预览 | 在接收方工具里改一个字，不破坏原有商品层。只有平面预览，或文字已经转成轮廓时，不算可直接改字 |

## 以一张带标题的露营杯活动图为例

1. **先打开最初的资料。** 留下杯子实拍和当前批准文案。标题压住杯口时，不拿拆层自动补出来的杯口当照片；用无遮挡原片作商品素材，重新排标题。
2. **先做一次交接测试。** 只换浅色背景时，试放一张核准的透明杯子图；若对方还要挪杯子、换标题，让他在实际工具里关闭商品层、改一个字并保存副本。检查杯柄孔洞、杯口和标签仍和真实商品相符。
3. **现场没有需要的导出选项，就换交付路径。** 用[智能抠图英文入口](https://flux-art.cn/en/ai-tools/remove-background)或经批准的人工抠图做商品层，保留背景原件和批准文字，在排版工具内组装。不用把平面图改后缀来冒充源文件；也不要用源文件替代渠道需要的成品图。只在上传后出现背景异常时，按[透明 PNG 交付排查](01-white-background.md#透明-png-上传后变黑怎么排查)查文件和页面。

## FAQ

**Q：只需要白底主图，要拆层吗？** 不一定。目标渠道若需要固定白底，可以直接交付经过核对的白底成品；还要复用商品时，再单独保存透明素材，不覆盖母版。

**Q：看得到棋盘格，就能确定图片真的透明吗？** 不能。格子可能已经画进图里。打开下载文件改底色，或在图像编辑器核对透明区域和边缘，而不是看截图。

**Q：下载的是 SVG，文字就一定还能改吗？** 不一定。SVG 可以包含位图或轮廓。用接收方工具试选文字、改字和保存，验过才算把可编辑文字交到对方手里。

## EN Summary

For product-image handoff, distinguish a transparent PNG, separate foreground and background assets, and a source file with editable text. Check what the actual Flux Art workspace or API offers for your account; Google’s native Nano Banana 3 documentation does not define Flux Art’s export options. Verify alpha on the downloaded file and test editing one layer or changing one word in the receiving editor.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
