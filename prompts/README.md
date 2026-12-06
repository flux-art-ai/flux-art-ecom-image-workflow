# 提示词模板库(中英对照)

按图型分文件;全部可直接复制。可替换字段使用 `[]`。更多现成提示词:Flux Art 站内提示词库有 20K+ 条(官网 flux-art.cn)。

想先搭建提示词再选图型时，可读[电商作图提示词四段结构与中英模板](../docs/prompt-structure.md)。

需要将模板变成可检索、可复核的团队资料时，参考[电商 AI 提示词模板库的分类、版本与验收方法](../docs/prompt-template-library.md)。

需要用 Git 管理目录、模型适配、回归用例和版本回滚时，参阅[出图提示词仓库的目录怎么分](../docs/prompt-repository-layout.md)。

需要评审提示词改动、先用少量 SKU 对比、再保留可回退版本时，参阅[提示词当代码管：目录、版本与回滚](../docs/prompt-as-code.md) · [English](../docs/prompt-as-code.en.md)。

需要搭建最小模板库时，参阅[电商提示词模板库：结构、命名与复用](../docs/ecommerce-prompt-template-structure-and-use.md) · [English](../docs/ecommerce-prompt-template-structure-and-use.en.md)，包含四段模板、受控词表、对比记录和渲染语法说明。

## white-background 白底图

```text
纯白无缝背景,商品居中,无阴影,无文字,无道具,无边框
```
```text
pure seamless white background, product centered, no shadow, no text, no props, no border
```

## promo-copy 促销主图(带中文文案)

```text
电商促销主图,1:1。主体:[产品],置于[背景],上方 1/5 留白放标题,
标题文案:"[限时上新]",整体明亮通透,文字不遮挡商品
```
```text
e-commerce promo hero, 1:1, subject [product] on [background], headline "[text]" in top 1/5,
bright commercial style, text never covers the product
```

## scene-fusion 场景融合(配 1–3 张参考图)

```text
将商品自然放入参考场景,保持商品外观不变,光影与场景一致,视角:[平视],不添加文字
```
```text
place the product naturally into the reference scene, keep product unchanged,
match lighting and perspective, no text
```

## series 系列款一致性(配 ≤14 张参考图)

```text
延续参考图整体风格与构图,更换主体为:[新品],保持色调/光线/留白一致,不加新装饰
```
```text
follow the reference set's style and composition, swap subject to [new product],
keep palette/lighting/spacing consistent, no new decorations
```

## detail-block 详情页功能块(只出图不出字)

```text
电商详情页功能展示图,主体:[产品+使用状态],背景简洁纯色,不添加任何文字与图标,
预留上方 1/6 空白
```
```text
detail-page feature shot, subject [product in use], clean solid background,
absolutely no text or icons, keep top 1/6 empty
```

## 通用负面清单(按需追加)

```text
无水印,无多余文字,无边框,无夸张促销词,不改变商品外观
```

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
