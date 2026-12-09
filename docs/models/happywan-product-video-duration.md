# HappyWan 商品视频时长怎么选？短镜头与连续动作｜Flux Art

HappyWan 商品视频时长要按**必须看清的动作**决定，不用一上来就选最长。只展示手电筒的侧键，可以先做一个短镜头；若买家需要看清「按键前、手指按下、灯亮后」的先后关系，再试一段不中断的动作镜头。在 [Flux Art 的 HappyWan 工作台](https://flux-art.cn/zh/models/happywan)（[English workspace](https://flux-art.cn/en/models/happywan)），官网当前列出的输出时长为 2–45 秒；这是可选范围，不代表每个商品都该一次生成 45 秒。

[12 月 8 日上线公告](https://flux-art.cn/zh/changelog)列出了文字、图片、音频和视频参考。用商品照确认外形，用获准的视频说明镜头或动作；如果有声音参考，先单独确认使用权限。成片里出现的色温、亮度和照射距离不等于实物测试结果。

## 先定镜头里的问题，再定时长

| 买家要看清什么 | 先试的做法 | 怎样决定是否加长 |
| --- | --- | --- |
| 侧键、接口或商品轮廓在哪里 | 从对应实拍起步，用一个机位或一个缓慢推进镜头 | 细节能看清就结束；如果需要展示另外一面，用可靠的另一张实拍另起镜头 |
| 一个动作如何发生 | 让起始状态、关键动作、完成状态留在同一连续段，如手指离开按钮后才看到点亮 | 动作被剪断或前后关系看不清时，才给这个镜头留更多时间 |
| 多个卖点或多种使用情境 | 拆成独立镜头，分别验收，再在剪辑中组合 | 只有切开会破坏同一动作的理解时才保留连续段；不为凑长度重复空镜 |

## 示例：手电筒从未点亮到点亮

1. **先准备证据。** 使用同一型号的实拍，能看到实际按钮、灯头和握持方式。有实拍的按键演示时，把它和用于美术方向的图分开。只有静态照、尚不确定开关逻辑时，先做外观展示，不让模型补演调光模式。
2. **用最短能讲清的镜头试一段。** 先验证按钮始终在同一侧、手指动作自然、点亮发生在按键之后。镜头推进若遮住手指就先改机位，不用加时长掩盖。静态参考图怎样选可见[商品视频首帧指南](../product-video-first-frame.md)。
3. **定看片段的去留。** 开场对照实拍核对结构，停在手指接触按钮的位置核对动作，再看结尾商品有没有换型号、标签或颜色。哪一段不符就缩短、重拍或替换该段。照射距离等需要证明的功能，改用真正的实拍测试资料。

可直接试写这个镜头要求：

> 用参考图中的同一只手电筒。固定机位，从侧面拍按钮；开头保持未点亮，手指按下后表现一次点亮。让按钮和手指都在画面内。不要改变按钮位置、灯头形状或外壳标识，不展示未经确认的调光、照射距离或防水效果。

## FAQ

**Q：45 秒一定比几段短片更好吗？** 不一定。只有同一动作必须连续看时才优先评估连续镜头；多个可分辨的卖点可以分段制作、分别返修。

**Q：只有 GPT Image 2.5 做的一张商品图，能证明视频里的开关和动作都正确吗？** 不能。可以拿通过核对的图做外观参考。要展示开关操作、多级调光或其他动作结果，还需要实拍、说明书或明确的商品资料。

**Q：没有参考视频还能开始吗？** 可以先考虑页面列出的文字或图片参考路径。只展示外形时没有必要凑齐所有输入；如果需要精确展示实物动作，优先补拍动作。

## EN Summary

Choose the shortest HappyWan shot that clearly shows what a shopper needs to see. Keep an action continuous only when its before-and-after sequence matters; separate unrelated selling points into independently reviewed shots. On Flux Art, use verified product evidence for appearance and motion, and never treat a generated demonstration as proof of performance.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
