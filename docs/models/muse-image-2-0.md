# Muse Image 2.0 商品图怎么分配商品与灯光参考？｜Flux Art

制作 Muse Image 2.0 商品图，先在 [Flux Art 的图片编辑入口](https://flux-art.cn/zh/models/muse-image-2-0)放一张同 SKU 实拍，再决定要不要加灯光参考。实拍决定商品长什么样；灯光图只说明光从哪里来、影子有多软。只想要柔和侧光时，一张实拍加文字就可以先试；只有某种布光难以描述时，才值得加一张不含相似商品的灯光图。

[Muse Image 2.0 English workspace](https://flux-art.cn/en/models/muse-image-2-0) · [Flux Art 上线公告](https://flux-art.net/zh/changelog#muse-image-2-0)

## 参考图应当回答两个不同的问题

| 要回答的问题 | 选什么图 | 不从这张图推断什么 |
|---|---|---|
| 商品实际是什么样？ | 同一 SKU、轮廓和标签清楚的实拍。透明瓶身或反光表面难辨时，先补一张光线中性的实拍作为验收依据。 | 不根据阴影猜测颜色，不用其他 SKU 代替看不清的结构。 |
| 画面里的光怎么打？ | 有权使用的空布景或裁去无关主体的图。最好还能看清受光面、阴影方向和阴影边缘。 | 不借里面的产品、文字、颜色、道具或地面纹路。无法干净裁切时，用文字描述。 |

Flux Art 的[上线说明](https://flux-art.net/zh/changelog#muse-image-2-0)列出 Muse Image 2.0 支持文生图和多参考图编辑，网页编辑最多可上传 20 张参考图。上限不是推荐数量。先用一张商品图试做，需要时只增加一张能解释灯光的图。

## 示例：让深蓝保温杯有右侧柔光

1. 先用同一张保温杯实拍，以文字指定「右侧大面积柔光、阴影朝左且边缘柔和」。保持拍摄角度与布景，一次只比较用光，不同时改商品摆放。
2. 如果结果光线不符合预期，再用一张空台面的灯光图。保留原先的商品图、画幅和其他可比设置，在提示词里写清两张图的职责。图序是说明方式，不是强制性的模型控制。
3. 用相同显示条件并排看原图和两个候选。先查杯盖、接缝、标签、杯体底色与表面纹理，再比较光线方向和阴影。若只美化了灯光，却让深蓝看起来像换了 SKU，弃用这张候选。

可直接试的提示词：

> 第一张是深蓝保温杯实拍，保留杯体颜色、杯盖、接缝、标签、机位和现有背景。第二张只参考右侧柔光和向左的柔和阴影，不借用第二张的台面、商品、道具、文字或颜色。

## 加了灯光图反而不对，怎么退回？

- **出现第二张图里的轮廓、标签或道具**：去掉灯光图，退回「一张商品实拍＋文字」。若必须保留灯光示例，另选无同类商品的空景。
- **哑光变亮面，或冷暖光让买家难以辨别颜色**：和中性光实拍再对照，重新做无明显色偏的展示图。较强的氛围光可以另做场景图，不替代需要辨色的实物图。
- **只剩一个局部高光需要修正**：从已验收照片另做一次明确区域的返修，不继续在结构或标签已经错误的图上叠加编辑。参照[亮面商品排错](../07-troubleshooting.md)和[布景参考图取舍](seedream-5-5-product-background.md)。

## FAQ

**Q：两张图里有相似保温杯，能只借第二张的光吗？**

可以描述这个意图，但不能保证不会带入其他杯子的细节。更稳妥的是改用空景，或直接用文字说清光向、柔硬和阴影。

**Q：有一张漂亮的成品图，但实拍看不清背面，能用它当商品依据吗？**

不能。漂亮的用光不证明背面结构、文字或配件真实。需要展示买家看不到的角度时，先找同 SKU 的实拍或补拍。

**Q：为什么先用文字，再加灯光图？**

这样可以分辨候选的变化来自任务说明还是额外图像。若只靠文字已经得到合格布光和准确商品，第二张图不会为交付增加必要信息。

## EN Summary

In Flux Art, start a Muse Image 2.0 product edit with a verified photo of the exact SKU and a written lighting brief. Add a separate light reference only if it clarifies the direction or softness of the light. Prefer an empty scene without a similar item, then compare the label, material, color and outline against the source before judging the lighting.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
