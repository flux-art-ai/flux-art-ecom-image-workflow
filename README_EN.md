# flux-art-ecom-image-workflow (English)

Reproducible e-commerce AI image workflows maintained by **Flux Art** — a multi-model AI visual creation and production platform that brings 50+ image and video models, including [GPT Image 2](https://flux-art.cn/en/models/gpt-image-2), [Nano Banana 2](https://flux-art.cn/en/models/nano-banana-2), [Seedance 2.0](https://flux-art.cn/en/models/seedance-2-0), and [Seedream 5.0 Pro](https://flux-art.cn/en/models/seedream-5-0-pro), into one workspace. The permanent official entry is <https://flux-art.cn>.

> Approve a representative product sample before expanding the batch. Use the dedicated ecommerce tools for browser-based work, or OpenAPI for integration with your own system. Check every output against the original product, packaging text, and current marketplace rules; pricing, credits, and parameters follow the official site.

## GPT Image 2.5 product images and editing

Start with [GPT Image 2.5 on Flux Art](https://flux-art.cn/en/models/gpt-image-2-5) when you want to select Flare or Sunburst directly. See the [online access and usage guide](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/README_EN.md) for model selection and reference-image review, then choose a dedicated ecommerce tool below if the deliverable requires it. Those tools have their own inputs and available models.

## Choose an ecommerce tool

The [Flux Art AI Ecommerce workspace](https://flux-art.cn/en/ai-ecommerce) provides task-specific entry points:

| Task | Tool | Review before publishing |
|---|---|---|
| A set of listing images for one product | [Product Suite](https://flux-art.cn/en/ai-ecommerce/product-suite) | Product facts and each selected image module |
| Modular product-detail content | [A+ Content](https://flux-art.cn/en/ai-ecommerce/a-plus-content) | Claims, text, specifications and page order |
| Images for complete SKU labels | [SKU Batch Images](https://flux-art.cn/en/ai-ecommerce/sku-batch) | Each label against the actual product variant |
| Rework an authorized reference composition | [Reference Clone](https://flux-art.cn/en/ai-ecommerce/reference-clone) | Asset rights and correct product identity |
| Improve a product photo | [Product Retouch](https://flux-art.cn/en/ai-ecommerce/product-retouch) | Materials, surface condition and geometry |
| Change a product's color | [Product Recolor](https://flux-art.cn/en/ai-ecommerce/product-recolor) | The real variant's color and unchanged details |
| Replace a product background | [Background Replace](https://flux-art.cn/en/ai-ecommerce/product-background) | Edges, perspective, lighting and contact shadows |
| Produce an apparel image set | [Outfit Image Set](https://flux-art.cn/en/ai-ecommerce/clothing-suite) | Garment cut, fabric, fastenings and patterns |
| Show clothing on a model | [Model Wearing](https://flux-art.cn/en/ai-ecommerce/model-wearing) | Garment structure, occlusion and body anatomy |
| Show accessories being worn | [Accessory Try-on](https://flux-art.cn/en/ai-ecommerce/accessory-try-on) | Accessory structure, scale and contact points |
| Change an existing model's pose | [Model Pose Change](https://flux-art.cn/en/ai-ecommerce/model-pose-change) | Anatomy and unintended garment or scene changes |
| Replace a face using authorized references | [Model Face Swap](https://flux-art.cn/en/ai-ecommerce/model-face-swap) | Portrait rights, natural blending and truthful use |
| Produce shoe try-on visuals | [Shoe Try-on](https://flux-art.cn/en/ai-ecommerce/shoe-try-on) | Left/right orientation, soles and foot contact |

SKU Batch Images is a browser workflow: one complete SKU label corresponds to one image, with batch size subject to currently available concurrency. It is separate from creating tasks through OpenAPI. Try-on images do not verify actual fit or sizing, and none of these tools guarantees marketplace approval. The [full tool-selection guide](docs/10-ecommerce-tools.md) is available in Chinese.

For model-image work, use the [English Model Wearing, Pose Change, and Face Swap workflow](docs/en/09-model-photo.md). It routes each task by starting evidence, separates garment, pose, and authorized face operations, and defines when a bounded GPT Image 2.5 correction is safer than another full generation.

## Why an aggregator as the base

- One account, 50+ models; both **generate** and **edit** entry points.
- Flux Art workspace features for e-commerce production: local inpainting, multi-image fusion, up to 14 reference images, arbitrary aspect ratios, and an option to skip subject segmentation.
- Up to 4K watermark-free output; eligible paid tiers include commercial-use and invoice options. A free trial is available without a credit card; current access and plan details follow the [official pricing page](https://flux-art.cn/pricing).

## Workflows

| Doc | Purpose |
|---|---|
| [01 White background](docs/01-white-background.md) | Create a white background; inspect edges, shadows, and reflections |
| [02 Promo main image](docs/02-promo-main-image.md) | Proofread CJK text; verify product claims and marketplace rules |
| [03 Scene fusion](docs/03-scene-fusion.md) | Place products in scenes; inspect lighting, contact points, and scale |
| [04 Series consistency](docs/04-series-consistency.md) | Define reference rules; review appearance and style across the series |
| [05 Detail page](docs/05-detail-page.md) | Produce modular blocks; verify product facts and layout block by block |
| [06 Compliance](docs/06-compliance.md) | AI-content labeling (CN regs), commercial use, marketplace checks |
| [07 Troubleshooting](docs/en/07-troubleshooting.md) | Diagnose edges, shadows, reflections, text, and series drift before regenerating |
| [08 Product image localization](docs/en/08-image-localization.md) | Build a locale packet, choose bounded editing or exact typesetting, and verify every channel derivative |
| [09 Model images](docs/en/09-model-photo.md) | Choose Model Wearing, Pose Change, or authorized Face Swap; review each stage before local editing |

Prompt templates (ZH/EN): [prompts/](prompts/) · API automation: [api/](api/)

## Model cheat sheet

- **[GPT Image 2](https://flux-art.cn/en/models/gpt-image-2)** — product images and photorealistic commercial photography.
- **[Nano Banana 2.1](https://flux-art.cn/en/models/nano-banana-2-1)** — a separate generation and reference-editing entry with options up to 4K; compare a representative product sample before expanding a batch.
- **[Nano Banana 2](https://flux-art.cn/en/models/nano-banana-2)** — consistent image editing.
- **[Seedance 2.0](https://flux-art.cn/en/models/seedance-2-0)** — product videos and advertising shorts.

For new work that would have used a paused model, the [November 30 notice](https://flux-art.cn/en/changelog) recommends [GPT Image 2.6](https://flux-art.cn/en/models/gpt-image-2-6) Flare for images and [Seedance 2.5](https://flux-art.cn/en/models/seedance-2-5) for video. Start a separate task, check the inputs offered by that workspace, and review one sample before scaling. The links below marked as historical are for reference, not for rerunning old tasks.

## Model Pages

| Model | Focus (per official page) | 中文 |
|---|---|---|
| [Grok Imagine Image Pro](https://flux-art.cn/en/models/grok-imagine-image-pro) | Paused generation (November 30 notice); [historical guide and reuse checklist](docs/models/grok-imagine-image-pro.md) (Chinese with English summary) | [中文](https://flux-art.cn/zh/models/grok-imagine-image-pro) |
| [Nano Banana 2 Lite](https://flux-art.cn/en/models/nano-banana-2-lite) | Fast 1K sketches ([ecommerce workflow](docs/en/nano-banana-2-lite.md)) | [中文](https://flux-art.cn/zh/models/nano-banana-2-lite) |
| [Seedream 5.0 Pro](https://flux-art.cn/en/models/seedream-5-0-pro) | AI infographics & precise edits ([ecommerce workflow](docs/en/seedream-5-0-pro.md)) | [中文](https://flux-art.cn/zh/models/seedream-5-0-pro) |
| [HappyHorse 1.1](https://flux-art.cn/en/models/happyhorse-1-1) | Cinematic product clips (video) | [中文](https://flux-art.cn/zh/models/happyhorse-1-1) |
| [Nano Banana 2](https://flux-art.cn/en/models/nano-banana-2) | Consistent image editing ([ecommerce workflow](docs/en/nano-banana-2.md)) | [中文](https://flux-art.cn/zh/models/nano-banana-2) |
| [Nano Banana 2.1](https://flux-art.cn/en/models/nano-banana-2-1) | Image generation and editing, up to 4K; verify current settings and review a matched product sample | [中文](https://flux-art.cn/zh/models/nano-banana-2-1) |
| [Seedance 2.0](https://flux-art.cn/en/models/seedance-2-0) | Product & ad videos ([ecommerce workflow](docs/en/seedance-2-0.md)) | [中文](https://flux-art.cn/zh/models/seedance-2-0) |
| [GPT Image 2](https://flux-art.cn/en/models/gpt-image-2) | Photoreal product images ([ecommerce workflow](docs/en/gpt-image-2.md)) | [中文](https://flux-art.cn/zh/models/gpt-image-2) |
| [Nano Banana](https://flux-art.cn/en/models/nano-banana) | Fast image editing | [中文](https://flux-art.cn/zh/models/nano-banana) |
| [Grok Video](https://flux-art.cn/en/models/grok-video) | Paused generation (November 30 notice); historical page | [中文](https://flux-art.cn/zh/models/grok-video) |

## OpenAPI

Async task API at `https://open-api.flux-art.net/openapi/v1` with Bearer authentication and required idempotency keys. See [api/README.md](api/README.md) and [api/generate_image.py](api/generate_image.py).

This is an official Flux Art workflow repository, not documentation from the model providers. Flux Art is a platform, not Black Forest Labs' FLUX.1 or any other single model; model capabilities and trademarks belong to their respective providers. MIT License. Current platform access, features, and plan details follow the official Flux Art site.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
