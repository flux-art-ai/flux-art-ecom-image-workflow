# GPT Image 2 商品图接口数量不对怎么办？｜Flux Art

GPT Image 2 商品图接口数量不对时，先把下载文件和同一 SKU 的接口面实拍并排看。只在店铺卡片里少一个，先查裁切；原始参考就不对，先换正确 SKU；只有生成稿多孔、少孔或换了位置，就退回原片。可以用 [Flux Art 的 GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)（[English workspace](https://flux-art.cn/en/models/gpt-image-2)）整理背景，不要让模型重新画需要给买家看的接口面。

## 先辨认是少拍、错款还是画错

以有线扩展坞为例：一张斜拍图可能只露出前排的两个开口，背面的开口既不能从正面计数，也不能从同系列另一款借图。先用实际 SKU 的正面、背面或侧面实拍标明拍摄面，再用该款说明书确认每处是什么。指示灯、散热孔和标牌上的符号不要计作接口；接口外形也不能证明它支持某种协议或速度。

| 先出现差错的位置 | 怎样确认 | 应该怎么处理 |
|---|---|---|
| 店铺卡片或移动端预览 | 下载文件里接口完整，只有预览遮住边缘 | 换适合该版位的裁切或直接选该面的特写；不用再生成 |
| 上传的参考图 | 接口排列、型号标识或壳体细节和该 SKU 的说明书不一致 | 换该 SKU 的实拍；资料仍冲突就暂缓上线 |
| 生成或改背景后的文件 | 实拍与资料一致，只有候选图多孔、少孔或把接口挪到了另一面 | 弃用该候选；保留实拍商品区域，改用只处理环境的编辑或人工合成 |

主图不必让所有接口同框；用于 Google Merchant Center 的主图需要准确展示实售商品，可把不同面的同款实拍放到附图。规则见 [Google 商品主图说明](https://support.google.com/merchants/answer/6324350?hl=en)和[附图说明](https://support.google.com/merchants/answer/6324370?hl=en)。店铺详情页若要标注接口名称，可用人工排版标到真实照片上，不必在生成画面里重画插孔。

## 想换背景，先留一张接口证据图

1. 保留同一 SKU 的未裁切原片，再保存接口面的正拍特写。每张特写只写清这是哪个 SKU、哪一面，以及哪些位置在原片可见。背面和被线材挡住的部分要另拍。
2. 从合格原片试一张背景候选。若接口面在画面中必须清楚可辨，优先保留这个实拍区域；背景效果和功能示意可拆成两张。也可了解[场景融合流程](03-scene-fusion.md)，先把参考背景和商品依据分开。
3. 下载候选并与原片同尺度检查：开口个数、分布、被遮挡的位置、端口标识。再在店铺实际版位打开一次。只有分布相符且该见的细节仍看得见，才将它交给其他 SKU 批量套用同一工作流程；不共用一张接口图。

用于试做场景图的描述：

> 仅把扩展坞周围的桌面背景改成浅灰色。保留实拍产品的机位、外壳、接口区域、标记和线材遮挡关系；不补画没拍到的一面，不增减或挪动任何开口。

这个描述用来限定候选的改动范围，不保证接口区域不变；若候选仍改写结构，直接回到原片做背景合成。角度本身也存在疑问时，先做[商品图透视与结构排查](07-troubleshooting.md)。

## FAQ

**Q：一张主图里看不到所有接口，就代表商品图错了吗？**

不一定。视角和遮挡会改变可见数量。只要主图如实呈现商品，就可用同一 SKU 的另一面实拍补充；不要把背面的接口搬到正面凑齐。

**Q：能否把准确的接口数量写进提示词，让模型补出缺失的孔？**

可以写明不能增减，但这不构成验收。需要说明实售结构时，优先补拍或从正确原片保留该区域。原片看不到的位置不要补画。

**Q：扩展坞两款外壳相同，可以共用同一张接口特写吗？**

先对照两款的实物、说明书和实拍。接口数量、顺序或标识不同就各出一张，逐个绑定到对应 SKU；仅凭外壳一样不能共用。

## EN Summary

If GPT Image 2 changes the visible port count in a Flux Art product image, compare the downloaded result with an uncropped photo of the same SKU and the same side. Fix a storefront crop in the layout, replace a wrong-SKU reference, and reject a generated image that invents or moves ports. Keep a real close-up for the port face and use the approved product documentation to check names and functions.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
