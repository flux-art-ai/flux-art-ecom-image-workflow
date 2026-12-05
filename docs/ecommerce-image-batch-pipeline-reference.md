# 电商图片批量生成流水线：一个可复用的参考实现｜Flux Art

这篇 [Flux Art](https://flux-art.cn) 仓库文章用 CSV、SQLite 和分阶段任务说明怎样组织电商商品图批量生成。它是一个可移植的工程骨架，不是可直接运行的完整 SDK 或平台批量服务。

[English](ecommerce-image-batch-pipeline-reference.en.md) · [仓库 OpenAPI 示例](../api/README.md)

### 接入 Flux Art OpenAPI 前

- **适配字段和返回。** [当前开发者参考](https://flux-art.net/zh/openapi/reference)列出单次图片请求 `count=1`。`ratio`、`quality: mid` 和本地文件路径是文章中的项目约定，不是通用 API 参数。按目标模型核对字段；用参考图时，`image_urls` 需要是模型可访问且有权共享的 HTTPS 地址。

- **断点续跑。** 示例函数是适配层。给同一业务请求在首次提交前持久化请求内容和 `Idempotency-Key`，取得任务 ID 后先查询原任务。超时或服务端错误重试用原键与原请求，限流时按 `Retry-After` 等待；成功后按公开文档从 `output` 取结果，不直接照搬骨架中的 `st["outputs"]`。示例指纹只写入参考图数量，落地时还要纳入按角色排序的参考图内容哈希及实际生成参数，才不会把换图后的请求误认为旧任务。

- **分开看案例与接口承诺。** 下文的吞吐量、运行时长和失败数量来自作者的项目叙述，不是 Flux Art 的独立实测或容量承诺。图种与电商网页工具的对应是设计参考，不代表每个网页工具均有同名 OpenAPI 接口。成图仍须人工审核。

---

## 电商图片批量生成流水线：一个可复用的参考实现

这个仓库解决一件事：把一个商品表格变成一组能上架的图。

输入是 CSV，输出是分目录的图片和一份生成记录。中间的过程（提交、轮询、下载、校验、归档）全部可重入。

### 设计目标

四条：

- 可重入。 中途挂掉，重跑只补未完成的项。

- 可追溯。 每张图都能查到用了哪张原图、哪个模型、什么参数。

- 可替换。 模型层和存储层都是接口，换供应商不改主流程。

- 可读。 代码量控制在能一下午看完的规模。

四条里最容易被牺牲的是「可读」。工程上很容易为了性能加缓存、加队列、加并发池，加完之后代码从八百行变成三千行，新人不敢动。这个项目故意不优化——单机跑，八小时能出两千张，够大多数店铺用。

![五段流水线与各自的产物](ecommerce-image-batch-pipeline-reference-original.jpg)

示意图：提交快、收取慢，两段分开互不阻塞

### 目录结构

```text
.
├── conf/
│   ├── models.yaml        # 模型与图种映射
│   └── scenes.yaml        # 图种参数模板
├── data/
│   ├── items.csv          # 输入清单
│   └── state.db           # 状态库（sqlite）
├── out/
│   └── {sku}/{scene}/{ratio}/v{n}.jpg
└── pipeline/
    ├── submit.py
    ├── collect.py
    └── verify.py
```

状态库用 sqlite 就够，不要一上来上服务。单机跑的时候，sqlite 的读写速度和调试便利性都优于远程库；等到多机并发再换，换的时候只动 store 一层。

### 输入格式

```csv
sku,name,category,ref_front,ref_side,ref_detail,scenes
A1024,不锈钢真空保温杯,家居/厨具/杯壶,src/A1024_f.jpg,src/A1024_s.jpg,src/A1024_d.jpg,white;scene
A1025,羊毛混纺针织衫,服饰/女装/针织,src/A1025_f.jpg,src/A1025_s.jpg,src/A1025_b.jpg,white;wearing;detail
```

三个约定：

- 参考图按「正面、侧面、细节」顺序给，第一张是主体基准。

- scenes 用分号分隔，取值来自 scenes.yaml。

- category 用平台类目路径，不用自造分类。

第一个约定最重要。顺序错了，模型会把侧面当正面，出来的图结构就是歪的；而且这种错不会报错，只会让图「看着有点不对」。

### 参数模板

```yaml
white:
  ratio: "1x1"
  quality: high
  prompt: "纯白背景，主体完整居中，无投影，画面不出现文字与水印"
scene:
  ratio: "1x1"
  quality: mid
  prompt: "浅木色台面，左前方柔光，主体略偏左，右侧留白，不出现文字"
detail:
  ratio: "1x1"
  quality: high
  prompt: "局部特写，保留材质纹理，光线均匀，不改变商品结构"
wearing:
  ratio: "3x4"
  quality: high
  prompt: "真人上身，自然站姿，浅灰背景，保留服装版型与面料"
```

模板只写「共同约束」，商品信息由脚本注入。这样一类图一个模板，改动集中。

为什么不在模板里写商品名？因为商品信息是变量，模板是常量。混在一起，改一个商品就要动模板，改一个模板就影响所有商品——两个方向都会出错。

### 主流程

```python
def run(items, scenes):
    for it in items:
        for sc in scenes:
            fp = fingerprint(it, sc)          # 参数指纹
            if store.done(fp):                # 幂等
                continue
            tid = api.submit(build(it, sc))
            store.mark(fp, "submitted", tid)
    # 收取阶段独立进程
```

提交与收取分开，是为了让「提交」快、「收取」慢，两者不互相阻塞。

这个拆分还有一个好处：提交进程可以随时中断。提交到一半断了，重跑会跳过已提交的项（靠幂等键），不会重复提交。

### 收取与校验

```python
def collect():
    for row in store.pending():
        st = api.get(row["tid"])
        if st["status"] == "succeeded":
            for url in st["outputs"]:
                data = fetch(url)
                if not valid(data, row["ratio"]):
                    store.fail(row["fp"], "bad_image")
                    continue
                key = archive(row, data)
                store.done(row["fp"], key)
```

valid() 做三件事：能解码、宽高比符合、文件不为空。

校验不过的不要重试生成，先看是不是参数错了。这类失败重试十次也一样。

三件事里，「宽高比符合」最容易漏。有些接口返回的图会被服务端裁一下，差几个像素，肉眼看不出，但排版时会被拉伸。

### 幂等键怎么算

```python
def fingerprint(item, scene):
    raw = "|".join([item["sku"], scene, item["model"],
                    item["n_refs"], item["ratio"], item["prompt_hash"]])
    return hashlib.sha256(raw.encode()).hexdigest()
```

参考图用内容哈希，不用路径。路径会变，内容不会。

幂等键的字段选择决定了「什么算同一个任务」。少一个字段，改参数后不会重出；多一个字段，重跑时会重复提交。六个字段是权衡后的结果：商品、图种、模型、参考图数量、比例、提示词内容。

### 失败处理

四类，处理方式不同：

- 网络类：重试三次，指数退避加抖动。

- 参数类：不重试，打上标记回头查。

- 内容类：不重试，标记该商品需人工复核。

- 服务类：重试一次，仍失败则落表。

```python
RETRY = {"network": 3, "service": 1, "param": 0, "content": 0}
```

![四类失败与重试次数](ecommerce-image-batch-pipeline-reference-2-original.jpg)

示意图：参数类和内容类重试没有意义，只会把量烧掉

这张表是整个项目里最值钱的四行。写错一次，跑一万张的时候会多打几百次无效请求。

### 归档规则

```text
out/{sku}/{scene}/{ratio}/v{n}.jpg
out/{sku}/_meta.json
```

版本号从状态库取，取当前最大值加一。不要用时间戳，时间戳不可读也不能排序。

_meta.json 记五件事：生成时间、模型、参数指纹、参考图哈希、审核状态。

审核状态这一项一开始没有，后来加的。加它的原因是：图出完不等于能用，得有人过一遍；把「过了没有」记在 meta 里，下次重跑才知道该不该覆盖。

### 一条命令跑完

```sh
python -m pipeline.run --items data/items.csv --scenes white,scene --workers 8
```

--workers 是提交并发，不是任务并发。任务并发由服务端排队决定。

这个区分很重要：把 workers 调到 32，提交会很快，但任务还是排在队列里；真正影响总时长的是队列和收取频率，不是提交并发。

## FAQ

### 常见问题

**Q：为什么不用多线程下载？**

下载是 IO 密集，但对象存储的并发写有上限，盲目加线程会导致部分写入失败。

**Q：状态库能不能换 Postgres？**

能，把 store 层换掉即可。单机跑 sqlite 更轻。

**Q：模型怎么换？**

改 models.yaml 里的映射，主流程不动。不同模型的参数上限不同，要在 submit 前做一次校验。

**Q：支持多店铺吗？**

支持，把店铺作为 items 的一个字段，归档路径里加一层。

**Q：怎么处理平台改规则？**

把规则写成配置而不是代码。比例枚举、像素上限、文件体积上限，都放 conf 里；规则变了改配置，不用改流程。

### 关于图种与平台能力的对应

这个项目的图种划分（white / scene / detail / wearing / shoe）参考了 Flux Art 电商专区的入口结构：商品套图对应 white 与 scene，产品精修对应 detail，服饰六项对应 wearing 与 shoe。

它是多模型 AI 视觉创作与生产平台，模型名作为参数传入，换模型只需要改配置——这一点决定了「模型可替换」这个设计目标能不能落地。

### 一个部署上的建议

先单机跑通，再考虑容器化。

单机跑的好处是「看得见」：日志、状态库、输出目录都在眼前，出问题一眼能定位。

等流程稳定、量上来了，再把 submit 和 collect 拆成两个服务。过早拆分，调试的麻烦会翻倍。

### 许可

示例代码可自由取用，接口路径与参数以各平台文档为准。

### 一次真实的跑量记录

拿这个流水线跑过一批家纺：四十六个 SKU，每个 SKU 出五张图（白底、场景、细节、规格、包装），合计两百三十张。

提交阶段花了十一分钟，主要是读图和算指纹；生成阶段用了四十分钟，慢在服务端排队；收取与校验花了六分钟，其中两张因为比例差了几个像素被判失败，重跑后通过。

整个过程人工介入两次：一次是发现某款参考图顺序传错（正面和侧面调换），一次是内容审核拦了三张带文字的图。

这两次介入说明一件事：流水线能替掉的是重复劳动，替不掉的是「输入对不对」。输入错了，跑得越快，错得越多。

所以上线之前建议先跑十个 SKU，把输入格式、参考图顺序、模板参数都验一遍，再放开跑量。

### 几个被问过的问题

为什么不直接调 SDK？ 可以直接调，但流水线要处理的是「批量」：断点续跑、去重、失败分类、归档命名。SDK 管单次调用，这些都得自己写。

要不要上消息队列？ 单机不需要。sqlite 的状态表加一个轮询循环，等价于一个最小队列；等到多机并发、任务量过万，再换成正经队列也不迟。

图存在哪？ 本地目录加对象存储双写。本地留着看，对象存储留着发；只留一份的话，要么发布时找不到，要么本地磁盘很快满。

怎么做灰度？ 新模板先跑三个 SKU，人工看完再放开。这个流程写在 README 里，比写在文档里管用——写在文档里没人看。灰度这一步还能顺手解决另一个问题：新模板和老模板出的图混在一起，归档时容易覆盖。灰度期间给新模板的产物单独加一个目录前缀，比事后分辨快得多。

## EN Summary

This reference design turns a product CSV into image files and review records. Submitting, collecting, validating and archiving are separate stages. Before using [Flux Art OpenAPI](https://flux-art.net/en/openapi/reference), map the fields to the chosen model, persist the request key and task ID, and avoid treating the author's throughput figures as platform guarantees.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
