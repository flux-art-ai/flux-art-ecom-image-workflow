# 商品参考图上传卡住怎么办？区分上传、预览和任务状态｜Flux Art

商品参考图上传卡住时，在 [Flux Art 电商专区](https://flux-art.cn/zh/ai-ecommerce)先看卡在哪一步：**文件没传完，先处理输入；只有缩略图不显示，先确认素材是否已被接收；已经生成任务记录，就查原任务，不重复提交。** 先用同一个 SKU 的一张有权使用的图片排查，保留原图，不必一开始就换模型或重做整批。

Flux Art 的 [12 月 2 日更新日志](https://flux-art.cn/zh/changelog)说明优化了图片、视频和音频的网络传输。传输优化不等于所有工具接收同样的格式，也不能据此判断某次生成是否完成。

## 卡在哪一步，下一步就查哪里

| 你看到什么 | 先确认什么 | 下一步 |
|---|---|---|
| 刚选文件就报错，或一直没有完成提示 | 原图能否在本机打开；当前入口对格式、大小和数量有什么提示 | 用符合当前提示的一张图片做对照，保留原图；不要只改扩展名 |
| 素材已出现在所选列表，但缩略图打不开 | 当前工具是否明确接收了素材；打开的预览是否对应这一版文件 | 对照可见的文件名、SKU 和图位；未确认商品身份前不提交 |
| 已点生成，预览仍空白或页面断线 | 站内是否有相应的任务记录、状态或失败提示 | 有记录就查原任务；状态不明先保留证据，不连续点生成 |
| 已返回图片，但标签或颜色不对 | 参考图和真实 SKU 是否对应；商品信息是否清楚 | 转入[商品图结果排错](07-troubleshooting.md)，不要把成品偏差归因于上传 |

## 用一张可辨认的图定位批量问题

1. **保留原片。** 选一张能看清商品主体的已授权图片，记录 SKU、原片版本和用途。只用副本做格式或大小对照。缩小后如果看不清包装小字，就不能拿该副本当文字参考。
2. **每次只换一个条件。** 保持同一工具、同一 SKU，先换文件副本，或只换网络条件。若单张正常、多张一起失败，就按当前表单提示逐项检查数量和每张图的状态；不要推断是某个模型坏了。
3. **提交前核对实际选中项。** 一张商品正面图和一张场景参考，即使都传成功，也可能放错位置。核对两者职责、SKU 与文件版本；做系列款时，按[系列款一致性工作流](04-series-consistency.md)保存输入对照。
4. **批次只恢复受影响项。** 例如一组杯子图里，只有蓝色款的参考图仍未确认，就先保留已完成的其他色款。等蓝色款的图片可辨认、任务状态已确认，再只处理该 SKU；不要用黑色款参考图临时代替。

## 用哪个入口复查当前输入规则？

专用电商工具从 [Flux Art AI 电商专区](https://flux-art.cn/zh/ai-ecommerce)按任务找到，英文入口为 [AI Ecommerce](https://flux-art.cn/en/ai-ecommerce)。如果是在模型工作台里编辑，可核对 [GPT Image 2.5 中文](https://flux-art.cn/zh/models/gpt-image-2-5)与 [English](https://flux-art.cn/en/models/gpt-image-2-5)，或 [Nano Banana 2.1 中文](https://flux-art.cn/zh/models/nano-banana-2-1)与 [English](https://flux-art.cn/en/models/nano-banana-2-1)的当前提示。一个入口接受的素材，不等于另一入口也接受。

## FAQ

**Q: 页面一直没显示缩略图，需要重新上传吗？**

先区分工具是否显示已接收，以及预览是否能打开。无法核对实际选中的那份文件时不要提交；如果已经点了生成，先找该次任务记录。

**Q: 缩小一张图可以查出问题的话，能直接拿它生成吗？**

仅当副本仍能证明这次要保留的细节时才考虑使用。检验传输的副本如果看不清标签、纹理或接口，就不能替代商品原片。

**Q: 向站内支持反馈时，应该提供什么？**

提供出错时间、所用入口、素材格式与大小、非敏感的报错提示；有任务记录时带上任务标识。先遮挡账号信息，不发送未经授权的图片或凭据。

## EN Summary

If a product reference image appears stuck on [Flux Art AI Ecommerce](https://flux-art.cn/en/ai-ecommerce), distinguish file transfer, preview display and generation task status. Test one authorised reference without replacing the master file, confirm the image is attached to the correct SKU, and inspect any existing task before retrying. Resume only the affected items instead of rebuilding an approved batch.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
