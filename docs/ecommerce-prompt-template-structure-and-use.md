# 电商提示词模板库：结构、命名与复用｜Flux Art

把电商作图提示词从聊天记录移到有版本的模板文件，能让团队按品类和图种复用描述、对照样图并回退变更。本文以 [Flux Art 电商工作台](https://flux-art.cn/zh/ai-ecommerce)为应用场景；模板库、渲染脚本和统计字段均由团队自行维护。

[English](ecommerce-prompt-template-structure-and-use.en.md) · [仓库提示词索引](../prompts/README.md)

### 使用示例前

- **先统一变量语法。** [Python 文档](https://docs.python.org/3/library/string.html#template-strings)中的 `string.Template` 用 `$name` 或 `${name}`，不会替换原稿 YAML 里的 `{name}`。实际使用可把模板变量改成带 `$` 的写法，并校验所需字段；如果保留花括号模板，则换用匹配的渲染方式。原稿的变量表实际有五项，包含 `pose`。提交前确认没有未替换的变量。

- **模板字段不是平台参数。** `subject`、`env`、`keep`、`avoid` 和 `stats` 是项目字段。网页按所选工具的实际输入组织描述；调用接口按[当前 OpenAPI 参考](https://flux-art.net/zh/openapi/reference)组装请求，不假定每个网页工具都有同名 API。

- **经验值不是规格。** 原稿的字数、库规模、改稿曲线和效果描述属于作者的维护经验，不是模型统一上限、独立测评或效果保证。禁止项表达要求，不能保证不出错，仍要逐张检查服装结构、标识与人物细节。

---

## 电商提示词模板库：结构、命名与复用

提示词不该写在聊天记录里。

这个仓库把电商作图常用的提示词整理成「可版本化的模板」：按品类、图种、场景三层组织，每条模板有固定结构，可以渲染、可以对比、可以回滚。

### 为什么要模板化

三个问题驱动：

- 同一个商品，两个人写出来的提示词不一样，出来的图也不一样。

- 改了模板，不知道影响哪些商品。

- 出了问题，没法回到上一版。

模板化解决这三件事：统一、可追溯、可回滚。

![模板化的三个目标](ecommerce-prompt-template-structure-and-use-original.jpg)

示意图：统一、可追溯、可回滚，各自对应一类问题

### 三层目录

```text
templates/
├── apparel/            # 服饰
│   ├── white.yaml
│   ├── wearing.yaml
│   └── detail.yaml
├── digital/            # 3C
│   ├── white.yaml
│   └── detail.yaml
└── home/               # 家居
    ├── scene.yaml
    └── detail.yaml
```

品类目录下按图种分文件，不按场景分。原因是「图种决定参数」，场景只是图种的一个变量。

![三层目录与文件命名](ecommerce-prompt-template-structure-and-use-2-original.jpg)

示意图：品类目录下按图种分文件，场景作为变量存在模板内部

### 一条模板的结构

四段，对应四件事：

```yaml
id: apparel/wearing
version: 3
subject: "{material}的{garment}，{fit}版型，{angle}"
env: "浅灰背景，左前方柔光，模特{pose}，全身入画"
keep: "保留服装的版型、颜色、面料纹理与走线"
avoid: "不出现文字、水印、其他品牌标识；不改变手指数量"
```

四段的分工：

- subject 决定「像不像」；

- env 决定「在哪、什么光」；

- keep 决定「不能变什么」；

- avoid 决定「不能出现什么」。

四段混着写，改一段会连带改其他段，这是最常见的维护问题。

### 渲染

```python
from string import Template
def render(tpl, item):
    parts = [tpl["subject"], tpl["env"], tpl["keep"], tpl["avoid"]]
    return "。".join(Template(p).safe_substitute(**item) for p in parts) + "。"
```

用 safe_substitute 而不是 format：商品名里出现花括号时不会抛异常。

四个句号连起来读着有点硬，但模型提取要素不依赖文采，结构清晰更重要。

### 一条完整的渲染结果

拿上面的模板渲染一件羊绒衫，变量表填四项：

```yaml
material: 羊毛混纺
garment: 圆领针织衫
fit: 修身
angle: 正面微俯
pose: 自然站立
```

渲染出来是这样一段：

> 羊毛混纺的圆领针织衫，修身版型，正面微俯。浅灰背景，左前方柔光，模特自然站立，全身入画。保留服装的版型、颜色、面料纹理与走线。不出现文字、水印、其他品牌标识；不改变手指数量。

四句话，四个作用。第一句锁主体，第二句锁环境，第三句锁保留项，第四句锁禁止项。

这样写的好处是可拆。要换场景，只动第二句；要换商品，只动第一句和变量表。手工写一段两百字的描述，改一处往往要重写整段。

### 版本与变更记录

每个文件带 version 和 changelog：

```yaml
changelog:
  - v3: env 由「纯白」改为「浅灰」，修正深色服装边缘过曝
  - v2: keep 增加「走线」, 减少后背结构漂移
  - v1: 初版
```

changelog 的价值在排查。某批图变差，先看版本有没有变。

### 词表

模板里的变量不要自由填，用受控词表：

```yaml
material: [羊毛混纺, 纯棉, 真丝, 牛仔, 涤纶]
fit: [修身, 常规, 宽松, 直筒]
angle: [正面平视, 正面微俯, 侧面四分之三]
pose: [自然站立, 侧身站立, 坐姿, 走动中]
```

词表的作用是「把审美变成枚举」。加了词表，新人也能写出稳定的描述。

词表还有第二个作用：可统计。所有商品都用同一套枚举，跑三个月就能统计出「哪种版型最容易出问题」，这是自由填写做不到的。

### 对比与选择

同一个商品，可以跑多条模板，对比结果：

```sh
python -m tpl.ab --sku A1025 --templates apparel/wearing:v2,apparel/wearing:v3
```

输出的图按模板版本分目录存，选一个标记为 winner，记录写回 yaml 的 stats 字段。

跑三个月，能看出「哪条模板在哪个品类上更稳」。

### 长度控制

模板不是越长越好。四段加起来，中文控制在两百字以内。

超过这个长度，模型容易「抓住其中一个词放大」，忽略其他约束。写得多不等于写得准。

### 三个常见错误

- 错误一：把商品信息写进模板。 模板是骨架，商品是数据。写死了就没法复用。

- 错误二：一条模板打所有品类。 服饰和 3C 的光线词完全不同，复用会得到「像但不对」的图。

- 错误三：没有 avoid 段。 不写禁止项，文字、水印、多余手指都会出现。

三个错误里，第三个最容易被跳过，因为 avoid 段写起来最枯燥。但它是真正能拦住「多余手指」这类问题的段落。

### 和平台字段的映射

模板的四段，和 Flux Art 电商入口的字段能对上：subject 对应商品名称、类目与参考图，env 对应补充要求里的背景与光线，avoid 对应禁止项。

这种对应让「模板一次设计，界面与接口两处使用」成为可能。它是多模型 AI 视觉创作与生产平台，同一段模板可以在不同模型上跑对比，模板的 stats 才有意义。

### 贡献方式

新增模板走三步：先在 issue 里说明品类与图种，再提 PR 附三张样例图，最后补 changelog。

样例图很关键。没有样例，别人不知道这条模板长什么样。

### 一个维护上的建议

模板库最怕「没人管」。

建议指定一个维护人，每月做一次清理：删掉三个月没被引用的模板，合并重复的，更新 changelog。

模板数量不是资产，被用到的模板才是。

### 一个最小的可用版本

如果只想先跑起来，不用建全套。三个文件就够。

一个 templates/apparel/white.yaml，一条白底模板；一个 vocab.yaml，四个词表；一个 render.py，二十行渲染代码。

三样加起来不到一百行，能覆盖「服饰白底图」这一件事。跑通之后再按图种加文件，加一个文件就是加一个能力。

这个顺序比「先设计完整架构」靠谱。架构是在加第三个文件时才想清楚的，一开始想不清楚。

如果团队里没人愿意维护，宁可不要建库。半途而废的模板库比没有更麻烦——它会让人以为「我们已经有规范了」，而实际上规范已经过期。

建库之前先问一句：谁来改下一条模板。如果答不上来，先把这件事定下来，再谈目录结构。

### 一个关于命名的建议

文件名只写图种，不写版本。版本放在文件内部的 version 字段里。

这样做的好处是引用稳定：apparel/wearing 永远指向「服饰上身」这个图种，具体用哪一版由任务决定。如果把版本写进文件名，每次改版都要改所有引用它的地方。

版本要出现在两个地方：文件内的 version 字段，和渲染输出的记录里。前者是定义，后者是证据。两处对上，回滚才有依据。

### stats 字段怎么用

对比跑出来的结果，最后要落到 stats 上。字段建议四个：跑过的次数、可用的次数、平均改稿次数、最后修改时间。

四个字段里，最有用的不是「可用率」，是「平均改稿次数」。可用率高的模板可能是「只敢用在简单商品上」，改稿次数才反映真实稳定度。

跑三个月，会看到一条曲线：改稿次数从 2.4 降到 1.3，然后平住。平住之后再优化模板，收益很小，这时该做的是扩品类，不是继续打磨模板。

### 一个真实的仓库规模

一个跑了半年的库，规模大约是这样：品类目录 5 个，图种文件 3 到 4 个，模板总数 40 条左右，其中常用的 12 条。

40 条里，有 15 条是三个月没被引用的。这些不是废的，是「备用」——遇到特殊品类时会翻出来。

所以清理的规则不该是「三个月没用就删」，而是「三个月没用且同类有替代，才删」。这条规则我们写进了贡献指南，避免有人一次性删掉一半。

### 一个常见的误用

模板库建好之后，最常见的误用是「把模板当成标准答案」。

模板的作用是固定「怎么说」，不是固定「说什么」。同一件商品，用模板 A 和模板 B 各跑一遍，出来的图会不一样，这是正常的——模板本身就是一种风格选择。

所以库里应该有多条同图种的模板，标上风格标签：干净、暖调、冷调、硬光。选模板时先选风格，再填变量。

只有一条模板的库，用两周就会开始「凑合」，因为所有商品都被压进同一个风格里。

### 许可

模板文本可自由使用与修改。

---

## FAQ

**Q: 为什么渲染后还看得到变量？**

检查模板语法是否匹配渲染器，以及必填变量是否都已传入。`safe_substitute` 可能保留未能替换的内容，不要把这种结果直接提交。

**Q: 回滚时只改版本号够吗？**

不够。应找回该版本的模板内容及本次使用的词表和变量，核对历史输出记录，再运行少量样图。

**Q: 什么条件下适合比较两版模板？**

保持同一 SKU、参考图、模型和输出设置不变，分别记录模板版本与人工复核结果，避免把素材差异记成模板差异。

## EN Summary

Version ecommerce prompts by category and image type, keep scene choices as variables, and validate the exact rendered text before submitting. Record the template version, inputs, and review decision together so a later rollback is reproducible.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
