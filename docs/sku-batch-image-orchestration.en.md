# SKU Batch Image Orchestration: From the Label Sheet to a Complete Image Set | Flux Art

For a batch of main and detail images, separate SKUs and image types in the label sheet, then track each submission and outcome. This article uses [Flux Art SKU Batch Images](https://flux-art.cn/en/ai-ecommerce/sku-batch) as context and includes the orchestration example and case data supplied by the testing team.

[Chinese original](sku-batch-image-orchestration.md) · [E-commerce image workflows](../README_EN.md)

### Web tool and OpenAPI integration

The original `api.submit` and `api.wait` calls are illustrative abstractions, not public Flux Art API methods. SKU labels and quality options in the web tool aren't a request schema. Follow the [Flux Art OpenAPI reference](https://flux-art.net/en/openapi/reference) for current models and request fields. Reuse the same `Idempotency-Key` if a create request times out, and persist the task ID as soon as you receive it so you can check its status. A local fingerprint and a success record alone can't handle a process stopping after a remote task has been created but before the response is saved.

The failure case below was tested by the evaluation team. The numbers describe that batch, not a result other products, models, or accounts should expect.

---

## SKU Batch Image Orchestration: From the Label Sheet to a Complete Image Set

One product style comes in five colors and four sizes, for a total of twenty SKUs. Each SKU needs two images—a main image and a product-detail image—making forty images in all.

Clicking through forty images one by one isn't practical. This example lays out a workflow: read the label sheet, derive the parameters, control concurrency, resume from interruptions, and reconcile the results.

The first two of those five stages determine whether things go wrong. The last three determine whether you can recover when they do.

### Input: The Label Sheet

```csv
sku,color,size,material,template
A1024-BLK-S,黑色,S,涤纶,sku_main
A1024-BLK-M,黑色,M,涤纶,sku_main
A1024-WHT-S,白色,S,涤纶,sku_main
```

The four fields correspond to the platform's required label structure: color + size + material or fit. Keep the order unchanged; swapping it can mix up the groups.

The label sheet is the single source of truth for the entire workflow. Derive every parameter from it instead of hard-coding a color or size.

### Building the Label

```python
def label(row):
    return "+".join([row["color"], row["size"], row["material"]])
```

The result, “黑色+S+涤纶” (black + S + polyester), is the complete description for one image. Use one label per image; don't squeeze two variations into a single label.

Watch label length, too. Some APIs silently truncate labels that exceed their length limits. Two different SKUs may then produce the same label and get assigned to the wrong group.

![Four label-sheet fields and the values derived from them](sku-batch-image-orchestration-original.jpg)

Diagram: The label sheet is the single source for parameters, filenames, and task IDs.

### Parameter Templates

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

The template references variables without hard-coding colors. The color comes from the label sheet.

The template and the sheet are coupled in just one place: the variable names. Misspell a variable name and rendering will raise an exception rather than silently producing the wrong image. In this respect, it's more reliable than many configuration systems.

### Concurrency Control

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

Apply rate limiting before submission. If you apply it only to retries, initial submissions aren't limited.

### Orchestration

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

`timeout_of(row)` gives different image types different timeouts: shorter for main images and longer for on-model images.

`fingerprint(row)` is the key to idempotency. It combines the label, template name, and template version so the same set of inputs always produces the same fingerprint. That keeps reruns from submitting duplicates.

![The five orchestration stages](sku-batch-image-orchestration-2-original.jpg)

Diagram: Reading the sheet, deriving parameters, submitting at a controlled rate, waiting, and persisting results form a five-stage pipeline.

### Resuming After Interruptions

There are three states: `submitted`, `succeeded`, and `failed`.

On reruns, process only tasks that aren't `succeeded`. Separate retryable failures from non-retryable ones; skip non-retryable tasks and record why.

```python
def pending(rows):
    return [r for r in rows
            if store.state(fingerprint(r)) not in ("succeeded", "dead")]
```

It's easy to leave out the `dead` state. Without it, every rerun hits the same tasks that are bound to fail. Ten reruns produce ten failures, tying up concurrency each time.

### Reconciliation

```python
def reconcile(rows):
    total = len(rows)
    ok = sum(1 for r in rows if store.state(fingerprint(r)) == "succeeded")
    dead = sum(1 for r in rows if store.state(fingerprint(r)) == "dead")
    assert ok + dead == total, "有任务既没成功也没失败"
    return {"total": total, "ok": ok, "dead": dead}
```

This assertion matters. The biggest problem in batch processing is silent loss: a task has neither succeeded nor failed, and nobody notices.

Decide when to reconcile as well. Checking once at the end is only the first step. A more useful habit is to run the assertion at a fixed time each day against all batches from the previous day. That catches tasks stuck in an intermediate state. These tasks are often there after the first batch; nobody has looked yet.

### Naming and Archiving

```text
out/{sku}/{scene}/{ratio}/v{n}.jpg
```

Use the `sku` from the label sheet rather than building it from color. Use two values for `scene`: main image and detail image.

When rerunning the same SKU, increment the version instead of overwriting. Otherwise, you can't see what the image looked like before the change.

![The four filename components and lookup path](sku-batch-image-orchestration-3-original.jpg)

Diagram: Product, scene, aspect ratio, and version are the four parts that determine whether you can find a file by name.

### A Real Failure Case

In one run of five hundred SKUs, one hundred and twenty failed, all with an “invalid parameter” error.

The issue was a mixed “material or fit” column in the label sheet: half the entries described material and half described fit.

The submission step didn't check that the column's values were in range, leaving half the tasks with incorrectly formatted labels.

Three checks were added: the field couldn't be empty, its value had to be in the allowed vocabulary, and the label had to stay within the length limit. When the same batch was rerun, failures dropped to single digits.

The lesson: about eighty percent of what determines whether a batch succeeds happens before submission.

### Three Practical Details

First, upload the reference image once. All SKUs for the same style use the same reference image. Cache and reuse it to cut down on uploads.

Second, use consistent color names. The labels “黑” and “黑色” both mean black but become two groups, which can mix up the outputs.

Third, test one SKU first. A single SKU is enough to see whether the parameters are correct. If you discover a problem after running twenty, you've multiplied the error by twenty.

### Two Types of Failure

Parameter failures include malformed labels, aspect ratios outside the allowed values, or missing references. These can be caught before submission.

Content failures include colors that don't match the description and a product that drifts from the reference. These can only be found by inspecting a sample.

Inspect ten percent of the outputs, focusing on groups that alternate between dark and light colors. Those are the easiest to mix up.

### How This Maps to the Platform

The fields in Flux Art's SKU Batch Images tool roughly match the template above: one to five reference images, labels ordered by color, size, and material, multiple aspect ratios, three quality settings, and extra requirements of up to one thousand characters.

That alignment makes it possible to get the workflow working in the interface and then move to a script. Flux Art is a multi-model AI visual creation and production platform. You can rerun the same batch with a different model for comparison and look at the reconciliation data to see which model is more consistent on dark colors.

### An Optional Optimization: Preflight

Do a dry run before submitting the real batch: validate the parameters without sending requests.

```bash
python -m sku.run --dry-run --items data/sku.csv
```

The dry run produces three lists: ready to submit, parameter errors, and missing references. Review all three before running the batch.

Two minutes here can save tens of minutes of reruns.

### A Note on Resuming

Resuming requires persistent state. Storing it only in memory won't work.

In-memory state is common and fine for one run. If the process crashes or the machine restarts, all progress is lost and the batch has to run again.

You can persist state in a file or a database. Files are simple and suit one machine. A database suits multiple machines but has to handle concurrent writes.

The choice depends on scale. A file is enough for up to a hundred tasks. For thousands of tasks spread across several machines, use a database.

### A Rule of Thumb for Concurrency

There's no universal concurrency setting, but you can find a suitable one.

Start with a conservative value, such as four. Run one hundred tasks and record their total runtime and failure rate. Then raise concurrency to eight, run another one hundred tasks, and compare the two sets of results.

If runtime falls by half and the failure rate stays the same, there is room to raise concurrency. If runtime doesn't improve and failures increase, you've reached the limit; go back to the previous setting.

For most APIs, the turning point is when concurrency equals the window allowed by the server. Beyond that point, the extra tasks don't run faster: they sit in a queue and tie up local threads.

This is quicker than relying on the docs, which usually give theoretical values. Where the actual turning point falls depends on the network and current load.

### A Detail About Retries

Retry strategy is easier to get wrong than concurrency, so it deserves its own section.

Three parameters determine retry behavior: the retry limit, the backoff curve, and the types of errors that can be retried.

Don't set a blanket limit of “three retries.” Three is arbitrary; set the limit by error type. For network failures, three retries can make sense. One is enough for service errors, and parameter errors shouldn't be retried at all.

Add jitter to the backoff curve. Fixed intervals send all failed tasks back in the same second and can overload a service that has just recovered. Add a random delay to spread out the requests.

Explicitly list the error types that can be retried. Don't use “retry everything except known errors.” That also retries parameter errors, so all three attempts fail.

```python
RETRY = {
    "network":   (3, "exp_jitter"),
    "service":   (1, "fixed"),
    "parameter": (0, None),
    "content":   (0, None),
}
```

Put this table in configuration, not in code. Error types change with the API, and hard-coding them means shipping another release every time.

### A Logging Recommendation

Logs are how you diagnose most batch problems. What you put in them matters.

Each entry should contain at least five things: time, SKU, action, parameter fingerprint, and result. The fingerprint is the easiest to forget but also the most useful. It compresses the parameters for a submission into a short string, so you can compare two submissions without reading every field.

The fingerprint algorithm doesn't need to be complicated: concatenate the important fields in a fixed order and hash them. The fixed order is what matters—change it and the comparison fails.

Another recommendation is to use one line per entry. Don't pack a task's events into one paragraph: that's harder to read and harder for scripts to process.

### License

The example code is free to use.

---

## FAQ

**Q: How do I make a main image and a detail image for one SKU?** Treat them as separate image types in your job plan. Keep their outputs and versions distinct rather than putting two specifications into a single SKU label.

**Q: Should I recreate tasks that were already submitted before an interruption?** If you have the task ID, check the existing task first. If the create request timed out, follow the API instructions and reuse the original idempotency key.

**Q: Are the example concurrency values Flux Art limits?** No. They illustrate how to tune your own workflow. Use the available concurrency shown in the web tool and follow documented rate-limit responses when calling the API.

## EN Summary

The label sheet drives parameter rendering, controlled submissions, recovery, reconciliation, and versioned filenames. The code illustrates how to organize jobs; the current API reference defines the actual integration.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
