# SKU 批量图任务编排：从标签表到整组图｜Flux Art

批量制作主图和详情图时，可以先用标签表拆分 SKU 与图种，再记录每次提交及结果。本篇以 [Flux Art SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch)为应用场景，保留任务编排示例和测评团队提供的案例数据。

[English version](sku-batch-image-orchestration.en.md) · [电商图工作流](../README.md)

### 接入前先区分网页工具与 OpenAPI

原文的 `api.submit` 和 `api.wait` 是示例抽象，不是 Flux Art 的公开接口方法。网页端的 SKU 标签与清晰度选项，不直接等于 API 的请求字段。接口接入请按 [Flux Art OpenAPI 文档](https://flux-art.net/zh/openapi/reference)核对当前模型和字段；创建超时后复用原 `Idempotency-Key`，拿到任务 ID 就保存并查询。只用本地指纹和成功记录，无法覆盖请求已创建但进程在落库前退出的情况。

下文失败案例由测评团队实测提供，数字仅对应那次批次，不代表其他商品、模型或账户会获得同样结果。

---

## SKU 批量图任务编排：从标签表到整组图

一个款五个颜色四个尺码，二十个 SKU，每个 SKU 要两张图（主图、详情页图），一共四十张。

一张张点四十次不现实。这个示例给出一套编排：读标签表、算参数、控并发、断点续跑、结果对账。

五个环节里，前两个决定「会不会出错」，后三个决定「出错之后能不能救回来」。

### 输入：标签表

```csv
sku,color,size,material,template
A1024-BLK-S,黑色,S,涤纶,sku_main
A1024-BLK-M,黑色,M,涤纶,sku_main
A1024-WHT-S,白色,S,涤纶,sku_main
```

四个字段对应平台要求的标签结构：颜色 + 尺码 + 材质或版型。顺序不要换，换了会串组。

标签表是整个编排的单一事实来源。所有参数都从它派生，代码里不写死任何一个颜色或尺码。

### 标签怎么拼

```python
def label(row):
    return "+".join([row["color"], row["size"], row["material"]])
```

拼出来的「黑色+S+涤纶」就是一张图的完整描述。一个标签一张图，不要在一个标签里塞两个规格。

标签的长度也要管。有的接口对标签长度有上限，超了会静默截断，截断之后两个不同的 SKU 可能拼出同一个标签，直接串组。

![标签表的四列与派生关系](sku-batch-image-orchestration-original.jpg)

示意图：标签表是单一来源，参数、文件名、任务号都从它派生

### 参数模板

```yaml
sku_main:
  ratio: "1x1"
  quality: high
  prompt: "纯白背景，主体完整居中，商品颜色为{color}，不出现文字与水印"
sku_detail:
  ratio: "3x4"
  quality: mid
  prompt: "浅灰背景，左前方柔光，主体占画面三分之二，保留面料纹理"
```

模板里只引用变量，不写死颜色。颜色从标签表来。

模板和标签表之间只有一处耦合：变量名。变量名写错，渲染时会抛异常，不会静默出一个错的图——这一点比很多配置系统可靠。

### 并发控制

```python
import threading, time
class Limiter:
    def __init__(self, rate, burst):
        self.rate, self.burst = rate, burst
        self.tokens, self.t = burst, time.time()
        self.lock = threading.Lock()
    def acquire(self):
        with self.lock:
            now = time.time()
            self.tokens = min(self.burst, self.tokens + (now - self.t) * self.rate)
            self.t = now
            if self.tokens < 1:
                time.sleep((1 - self.tokens) / self.rate)
                self.tokens = 0
            else:
                self.tokens -= 1
```

限速放在提交前。放在重试里，等于没限。

### 编排

```python
def run(rows, workers=8, rate=1.0):
    lim = Limiter(rate=rate, burst=4)
    def one(row):
        lim.acquire()
        fp = fingerprint(row)
        if store.done(fp):
            return "skip"
        tid = api.submit(build(row))
        outs = api.wait(tid, timeout=timeout_of(row))
        return store.save(row, tid, outs, fp)
    with ThreadPoolExecutor(max_workers=workers) as ex:
        return list(ex.map(one, rows))
```

timeout_of(row) 按图种给不同超时：主图短，上身长。

fingerprint(row) 是幂等的关键。它由「标签 + 模板名 + 模板版本」拼成，同一组输入永远得到同一个指纹。有了它，重跑才不会重复提交。

![任务编排的五个环节](sku-batch-image-orchestration-2-original.jpg)

示意图：读表、算参数、限速提交、等待、落库，五段一条线

### 断点续跑

三个状态：submitted、succeeded、failed。

重跑只处理非 succeeded。failed 要区分「可重试」与「不可重试」，不可重试的直接跳过并记原因。

```python
def pending(rows):
    return [r for r in rows
            if store.state(fingerprint(r)) not in ("succeeded", "dead")]
```

「dead」这个状态容易被省略，省略的后果是：每次重跑都去撞同一批注定失败的任务，跑十次失败十次，还占着并发。

### 对账

```python
def reconcile(rows):
    total = len(rows)
    ok = sum(1 for r in rows if store.state(fingerprint(r)) == "succeeded")
    dead = sum(1 for r in rows if store.state(fingerprint(r)) == "dead")
    assert ok + dead == total, "有任务既没成功也没失败"
    return {"total": total, "ok": ok, "dead": dead}
```

这条断言很重要。批量任务最怕「静默丢失」——既没成功也没失败，没人发现。

对账的时机也要定。跑完就查一次只是第一层，更实用的是每天固定查一次：把前一天的所有批次跑一遍断言，找出「卡在中间」的任务。这类任务往往在第一批之后就存在了，只是没人看。

### 命名与归档

```text
out/{sku}/{scene}/{ratio}/v{n}.jpg
```

sku 用标签表里的 sku，不用颜色拼。scene 用主图、详情两个值。

同一 SKU 重跑时版本加一，不覆盖。覆盖之后无法对比「改之前长什么样」。

![文件命名四段与检索路径](sku-batch-image-orchestration-3-original.jpg)

示意图：商品、场景、比例、版本，四段决定能不能按名找到

### 一个真实的失败案例

某次跑五百个 SKU，失败一百二十个，错误都是「参数非法」。

查下来是标签表里有一列「材质或版型」混填：一半写材质，一半写版型。

提交前没有校验这一列的取值范围，导致一半任务的标签格式不对。

后来加了三条校验：字段非空、取值在词表内、标签长度不超过上限。同一批任务再跑，失败降到个位数。

这件事说明：批量任务的成败，八成在「提交前」。

### 三个实践细节

细节一：基准图只传一次。 一个款的参考图对所有 SKU 相同，缓存起来复用，减少上传。

细节二：颜色用统一叫法。 标签表里「黑」和「黑色」会变成两组，出图会串。

细节三：先跑一个 SKU 验证。 参数对不对，一个 SKU 就能看出来。跑二十个再发现问题，等于把错误放大了二十倍。

### 失败的两类原因

参数类：标签格式错、比例不在枚举内、参考图缺失。这类在提交前就能拦。

内容类：颜色与描述不符、主体漂移。这类要抽检才能发现。

抽检按百分之十，重点看深浅色交替的组——这类最容易串色。

### 和平台能力的对应

SKU 批量图在 Flux Art 里的字段结构与上面的模板基本一致：参考图给一到五张、标签按颜色尺码材质的顺序排、比例可选多种、清晰度分三档、补充要求控制在一千字以内。

这种一致性让「界面调通再上脚本」可行。它是多模型 AI 视觉创作与生产平台，同一批任务可以换模型重跑做对比，对账数据能直接看出哪个模型在深色上更稳。

### 一个可选的优化：预检

正式提交前，先跑一次「干跑」：只做参数校验，不提交。

```bash
python -m sku.run --dry-run --items data/sku.csv
```

干跑输出三张清单：可提交、参数错误、参考图缺失。三张清单过一遍，再正式跑。

这一步花两分钟，能省下几十分钟的重跑。

### 一个关于断点的补充

断点续跑有个前提：状态要落盘，不能只存内存。

状态存内存的写法很常见，跑一次没问题，一旦进程崩了或者机器重启，所有进度清零，重跑一遍。

落盘的方式有两种：写文件、写库。写文件简单，适合单机；写库适合多机，但要处理并发写。

选哪种取决于规模。一百个任务以内，写文件足够；上千个任务、多台机器，就必须写库。

### 一个关于并发的经验值

并发数该设多少，没有通用答案，但有一个找法。

先从一个保守值开始，比如四。跑一百个任务，记录总耗时和失败率。然后把并发加到八，再跑一百个，对比两组数据。

如果总耗时降了一半、失败率没变，说明还能往上加。如果耗时没降、失败率上去了，说明已经到上限，回到上一档。

多数接口的拐点出现在「并发数等于服务端允许的并发窗口」这个位置。超过之后，多出来的任务不会更快，只会在队列里等着，还占着本地的线程。

这个找法比看文档快，因为文档写的往往是理论值，实际拐点受网络和当前负载影响。

### 一个关于重试的细节

重试策略比并发更容易写错，单独说一段。

三个参数决定重试的行为：重试上限、退避曲线、可重试的错误类型。

重试上限不要设成「三次」。三次是拍脑袋的数，正确的做法是按错误类型分：网络类的错误重试三次合理，服务异常类的一次就够，参数类的一次都不该有。

退避曲线要带抖动。固定间隔的重试会让所有失败任务在同一秒重新打出去，把刚恢复的服务再压垮一次。加一个随机抖动，请求就散开了。

可重试的错误类型要显式列出，不要用「除已知错误外都重试」这种写法。后者会把参数错误也重试一遍，跑三次错三次。

```python
RETRY = {
    "network":   (3, "exp_jitter"),
    "service":   (1, "fixed"),
    "parameter": (0, None),
    "content":   (0, None),
}
```

这张表放在配置里，不写在代码里。原因是错误类型会随接口变化，写在代码里意味着每次都要改代码、发版。

### 一个关于日志的建议

批量任务出问题，八成靠日志定位。日志写什么，值得单独说。

一条日志至少五段：时间、SKU、动作、参数指纹、结果。五段里，参数指纹最容易被省略，也最有用——它把「这次提交的参数」压缩成一个短字符串，比对两次提交是否一致时不用逐字段看。

指纹的算法不必复杂，把关键字段按固定顺序拼起来取哈希就够。关键是「固定顺序」，顺序变了指纹就变，比对就失效。

日志的另一个建议是「一行一条」。不要把一个任务的多条信息写成一段，那样既不好读，也不好用脚本处理。

### 许可

示例代码可自由取用。

---

## FAQ

**Q：一个 SKU 怎么做主图和详情图？** 把它们作为两个图种分别编排，保存各自的产物及版本，不把两个规格塞进同一个网页 SKU 标签。

**Q：断点恢复时，已经提交的任务要重新创建吗？** 已知任务 ID 就先查询。创建请求超时时，按接口说明复用原幂等键，不把等待超时当成任务创建失败。

**Q：示例并发设置是 Flux Art 的限制吗？** 不是。示例值供自己的任务编排参考；网页以当前可用并发为准，API 返回限流时按接口说明处理。

## EN Summary

This example organizes SKU main and detail images from a label sheet through parameter rendering, controlled submission, recovery, reconciliation, and versioned filenames. Its code is an orchestration sketch; use the current API contract when integrating it.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
