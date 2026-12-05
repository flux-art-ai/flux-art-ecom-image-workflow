# A Reference Pipeline for Batch Ecommerce Images | Flux Art

This [Flux Art](https://flux-art.cn) repository article illustrates how to turn a product CSV into generated assets and review records using SQLite and separate job stages. It is a portable design, not a complete runnable SDK or hosted batch service.

[中文原文](ecommerce-image-batch-pipeline-reference.md) · [Repository OpenAPI examples](../api/README.md)

### Before connecting Flux Art OpenAPI

- **Map fields and responses.** The [current API reference](https://flux-art.net/en/openapi/reference) documents one image per request (`count=1`). The sample `ratio`, `quality: mid`, and local file paths are project conventions, not universal API fields. Verify the target model's options. With reference images, `image_urls` must be HTTPS addresses the model can access and you have permission to share.

- **Make restarts safe.** The sample functions represent an adapter. Persist the request and `Idempotency-Key` before the first submission. Once you have a task ID, query that task rather than creating another. If a timeout or server error warrants retrying, keep the original key and request; respect `Retry-After` for rate limiting. Read successful results from the documented `output` field, not the sample adapter's `st["outputs"]`. The sample fingerprint includes only the number of references: include content hashes in role order and the actual generation parameters in an implementation.

- **Treat throughput as an account of one project.** The author reports the run sizes, timing and failures below; they are not independent Flux Art test results or capacity commitments. The suggested mapping to web tools does not establish matching OpenAPI endpoints. Keep human review before publishing images.

---

## An Ecommerce Batch Image Generation Pipeline: A Reusable Reference Implementation

This repository solves one problem: turning a product spreadsheet into a set of listing-ready images.

The input is a CSV; the output is a set of images organised into directories and a generation log. The intermediate steps—submitting, polling, downloading, validating, and archiving—are all designed to be resumable.

### Design Goals

There are four:

- Resumable. If a run stops halfway, restart it and pick up only the unfinished items.

- Traceable. For every image, find the source image, the model, and the parameters.

- Replaceable. The model and storage layers sit behind interfaces, so changing providers does not require rewriting the main workflow.

- Readable. Keep the code small enough to read in an afternoon.

Readability is the easiest of the four to sacrifice. It is tempting to add a cache, a queue, and a worker pool in the name of performance. The result grows from 800 lines to 3,000, and newcomers are afraid to touch it. This project deliberately does not optimise for throughput: the reported single-machine run produced 2,000 images in eight hours, enough for most stores in the author's assessment.

![Five stages: submit, queue, collect, validate, archive](ecommerce-image-batch-pipeline-reference-original.jpg)

Diagram: submitting is fast; collecting is slow. Separating the stages keeps either from blocking the other.

### Directory Structure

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

SQLite is enough for the state database; do not start by operating a separate service. For a single machine in this design, SQLite is faster to read and write and easier to debug than a remote database. Switch when you need concurrent processing across multiple machines, and change only the store layer.

### Input Format

```csv
sku,name,category,ref_front,ref_side,ref_detail,scenes
A1024,不锈钢真空保温杯,家居/厨具/杯壶,src/A1024_f.jpg,src/A1024_s.jpg,src/A1024_d.jpg,white;scene
A1025,羊毛混纺针织衫,服饰/女装/针织,src/A1025_f.jpg,src/A1025_s.jpg,src/A1025_b.jpg,white;wearing;detail
```

There are three conventions:

- Provide reference images in front, side, detail order. The first image sets the baseline for the product.

- Separate values in `scenes` with semicolons. Each value comes from `scenes.yaml`.

- Use the marketplace's category path for `category`, not a made-up classification.

The first convention matters most. If the order is wrong, the model can use a side view as the front and distort the structure. That may not raise an error; the result just looks a little off.

### Parameter Templates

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

Keep only shared constraints in the templates. The script fills in the product information. With one template per image type, edits stay in one place.

Why leave the product name out of the template? Product information is variable, while the template is constant. Mix them together and changing one product means editing the template, while editing one template affects all products. Both directions can cause errors.

### Main Workflow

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

Submitting and collecting are separate so the fast submission stage and the slow collection stage do not block each other.

The split has another benefit: the submit process can be interrupted at any point. On restart, idempotency keys let it skip work already submitted instead of submitting it twice.

### Collection and Validation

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

`valid()` checks three things: the file decodes, its aspect ratio matches, and the file is not empty.

If validation fails, check the parameters before generating again. Ten identical attempts will not fix this type of failure.

Of these checks, aspect ratio is the easiest to miss. Some services may crop the result slightly. A difference of a few pixels can be hard to see, but a layout may stretch the image to fit.

### Calculating the Idempotency Key

```python
def fingerprint(item, scene):
    raw = "|".join([item["sku"], scene, item["model"],
                    item["n_refs"], item["ratio"], item["prompt_hash"]])
    return hashlib.sha256(raw.encode()).hexdigest()
```

Use a content hash for each reference image, not its path. Paths can change without the content changing.

The fields in the key define what counts as the same task. Leave one out and a parameter change might not trigger a new result. Add an unnecessary one and a restart might submit duplicate work. The six fields shown are a trade-off: product, image type, model, reference count, aspect ratio, and prompt content.

### Failure Handling

Handle the four categories differently:

- Network errors: retry three times with exponential backoff and jitter.

- Parameter errors: do not retry. Mark the record for investigation.

- Content errors: do not retry. Flag the product for manual review.

- Service errors: retry once. If it still fails, log it in the state table.

```python
RETRY = {"network": 3, "service": 1, "param": 0, "content": 0}
```

![Retry categories: network three times, service once, parameter and content zero times](ecommerce-image-batch-pipeline-reference-2-original.jpg)

Diagram: retries do not fix parameter or content errors; they only consume capacity.

These are the four most valuable lines in the project. With the wrong policy, a 10,000-image run can send hundreds of pointless requests.

### Archive Rules

```text
out/{sku}/{scene}/{ratio}/v{n}.jpg
out/{sku}/_meta.json
```

Get the version from the state database by adding one to the current maximum. Use that sequence rather than timestamps, which the author found hard to read or sort in this layout.

`_meta.json` records five things: generation time, model, parameter fingerprint, reference-image hash, and review status.

Review status was added later. A generated image is not necessarily usable: someone has to check it. Record whether it passed in the metadata so a restart knows whether to overwrite it.

### Running It with One Command

```sh
python -m pipeline.run --items data/items.csv --scenes white,scene --workers 8
```

`--workers` controls concurrent submissions, not concurrent generation tasks. Server-side queueing determines generation concurrency.

The distinction matters. Set workers to 32 and submission speeds up, but the jobs are still queued. Queue time and polling frequency, not submission concurrency, determine the overall duration.

## FAQ

### Common Questions

**Q: Why not download with multiple threads?**

Downloading is I/O-bound, but object storage has limits on concurrent writes. Adding threads without accounting for those limits can cause writes to fail.

**Q: Can the state database be switched to Postgres?**

Yes. Swap out the store layer. SQLite is lighter for one machine.

**Q: How do I switch models?**

Update the mapping in `models.yaml`; the main flow does not change. Model parameter limits vary, so validate them before submission.

**Q: Does this support multiple stores?**

Yes. Add a store field to the items and another level to the archive path.

**Q: What if a marketplace changes its rules?**

Put the rules in configuration rather than code. Keep allowed aspect ratios, pixel limits, and file size limits in `conf`. When rules change, update the configuration instead of rewriting the workflow.

### Mapping Image Types to Platform Features

The image categories in this project (white / scene / detail / wearing / shoe) were inspired by the Flux Art AI Ecommerce workspace: Product Suite for white and scene, Product Retouch for detail, and the six apparel options for wearing and shoe.

Flux Art is a multi-model AI visual creation and production platform. The model name is passed as a parameter; the ability to change the model in configuration is what makes the replaceable-model design practical.

### A Deployment Recommendation

Get it working on one machine before considering containers.

A single machine lets you see what is happening: logs, the state database, and the output directory are all right there. That makes issues easier to locate.

Once the workflow is stable and volume increases, split submit and collect into distinct services. Splitting too early makes debugging twice as troublesome.

### Licence

You are free to use the example code. Consult the relevant platform documentation for endpoint paths and parameters.

### A Production Batch from the Author's Records

The author used the pipeline for one home textiles batch: 46 SKUs, each with five images (white background, scene, detail, specifications, and packaging), for a total of 230 images.

Submission took 11 minutes, primarily to read images and compute fingerprints. Generation took 40 minutes, with most of the delay coming from server-side queueing. Collection and validation took six minutes. Two images failed the aspect-ratio check by a few pixels and passed after a rerun.

The batch needed two manual interventions: one when the front and side references for a product were reversed, and another when review caught three images with text.

Those two interventions show what the pipeline can and cannot replace. It can take over repetitive operations; it cannot tell whether your inputs are right. When inputs are wrong, running faster just produces more wrong results.

Before going live, run ten SKUs to verify the input format, reference order, and template settings. Then scale up.

### A Few More Questions

Why not call the SDK directly? You can, but this pipeline is about batch work: resuming, deduplication, failure classification, and archive naming. An SDK handles individual calls; you still have to write the batch logic.

Do I need a message queue? Not on one machine. A SQLite state table plus a polling loop is a minimal queue. Consider a dedicated queue when you need multiple workers across machines and the workload reaches tens of thousands of tasks.

Where should images go? Write to both a local directory and object storage. Keep the local copy for inspection and the object-storage copy for publication. With just one copy, you either cannot find it when publishing or fill up the local disk.

How do I roll out a new template? Run it on three SKUs and have someone review the outputs before expanding. Put this process in the README where people will see it. A pilot also prevents the old and new template outputs from mixing and overwriting one another. Give pilot outputs a separate directory prefix instead of trying to sort them out later.

## EN Summary

Keep batch work resumable: fingerprint the real inputs, persist task IDs before polling, and separate technical validation from human review. Confirm the current API contract before using the sample structure with Flux Art.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
