# 商品图横竖版怎么交付？桌面和手机各用哪张｜Flux Art

商品图横竖版怎么交付？**给同一个 SKU 保留一张已验收母版，另交横版、竖版两个明确对应版位的文件；上线后在桌面和手机分别打开页面，确认实际加载的是哪张图。** 如果两份下载图都没问题，只有手机上切掉了商品，先查页面用了哪张，不要立刻回 [Flux Art](https://flux-art.cn) 重新生成。

## 先写清楚两个版位要看的是什么

以下以同一只带把水杯为例。尺寸是这次交付的示例，不代表电商平台统一要求。

| 版位 | 示例交付 | 必须看得见 | 谁负责 |
|---|---|---|---|
| 桌面活动区 | 1600 × 900 横版；水杯靠左，右侧给页面文字留空间 | 杯体与杯把完整；文字放上后不压产品 | 设计交已核准横图，网页负责人核对桌面实际加载文件 |
| 手机活动区 | 1200 × 1500 竖版；水杯放在中部，标题用页面文字 | 杯口、杯把与包装字都能辨认；底部行动按钮不挡商品 | 设计交独立竖图，网页负责人用窄屏核对 |

交接表还要保留完整 SKU、母版版本、两个文件名及各自批准版本。没有母版版本时，看到两张图的色温不同，很难判断哪张沿用了旧稿。画幅怎么裁，可先看 [GPT Image 2 电商产品图实操](models/gpt-image-2.md)的方图、竖图示例；这里重点是交付之后用对文件。

## 要换构图，还是只要换分辨率？

- **构图相同，只想给不同屏幕提供不同像素大小：** 同一版图等比导出即可。不要为每个像素尺寸重生成一次。
- **手机需要不同构图：** 分别交独立的横图与竖图，而不是把两图混进同一组只为分辨率选择的候选。自建网页可把具体切换条件交给开发者，参考 [MDN 响应式图片的 art direction 示例](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Responsive_images#art_direction)。使用店铺现成模块时，先确认模块能否独立配置移动端图片。
- **原图在目标画幅中保不住产品：** 从有真实依据的原图重新排版。确实需要换背景或重新构图时，可进入 [GPT Image 2 中文工作台](https://flux-art.cn/zh/models/gpt-image-2)或 [English workspace](https://flux-art.cn/en/models/gpt-image-2)。先按工作台显示核对可用设置，再检查结构、商标、配件与包装；画幅选对并不等于商品通过验收。

## 上线排查：先确定实际加载了哪张

1. 打开两份交付文件本身，核对画幅、文件名和商品版本。若竖图本来就少了杯把，先改导出或构图，调整网页不能补回文件里没有的内容。
2. 在目标页面按桌面和手机各预览一次。有条件时，再看切换宽度的前后两侧。用浏览器实际加载的图片地址对照交付表，不只核对后台看起来上传成功的缩略图。
3. **实载文件错了：** 检查页面的桌面／移动图配置及实际切换条件。**实载文件对但边缘被切：** 检查容器取景方式和是否有按钮遮挡。只修出错的版位，不覆盖另一份已通过文件。

最终把文件版本和前台预览同时交回验收。需要核对文案与模块位置时，可参阅[详情页长图工作流](05-detail-page.md)。

## 常见失败：手机预览通过，印刷时才发现价格和主体被裁

教学设定是门店上新海报。店主只提供一张授权拿铁照片，手机端活动页与店内打印需分别留白。先交一张看得清标签的对照图，再分别约定手机图的裁切安全区和打印文件的画幅、尺寸及出血。两个文件各自记录批准版本；手机截图不能替代打印验收。

如果生成环节改变了商品或包装，回到商家原照合成背景。价格和活动日期由商家确认，再分别排到印刷版和屏幕版。手机端确认浏览器实际加载的是哪个文件，纸面稿则按所需尺寸和识别距离单独检查。

[参考图到可印菜单的中文练习](https://github.com/AceDataCloud/Docs/blob/main/zh-Hans/use-cases/branded-ai-business-guide.mdx)来自案例平台 Ace Data Cloud 团队，仅作对照教学参考，未声明在 Flux Art 做过成品测试。

## FAQ

**Q: 电脑和手机都用同一张图，必须改成两张吗？**

不必。若同一构图在两边都看得清商品和关键信息，可以复用；只有构图或留白位置确实不同，才分别交付两个版本。

**Q: 手机明明已上传竖图，却还是看到横图，要重传吗？**

先查手机实载文件。若加载的是横版，优先核对版位配置或切换条件；若已经加载竖图，检查的是页面裁切与遮挡，不先重传。

**Q: 提高像素尺寸能解决手机上少了半个商品吗？**

不能自动解决。相同构图放大仍可能按同样方式被裁；需要检查竖版构图是否完整，以及页面是否加载并展示了它。

## EN Summary

When handing off landscape and portrait product images, keep one approved SKU master and map each export to its intended placement. Use scaled exports for the same composition and separate assets when narrow screens need a different crop. Compare the actual files loaded on desktop and mobile before regenerating in the [GPT Image 2 workspace](https://flux-art.cn/en/models/gpt-image-2).

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
