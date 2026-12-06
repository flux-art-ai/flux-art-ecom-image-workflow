# Structuring and Reusing an Ecommerce Prompt Template Library | Flux Art

Move ecommerce image prompts out of chat and into versioned files so a team can reuse descriptions by category and image type, review examples, and roll back changes. This article uses the [Flux Art ecommerce workspace](https://flux-art.cn/en/ai-ecommerce) as an application; the template store, renderer, and statistics are maintained by the team.

[中文原文](ecommerce-prompt-template-structure-and-use.md) · [Repository prompt index](../prompts/README.md)

### Before Using the Examples

- **Match the placeholder syntax.** [Python's documentation](https://docs.python.org/3/library/string.html#template-strings) defines `string.Template` placeholders as `$name` or `${name}`. It does not replace the original YAML's `{name}`. Either add the dollar prefix and validate the required values or choose a renderer that matches the brace syntax. The sample lists five values including `pose`. Check for unresolved variables before submission.

- **Treat template keys as project data.** `subject`, `env`, `keep`, `avoid`, and `stats` are project fields. Adapt the prompt to the browser tool or to the [current OpenAPI reference](https://flux-art.net/en/openapi/reference); a web tool does not necessarily have a matching API endpoint.

- **Treat the figures as observations.** The suggested length, library size, revision figures, and descriptions of output quality come from the author's maintenance experience. They are not universal model limits, independent benchmarks, or guaranteed outcomes. Negative instructions are still instructions, not guarantees; review garments, branding, and human details in the outputs.

---

## An Ecommerce Prompt Template Library: Structure, Naming, and Reuse

Prompts should not live in chat history.

This repository turns common ecommerce image prompts into versioned templates. Organise them by category, image type, and scene. Each template has a consistent structure, so it can be rendered, compared, and rolled back.

### Why Use Templates?

Three problems motivate the design:

- Two people write different prompts for the same product and get different images.

- After changing a template, you do not know which products it affects.

- If something breaks, you cannot return to the previous version.

Templates address all three: consistency, traceability, and rollback.

![Three template goals: consistent descriptions, traceable product impact, and rollback](ecommerce-prompt-template-structure-and-use-original.jpg)

Diagram: consistency, traceability, and rollback each address a different problem.

### Three Levels of Organisation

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

Under each category, split files by image type, not scene. The image type determines the parameters; the scene is one variable within it.

![Category picks lighting and material vocabulary; image type sets parameters; scene is an in-template variable](ecommerce-prompt-template-structure-and-use-2-original.jpg)

Diagram: image types are files within a category, while scene remains a variable inside the template.

### How a Template Is Structured

The four blocks do four different jobs:

```yaml
id: apparel/wearing
version: 3
subject: "{material}的{garment}，{fit}版型，{angle}"
env: "浅灰背景，左前方柔光，模特{pose}，全身入画"
keep: "保留服装的版型、颜色、面料纹理与走线"
avoid: "不出现文字、水印、其他品牌标识；不改变手指数量"
```

Here is how the four blocks divide the work:

- `subject` describes what the product should look like.

- `env` describes where it is and how it is lit.

- `keep` says what must not change.

- `avoid` says what must not appear.

If you mix the four, a change in one block will affect the others. That is the most common maintenance problem.

### Rendering

```python
from string import Template
def render(tpl, item):
    parts = [tpl["subject"], tpl["env"], tpl["keep"], tpl["avoid"]]
    return "。".join(Template(p).safe_substitute(**item) for p in parts) + "。"
```

Use `safe_substitute` instead of `format` so that braces in a product name do not cause an exception.

The four short sentences may read a little stiffly, but clear structure matters more than elegant phrasing when the model extracts the details.

### A Complete Rendered Example

The original example uses a cashmere sweater and says to fill in four fields:

```yaml
material: 羊毛混纺
garment: 圆领针织衫
fit: 修身
angle: 正面微俯
pose: 自然站立
```

The rendered prompt reads:

> A fitted crew-neck knit top in a wool blend, seen from the front at a slightly downward angle. Light grey background, soft light from the front left, model standing naturally with their full body in the frame. Preserve the garment's cut, colour, fabric texture, and stitching. No text, watermarks, or other brand marks; do not change the number of fingers.

Four sentences, four roles: the first defines the subject, the second the setting, the third what to preserve, and the fourth what to avoid.

The benefit is that the parts can be edited separately. Change the second sentence to change the setting; change the first sentence and variable values to change the product. In a single 200-character description, small edits often mean rewriting the whole thing.

### Versioning and Change History

Each file carries a `version` and `changelog`:

```yaml
changelog:
  - v3: env 由「纯白」改为「浅灰」，修正深色服装边缘过曝
  - v2: keep 增加「走线」, 减少后背结构漂移
  - v1: 初版
```

A changelog helps with diagnosis. If a batch gets worse, first check whether its template version changed.

### Controlled Vocabulary

Instead of free text, fill template variables from a controlled vocabulary:

```yaml
material: [羊毛混纺, 纯棉, 真丝, 牛仔, 涤纶]
fit: [修身, 常规, 宽松, 直筒]
angle: [正面平视, 正面微俯, 侧面四分之三]
pose: [自然站立, 侧身站立, 坐姿, 走动中]
```

A vocabulary turns aesthetic choices into a defined set of options. A newcomer can use it to write consistent descriptions.

It also makes comparison possible. Once all products use the same options, three months of work can show which fits tend to cause problems; free-text labels make that harder.

### Comparing and Choosing Templates

You can run several templates on one product and compare the outputs:

```sh
python -m tpl.ab --sku A1025 --templates apparel/wearing:v2,apparel/wearing:v3
```

Store the images in separate directories by template version, mark one as the winner, and write the record back to the YAML `stats` field.

After three months, you can begin to see which templates are steadier in which categories.

### Controlling Length

A longer template is not necessarily better. Keep the four blocks together within 200 Chinese characters as an editorial rule of thumb.

Above that length, the model may latch on to one term and exaggerate it while overlooking other requirements. More words do not make the instruction more precise.

### Three Common Mistakes

- Mistake 1: hard-coding product information in a template. The template is the skeleton; the product is the data. Hard-code it and you cannot reuse the template.

- Mistake 2: using one template for every category. Apparel and consumer electronics need different lighting terms. Reuse without adjustment can look close while still getting the product wrong.

- Mistake 3: omitting `avoid`. Without negative instructions, text, watermarks, or extra fingers may appear.

The third mistake is the easiest to make because the `avoid` block is the least interesting to write. It is the block that explicitly addresses problems such as extra fingers.

### Mapping the Template to the Platform

The four template blocks can be mapped conceptually to Flux Art ecommerce inputs: `subject` relates to the product name, category, and references; `env` describes background and lighting in the extra instructions; `avoid` expresses exclusions.

That mapping makes it possible to design the wording once and adapt it for the interface and the API. Flux Art is a multi-model AI visual creation and production platform, so you can use the same prompt text to compare models; that is where the template's `stats` become useful.

### Contributing

Contribute a new template in three steps: describe the category and image type in an issue, open a PR with three example images, then update the changelog.

Examples are essential. Without them, other contributors cannot see what the template produces.

### A Maintenance Recommendation

A template library suffers most when nobody owns it.

Give it a maintainer. Once a month, review templates that have not been referenced for three months, remove unused ones, merge duplicates, and update the changelog.

The number of templates is not the asset. The templates people actually use are.

### A Minimal Working Version

You do not need the full structure to get started. Three files are enough.

Use `templates/apparel/white.yaml` for one white-background template, `vocab.yaml` for four vocabularies, and `render.py` for twenty lines of rendering code.

Together they come to under 100 lines and cover one task: white-background apparel images. Once that works, add files by image type; each addition handles a new job.

That sequence is more reliable than designing the whole architecture first. You only start to see the right structure when you add the third file.

If nobody on the team will maintain the library, it is better not to build one. An abandoned library creates the impression of a standard even after it has become outdated.

Before creating the library, ask who will update the next template. If there is no answer, settle ownership before discussing directories.

### A Naming Recommendation

Put the image type in the filename, not the version. Store the version in the file's `version` field.

That keeps references stable: `apparel/wearing` always identifies on-model apparel images, while each job chooses a version. Versions in filenames would force changes wherever the file is referenced.

Record the version in two places: the definition in the template and the record for the rendered output. When those two match, you have evidence for a rollback.

### How to Use the `stats` Field

Record comparison results in `stats`. Start with four fields: number of runs, number of usable outputs, average revisions, and last modified time.

Average revisions is more useful than the share of usable outputs, in the author's view. A template may look successful because people use it only with easy products; revision effort gives another view of how stable it is.

The author describes a three-month curve that fell from 2.4 revisions to 1.3 and then levelled off. Once it flattened, the author found it more useful to expand into new categories than to keep polishing the same template.

### The Size of a Real Library

One library after roughly six months had five category directories, three or four image-type files, and about 40 templates, of which 12 were in frequent use.

Of those 40, 15 had not been referenced in three months. They were not worthless; they were backups for unusual cases.

That is why the deletion rule became “unused for three months and has a replacement in the same category,” not just “unused for three months.” The team added this rule to its contribution guide to prevent anyone from deleting half the library at once.

### A Common Misuse

Once a template library exists, the most common mistake is treating a template as the one correct answer.

A template fixes how to say something, not what to say. Running templates A and B on the same product will result in different images; the template itself is a style choice.

Keep more than one template for the same image type and tag styles such as clean, warm, cool, or hard light. Choose the style before filling in the variables.

A library with a single template starts to feel like a compromise after two weeks, because every product is forced into one style.

### Licence

The template text may be used and modified freely.

---

## FAQ

**Q: Why are variables still visible in the rendered prompt?**

Check that the syntax matches the renderer and that all required values were supplied. `safe_substitute` may leave unresolved text in place; do not submit that result as-is.

**Q: Can I roll back by changing the version number alone?**

No. Recover the actual template, the vocabulary and values applied to the job, and its output record. Review a small sample before using the older version again.

**Q: What makes two template versions comparable?**

Keep the SKU, reference image, selected model, and output settings the same. Record both versions and review decisions so input differences do not get misattributed to the templates.

## EN Summary

A practical ecommerce prompt library separates product data from prompt structure, fixes template names, and records the version that produced each asset. Use small controlled comparisons, and keep the input history so you can recover the previous configuration.

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
