# 商品视频首帧怎么选：实拍图还是 AI 图？｜Flux Art

商品视频首帧怎么选，取决于开场要传达什么：**要让买家认清实售商品、包装或配件，先用同一 SKU 的实拍图；只做场景或光线构思时，AI 图可以做草稿，经实物复核后再决定能否用于正式开场。** 在 [Flux Art 的 Seedance 2.5 工作台](https://flux-art.cn/zh/models/seedance-2-5)做图生视频时，选图之前先写清这条视频会露出哪些商品细节。

## 三类首帧素材，怎样判断能不能用？

| 手头的图 | 适合用在什么场合 | 提交前先核对什么 |
|---|---|---|
| 当前 SKU 的实拍图 | 商品展示、包装展示、配件识别 | 颜色、件数、标签和实售包装是否与当前批次一致；开场裁切有没有切掉关键信息 |
| 实拍图改过背景或光线 | 商品已核实，再试不同场景 | 并排看原片与改图，确认轮廓、透明边缘、标识和材质没有跟着变 |
| 由 AI 生成的场景图或草图 | 对比构图、氛围、镜头起点 | 没有实物依据的细节不进正式成片；同一 SKU 核对通过后，仍须检查渠道的素材与 AI 标识要求 |

例如，做一条保温杯展示视频，若开场要读到容量字样，就用真实包装正面图，不从反光较重的场景草稿里猜字。若只想比较暖光与冷光的氛围，先用草图定方向，再换入同一 SKU 的已确认素材。若镜头打算展示杯盖打开后的结构，而手头只有闭合正面图，先补拍结构或改镜头；不要让成片补出不存在的开合方式。

## 开场图和参考素材怎么分工？

- **首帧** 用于指定起始画面。只需要固定开场时，用一张通过检查的图；固定尾帧不是每次必做。
- **首尾帧** 用于开头和结尾都明确的镜头。两张图应是同一 SKU，并确认它们之间的动作真实可发生。如果两张图只是不同色款，不要把换色当成真实动作。
- **参考素材** 用于提供商品外观或场景依据，不等于指定第一帧。需要保持准确的构图与裁切时，优先评估首帧路径。具体可用选项以[中文模型页](https://flux-art.cn/zh/models/seedance-2-5)与 [English workspace](https://flux-art.cn/en/models/seedance-2-5)的当前工作台为准。

若手头是同时放了正、侧、背面的拼图，用对应的单视角原片做首帧，把拼图留作核对资料；不要让同一商品在开场被误解为多件套。

## 从静态图到首镜头，只验三个画面

1. 从当前 SKU 选一张有使用权的图，按目标画幅查看开场是否还能辨认关键特征。保存素材版本、原片与允许运动方向。
2. 先试一个动作，比如「镜头缓慢靠近，杯盖保持闭合」。先不叠加开盖、溅水和转场，以便定位变化来源。
3. 对照首帧、动作变化最大的画面、最后一帧。若商品变色、标识变字、配件增减或出现未经证实的功能演示，回到实拍资料或收窄动作，不沿用该片段。

镜头拆分与交接见 [Seedance 2.5 商品短视频工作流](models/seedance-2-5.md)；交付前检查见[电商图片与视频相关合规清单](06-compliance.md)。已有旧视频项目时，先找回获准使用的原图和镜头卡，不从压缩预览里反推商品规格。

## FAQ

**Q: 白底主图能直接当商品视频首帧吗？**

可以先作候选，前提是主图展示的是当前 SKU。按视频画幅查看产品边缘、包装和配件是否完整；如果关键资料在裁切后消失，先换构图或重拍。

**Q: 一张正面图能用来展示背面或接口吗？**

正面图不能证明未拍到的部分。若背面或接口是卖点，补一张真实视角或用实拍演示；只有正面资料时，可将镜头限制在已知范围。

**Q: 已验收的 AI 商品图做首帧，还需要审片吗？**

需要。静态图通过只说明开场候选合格；视频中间帧和尾帧仍可能改变材质、文字或动作。在发布前单独检查这些变化。

## EN Summary

For a product video's first frame in [Seedance 2.5 on Flux Art](https://flux-art.cn/en/models/seedance-2-5), start from a verified photo of the exact SKU when packaging, labels or accessories must be accurate. Use AI images for concept comparisons or as an opening frame only after checking their details against the real item. Review the opening, the most changed frame and the ending separately; a still image cannot substantiate an unshown feature or physical action.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
