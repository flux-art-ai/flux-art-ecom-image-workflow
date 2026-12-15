# Nano Banana 2.1 参考图上传后旋转怎么办？先查是哪一步转了｜Flux Art

遇到 Nano Banana 2.1 参考图上传后旋转，先在 Flux Art 核对提交前的预览，不要直接再生成一张。如果手机相册里是正的，另一款查看器或上传预览却是横的，先保留原片，另存一份方向已落实到像素的副本，再单独上传对照。只有下载的成品才转了方向，就按构图或编辑结果排查，不把症状一概归因于手机照片。

## 看方向第一次在哪一步变了

在同一张箱装商品实拍中找两个标记，例如「盒盖在上」与「接口缺口在右」。不要只看图片框是长是方：图片框的画幅和商品朝向是两回事。

| 第一次出现差异的位置 | 先做什么 |
|---|---|
| 本地两个查看器显示不同 | 检查同一个文件是否带 EXIF 方向信息；先把正确方向落实到副本像素，再重开确认 |
| 本地正确，上传预览不对 | 确认选中的是哪份文件；重新上传已核对的副本，同一次只比较这一张，不先改提示词或画幅 |
| 预览正确，下载图里的商品却倒向另一侧 | 对照同一 SKU 的原图，检查商品位置、左右与包装文字；先限制编辑目标，不翻转整张图补救 |
| 下载图正确，商品页看起来却缺边或变窄 | 检查该版位实际载入的文件和裁切，按[商品图横竖版交付指南](product-image-responsive-handoff.md)处理 |

## 另存一份能稳定判读的参考图

1. **保留原片不动。** 用本地图像编辑器把画面转到商品的实际朝向，导出一份已应用该变换的副本，而不是只修改相册中的显示角度。程序预处理可查 [Pillow 的方向处理说明](https://pillow.readthedocs.io/en/stable/reference/ImageOps.html#PIL.ImageOps.exif_transpose)：它按方向标记变换像素，再去掉对应的方向信息。不要先删除标记再期待照片自动转正。
2. **重新打开导出后的文件。** 用另一个查看器核对宽高、盒盖和接口位置；如果包装字反了，先排查有没有镜像，不要只看「竖图变回竖图」。方向正确后再保存这一份用来编辑，清楚标明是哪个 SKU 和视角。
3. **用一张图复核上传。** 打开 [Nano Banana 2.1 中文模型页](https://flux-art.cn/zh/models/nano-banana-2-1)或 [English model page](https://flux-art.cn/en/models/nano-banana-2-1)，进入图片编辑，单独上传副本。预览方向仍不对时，先记录源文件与预览差异，不连续提交生成；如果连预览都没出现，转到[商品参考图上传排查](product-reference-upload-stuck.md)。

预览通过后，才加入明确的修改项。比如「仅把台面换成浅木色，盒盖始终在上、接口缺口留在右侧、包装文字不得镜像」。下载后，再用同两处不对称细节复核。这套检查不预设某个平台读取方向标记的方式。

## FAQ

**Q：把输出画幅从横图换成竖图，能修好参考图方向吗？**

不能替代对输入的修正。先确认商品在画面里是正的，再按发布版位选择画幅。

**Q：相册里的原图看起来没问题，为什么还要开另一个查看器？**

照片可能依赖方向信息显示。不同查看流程不一定给出同一结果；用重新打开的导出副本确认你准备上传的实际像素朝向。

**Q：单张通过后可以直接放回整批参考图吗？**

先逐张检查需要加入的照片，尤其是同一批中横竖混拍的角度。文件名和 SKU 对上之后再恢复批次；不要用一张合格图替代对整批输入的确认。

## EN Summary

If a Nano Banana 2.1 reference photo looks rotated after upload, compare the local export, upload preview and downloaded output separately. Keep the original, export a copy with the orientation applied to its pixels, and reopen that copy before uploading. Use two real product landmarks to distinguish rotation from mirroring or cropping.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
