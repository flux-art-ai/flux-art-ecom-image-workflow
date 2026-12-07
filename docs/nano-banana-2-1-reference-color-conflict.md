# Nano Banana 2.1 参考图颜色不一致：哪张作商品颜色基准？｜Flux Art

Nano Banana 2.1 参考图颜色不一致怎么办？在 Flux Art 编辑前，先用同一完整 SKU 的实物和已确认的中性光实拍确定商品颜色，再决定其他图要不要上传。例如，同一只深绿包在暖光特写里显得发黄：用颜色已核对的商品图作为基准，特写只在必须展示拉链或走线时使用。若只是想借暖光氛围，直接写进提示词，不必上传一张颜色会与商品图冲突的照片。

[Flux Art Nano Banana 2.1 中文工作台](https://flux-art.cn/zh/models/nano-banana-2-1) · [English workspace](https://flux-art.cn/en/models/nano-banana-2-1)

## 哪张参考图该上传？

| 手里的素材 | 用途 | 怎么处理 |
| --- | --- | --- |
| 与实物核对过的同 SKU 照片 | 定商品颜色、轮廓和材质 | 选主体清楚、不过曝、没有明显混色的照片；可与已批准色卡交叉核对 |
| 暖光下的同 SKU 细节图 | 只说明拉链、走线或某个结构 | 只有主图看不清该部位才使用；可裁出相关细节。裁完仍有大面积冲突颜色，就先不上传 |
| 整张室内场景参考 | 说明背景、道具和光线方向 | 优先用没有同类商品的场景图；只借暖光时，用文字说明光落在哪儿 |
| 不同色号或无法确认 SKU 的图 | 不能作为当前商品的颜色证据 | 先移出这一轮。若确实要做另一在售颜色，另开任务并准备目标 SKU 的资料 |

不要用单个屏幕取色值决定实际商品色。亮面、织物和珠光材质会随角度改变外观；两张照片若都可疑，先让商品负责人核对实物，或补拍一张能作为基准的原片。

## 在 Flux Art 做一轮可对照的编辑

1. 从模型页进入图片编辑，用已核对的基准照片先做一张样图。先只换背景，不同时修改包装、标签、材质或款式。
2. 只有样图缺少必要细节时，再添加有明确用途的细节图。保持同一商品基准、同一背景要求，其余设置尽量不变。这样能判断是否在增加细节图后才出现颜色变化。
3. 在同一查看环境中并排检查样图和基准图。先看未受高光影响的主体区域，再查拉链、走线、边缘和包装字。若主体发黄，回到仅使用基准图的一轮，去掉可疑参考；仍不符时，先补拍或走基于实物的校色流程，不要进入批量出图。

可用于深绿包场景的提示词：

> 只把背景改成暖米色台面，暖光主要落在桌面和背景。商品颜色与基础商品图一致，保留深绿色包身、现有拉链、走线、材质纹理和五金。若提供拉链特写，只参考拉链与走线结构，不参考特写的颜色和光线。不要添加配件，不改标签。

## FAQ

**Q：两张同 SKU 的照片颜色不同，可以都上传让模型选吗？** 先用实物核定颜色，再按用途分配两张图。不要让生成结果反过来决定商品真实颜色，也不要把上传顺序当作颜色锁定。

**Q：暖色环境一定要关掉吗？** 不用。可以先把暖色限制在台面和背景；需要保留环境对商品的反光时，用同类光线下的实物参考判断，而不是把所有高光都涂成同一个颜色。

**Q：只有成图上传到店铺后才变色呢？** 先对照发布前母版、实际上传文件和页面展示图。母版颜色正确时，按[上传色差排查](07-troubleshooting.md#商品图上传后颜色不一样怎么排查)判断导出或页面环节，不需要重新生成。

## EN Summary

When Nano Banana 2.1 reference photos show different colors, anchor the actual SKU to an approved photo checked against the physical product. Keep a warm-lit close-up only if it adds necessary construction detail. Describe lighting in text if that is all you need from a scene. Make one background edit from the anchor alone; add the detail reference only if necessary and compare before processing the batch.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
