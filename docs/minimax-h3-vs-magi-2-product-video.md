# MiniMax H3 和 Magi-2 怎么选？商品图与运镜参考视频｜Flux Art

MiniMax H3 和 Magi-2 怎么选？在 [Flux Art](https://flux-art.cn)做商品视频时，**只有一张已核对的商品图、希望用文字描述镜头动作，先看 MiniMax H3；已有一段获准使用的参考视频，希望借用推进、拉远或绕拍节奏，先看 Magi-2。** 两者都可以从文字开始。区别在于你要交给模型的参考素材，而不是谁在所有场景下效果更好。

## 先按手头素材选入口

| 手头有什么 | 在 Flux Art 先看哪个入口 | 第一轮验收什么 |
|---|---|---|
| 当前 SKU 的清晰商品图；运镜可以写成一句话 | [MiniMax H3 中文](https://flux-art.cn/zh/models/minimax-h3) · [English](https://flux-art.cn/en/models/minimax-h3)。先从图片参考加文字起步 | 开场能否认出商品；推进后，标签、瓶盖等关键细节有没有变化 |
| 有一段可用的运镜视频；需要保留镜头起点、速度或落点 | [Magi-2 中文](https://flux-art.cn/zh/models/magi-2) · [English](https://flux-art.cn/en/models/magi-2)。说明只借用该参考的运镜 | 镜头方向和停止位置是否符合描述；是否误带入参考视频里其他商品的外观 |
| 手头有两段视频，分别定义运镜与动作 | 可以评估 Magi-2 的双视频参考，分别写两段素材负责什么 | 运镜有没有盖过动作；两段参考是否对同一画面提出冲突要求 |
| 两类素材都没有，只想比较分镜 | 两页都公开列出文本路径。先把镜头写成一个可判断的动作 | 只比较分镜，不用生成画面证明真实标签、产品结构或功能 |

[Flux Art 的 12 月 4 日公告](https://flux-art.cn/zh/changelog)和两页工作台公开说明均区分这些入口。单靠图片参考不能证明某一帧会逐像素保留。时长、分辨率、参考选项及本次费用以提交前页面为准。

## 同一个商品，两种镜头怎么安排？

假设要为一瓶洗护产品做一段展示，目标是让观众看到正面标签，不展示按压或出液效果：

1. **图片起步：** 用同一瓶商品的实拍图，描述「镜头从略远处缓慢靠近，保持泵头闭合，停在标签正面」。先不加入开盖、旋转或切镜。若旧图分辨率不足以辨认标签，先补拍，不能用模型补字。
2. **运镜参考起步：** 用自有测试片段或有授权的素材。写清「只参考镜头由远到近的移动和减速位置，不复制画面中的瓶身、品牌、布景或水印」。另用核准的商品资料做对照；若商品身份无法验清，片段只作分镜草稿。
3. **对照同一验收线：** 按开头、运动最明显处和结尾各停一次。核对瓶盖结构、标签和件数，再看镜头是否到达指定位置。若需要证明按压结构或出液效果，没有实拍证据就补拍或改脚本，不把合成画面当作实物演示。

单次只改变参考素材或动作写法中的一项。如果同一商品既要从指定开场构图开始，也要复现特别的机位，不要把两种要求默认为任一模型都能准确实现；先按[商品视频首帧选择](product-video-first-frame.md)准备可验的起始图，再选择对应工作台或把任务拆成两个镜头。

## FAQ

**Q: 没有运镜参考视频，Magi-2 还能用吗？**

可以查模型页上的文本路径。若你已经有准确商品图，而且这个图才是最重要的输入，先从页面明确列出图片参考的 MiniMax H3 路径评估。

**Q: 有一段拍摄很好的竞品视频，能直接当运镜参考吗？**

先确认你有权将它用于这个项目。没有许可时，可用自制的空台面测试视频，或把镜头起点、移动方向和停留位置写成文字，不上传竞品视频。

**Q: 为什么两段视频参考不一定优于一段？**

如果一段运镜参考已经说明动作，增加另一段会引入新的节奏或背景。确有两个不同任务时再加第二段，并在描述里分别标注「看镜头」与「看动作」。交付前按[商品视频工作流的审片步骤](models/seedance-2-5.md)逐项检查，不套用其他模型的参数。

## EN Summary

Choose [MiniMax H3](https://flux-art.cn/en/models/minimax-h3) on Flux Art when a verified product still carries the key visual evidence and camera motion can be described in words. Consider [Magi-2](https://flux-art.cn/en/models/magi-2) when an authorised clip demonstrates a motion or camera path. Keep the product identity independent of the motion reference, and review the start, strongest movement and ending against the same SKU.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
