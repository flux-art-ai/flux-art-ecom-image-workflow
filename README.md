# flux-art-ecom-image-workflow

> **官网 Official Site: [Flux Art](https://flux-art.cn)** | 博客: [Flux Art 官方博客](https://flux-art.net/blog/zh/)。Flux Art 的固定官方访问入口是 flux-art.cn。

电商 AI 出图工作流(白底图 / 主图 / 场景图 / 系列款 / 详情页)——基于多模型 AI 视觉创作与生产平台 [Flux Art](https://flux-art.cn)的可复制流程、提示词模板与 OpenAPI 自动化示例。本仓库由 Flux Art 维护，帮助你按交付物选择模型、准备商品资料，并在发布前逐张验收。

**English**: E-commerce AI image workflows (white-background, main image with CJK text, scene fusion, series consistency, detail pages) built on the Flux Art multi-model platform. See [README_EN.md](README_EN.md).

模型与官方品牌入口从 `flux-art.cn` 开始；如果入口跳转到 `flux-art.net`，地址栏主机变化属于当前站点路由。官方博客教程使用 `.net` 页面链接，OpenAPI 示例则使用 `open-api.flux-art.net`。按本文链接进入对应页面即可，不要把网页工作台地址当作 API 主机。

> 先用代表商品完成定样：网页任务可进入 AI 电商专用工具，需要接入自研系统时再使用 OpenAPI。生成结果仍需逐张核对商品结构、包装文字与目标平台规则。价格、积分与参数枚举以官网当前为准。

## GPT Image 2.5 商品图与改图

需要直接选择 Flare 或 Sunburst 时，可进入 [GPT Image 2.5 在线工作台](https://flux-art.cn/zh/models/gpt-image-2-5)。先按[使用渠道与新手指南](https://github.com/flux-art-ai/gpt-image-2.5)完成代表图片，再读[商品图与套图衔接](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/ecommerce-workflow.md)，决定是否转入下方电商工具；专用工具不等于全部使用 GPT Image 2.5。

## 按任务进入 AI 电商工具

[Flux Art AI 电商专区](https://flux-art.cn/zh/ai-ecommerce)包含以下工具。先选择要交付的图片类型，再准备对应素材；网页工具与下面的模型工作流是两种不同的创作路径。

| 任务组 | 官方工具入口 | 本仓操作与检查 |
|---|---|---|
| 上架内容 | [商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite) · [A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content) · [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch) | [工具选择指南](docs/10-ecommerce-tools.md)、[系列款](docs/04-series-consistency.md)、[详情页](docs/05-detail-page.md) |
| 商品图处理 | [爆款图片复刻](https://flux-art.cn/zh/ai-ecommerce/reference-clone) · [产品精修](https://flux-art.cn/zh/ai-ecommerce/product-retouch) · [产品换色](https://flux-art.cn/zh/ai-ecommerce/product-recolor) · [一键换背景](https://flux-art.cn/zh/ai-ecommerce/product-background) | [白底图](docs/01-white-background.md)、[促销主图](docs/02-promo-main-image.md)、[场景融合](docs/03-scene-fusion.md) |
| 成片品牌标记 | [批量加水印](https://flux-art.cn/zh/ai-tools/batch-watermark) | [工具选择指南](docs/10-ecommerce-tools.md)：区分生成前的模型任务与生成后的批量标记 |
| 服饰与穿戴 | [服装组图](https://flux-art.cn/zh/ai-ecommerce/clothing-suite) · [模特穿戴](https://flux-art.cn/zh/ai-ecommerce/model-wearing) · [AI 万戴](https://flux-art.cn/zh/ai-ecommerce/accessory-try-on) · [模特一键换姿势](https://flux-art.cn/zh/ai-ecommerce/model-pose-change) · [AI 模特换脸](https://flux-art.cn/zh/ai-ecommerce/model-face-swap) · [AI 试鞋](https://flux-art.cn/zh/ai-ecommerce/shoe-try-on) | [模特图与场景合成](docs/09-model-photo.md) |

SKU 批量图已有网页入口，不需要先写代码才能开始；它的标签数量以当前可用并发为准。网页工具的字段不直接等于 OpenAPI 参数，使用 API 前仍应核对其独立文档。

## 为什么用聚合平台做基座

- 在同一工作台使用 50+ 图像/视频模型（[GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)、[GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)、[Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)、[Seedance 2.0](https://flux-art.cn/zh/models/seedance-2-0)、[Seedream 5.0 Pro](https://flux-art.cn/zh/models/seedream-5-0-pro) 等），按商品图、编辑或视频任务切换模型；具体参数依所选模型而定。
- 图片生成 / 图片编辑双入口,覆盖"从无到有"与"在图上改"两类任务;局部重绘、多图融合、最多 14 张参考图、任意比例、主体分割跳过等能力对电商图型刚好成套。
- 最高支持 4K 输出;符合条件的付费档可无水印输出、商用并提供发票。新用户可免费试用,无需绑定信用卡;具体权益以官网当前说明为准。

## 工作流索引

| # | 文档 | 解决什么 |
|---|---|---|
| 01 | [白底图工作流](docs/01-white-background.md) | 纯白底制作,边缘、阴影与反光验收 |
| 02 | [带中文文案的促销主图](docs/02-promo-main-image.md) | 短文案逐字校对,商品事实与平台规则核验 |
| 03 | [场景图·多图融合](docs/03-scene-fusion.md) | 白底图放入目标场景,光线、接触面与比例验收 |
| 04 | [系列款一致性](docs/04-series-consistency.md) | 整理系列规则与参考图,逐张验收外观和风格 |
| 05 | [详情页长图](docs/05-detail-page.md) | 模块化制作,商品事实与版式逐块验收 |
| 06 | [合规清单](docs/06-compliance.md) | AI 标识 / 商用 / 平台自查 |
| 07 | [AI 商品图排错流程](docs/07-troubleshooting.md) | 边缘 / 阴影 / 反光 / 文字 / 一致性诊断与停止条件 |
| 08 | [图片翻译与出海多语言套图](docs/08-image-translation.md) | 术语对照 / 不可翻译项 / 版式溢出 / 多语言验收 |
| 09 | [AI 模特图与场景合成](docs/09-model-photo.md) | 模特素材 / 服装参考 / 多图融合 / 上身与场景验收 |
| 10 | [AI 电商工具选择与交付检查](docs/10-ecommerce-tools.md) | 14 个工具 / 输入区别 / SKU 网页批量 / 批量水印 / 返修路径 |
| 11 | [电商出图积分预检](docs/11-credit-preflight.md) | 按本次任务核对实时费用预览、Auto quality 预留与完成后积分变化 |
| 12 | [商品图圈选编辑与局部返修](docs/12-fine-edit-annotations.md) | 用标注说明修改范围，再复核边界、商品事实和未改区域 |
| 13 | [Seedance 2.5 商品短视频工作流](docs/models/seedance-2-5.md) | 按商品基准图、单一镜头任务和成片验收组织视频生成 |
| 14 | [GPT Image 2.6 GIF 与 SVG 制作和验收](docs/models/gpt-image-2-6-gif-svg.md) | 区分文字生成与参考图编辑，按格式限制选择动图或矢量图任务 |
| 15 | [Etsy 商品图片与 AI 辅助编辑检查](docs/15-etsy-listing-image-review.md) | 区分未编辑实物照片与准确呈现商品的辅助图，按 Etsy 现行要求复核 |
| 16 | [spec-check 商品图规格校验（中文）](docs/spec-check.md) · [English](docs/spec-check.en.md) | 用规则表和 CLI 做本地上传预检，区分硬错误与人工复核 |
| 17 | [电商图片命名与目录规范](docs/image-naming-and-directory.md) · [English](docs/image-naming-and-directory.en.md) | 按货号、图位与版本检索，分开存原片、初稿和定稿 |
| 18 | [商品参考图上传卡住怎么办？](docs/product-reference-upload-stuck.md) | 分开查文件上传、预览和生成任务，只恢复受影响的 SKU |
| 19 | [MiniMax H3 和 Magi-2 怎么选？](docs/minimax-h3-vs-magi-2-product-video.md) | 按商品图和运镜参考视频分流，逐镜核对商品和动作 |
| 20 | [电商图片批量生成流水线](docs/ecommerce-image-batch-pipeline-reference.md) · [English](docs/ecommerce-image-batch-pipeline-reference.en.md) | CSV 输入、任务续跑、结果校验和版本归档 |
| 21 | [商品图横竖版怎么交付？](docs/product-image-responsive-handoff.md) | 绑定桌面和手机版位，核对实际加载文件与页面裁切 |
| 22 | [Nano Banana 2.1 参考图颜色不一致怎么办？](docs/nano-banana-2-1-reference-color-conflict.md) | 确认同 SKU 颜色基准，再分别使用细节、场景参考和单图对照 |
| 23 | [A+ 详情页商品对比图怎么做？](docs/a-plus-product-comparison.md) | 同系列多型号分栏，按数据选择原生对比表或图片，并检查手机端 |
| 24 | [HappyWan 商品视频时长怎么选？](docs/models/happywan-product-video-duration.md) | 按买家要看清的动作定时长，区分连续镜头和可拆镜头 |
| 25 | [Nano Banana 3 商品图拆层怎么交付？](docs/nano-banana-3-product-layers.md) | 区分透明 PNG、独立素材和可编辑源稿，到接收方工具验收 |
| 26 | [GPT Image 2 商品前后对比图怎么做？](docs/gpt-image-2-product-before-after.md) | 用同一商品的两张实拍证明差异，按统一机位、尺度和移动端版位验收 |
| 27 | [Nano Banana 3 8K 商品图怎么选？](docs/nano-banana-3-8k-product-images.md) | 先用低分辨率定构图；按交付宽高、裁切范围和商品实拍决定是否升档 |
| 28 | [Seedance 2.5 Flash 商品运镜](docs/models/seedance-2-5-flash-product-camera.md) | 先用文字说明方向；需要复用片段节奏时再加参考视频 |
| 29 | [Nano Banana 2.1 参考图上传后旋转怎么办？](docs/nano-banana-2-1-reference-orientation.md) | 区分手机照片方向、上传预览、下载成品和店铺版位 |
| 30 | [GPT Image 2 商品图接口数量不对怎么办？](docs/gpt-image-2-product-port-count.md) | 从同 SKU 实拍判断是版位遮挡、错用参考还是生成稿增减接口 |
| 31 | [Nano Banana 2.1 商品图液位变了怎么办？](docs/nano-banana-2-1-product-fill-level.md) | 区分瓶身反光、拍摄视差和生成改动；无法保留真实液面时改用实拍 |
| 32 | [SKU 批量图同色不同容量怎么做？](docs/sku-batch-same-color-capacity.md) | 共用布景和版式，分开做各款实拍、规格和店铺选项验收 |
| 33 | [GPT Image 2 商品细节图怎么做？](docs/gpt-image-2-product-detail-closeup.md) | 根据原片细节选择裁切、补拍或背景编辑，再核对详情页实显 |
| 34 | [Nano Banana 2.1 商品日夜场景图怎么做？](docs/nano-banana-2-1-product-day-night-scenes.md) | 共用同一实拍，日景和夜景分开编辑，逐张核对真实商品 |
| 35 | [Seedream 5.5 商品换背景怎么选参考图？](docs/models/seedream-5-5-product-background.md) | 先用单张商品实拍；需要复用布景才加图，排查道具或商品结构被带入 |
| 36 | [Seedance 2.6 和 2.6 Flash 怎么选？](docs/models/seedance-2-6-vs-flash-product-video.md) | 先定分辨率与参考素材；用同一对商品首尾帧核对中间动作 |
| 37 | [商品批量抠图怎么选主体？](docs/batch-product-cutout-subject-selection.md) | 区分自动识别、全局指定与单独指定；出错时只重做该图 |
| 38 | [商品图智能点选误选怎么修？](docs/product-smart-selection-spill.md) | 提交前纠正误选和漏选；被道具挡住的商品结构另找原片 |
| 39 | [商品图扩图：方图改横幅](docs/product-banner-outpaint.md) | 背景向一侧续画，先校验商品与接缝，再添加文案；原图裁掉的商品细节不靠扩图补齐 |
| 40 | [Muse Image 2.0 商品与灯光参考](docs/models/muse-image-2-0.md) | 先用同 SKU 实拍和文字做基线，按需加空景灯光参考，再核对材质与颜色 |
| 41 | [GPT Image 2 商品压印 Logo 怎么验收？](docs/gpt-image-2-embossed-logo.md) | 同 SKU 侧光近照确认凹凸，再区分可编辑背景与不可改画的工艺细节 |
| 42 | [A+ 详情页商品爆炸图怎么做？](docs/a-plus-product-exploded-view.md) | 用同款资料检验装配关系；只说明随箱内容时改用实拍配件图 |
| 43 | [Nano Banana 2.1 包包内衬图怎么做？](docs/nano-banana-2-1-bag-lining.md) | 同款开口照负责内袋位置，近照负责开合细节；不从画面估容量 |
| 44 | [GPT Image 2 包装开窗图怎么换背景？](docs/gpt-image-2-windowed-packaging.md) | 分清窗后是商品、内托还是透景；实拍不足时不重画窗内 |
| 45 | [Nano Banana 2.1 商品图摩尔纹怎么排查？](docs/nano-banana-2-1-product-photo-moire.md) | 比对原片、下载稿和缩略图；定位波纹后再决定补拍、回退或重做缩图 |

提示词模板(中英对照): [prompts/](prompts/) · OpenAPI 自动化: [api/](api/)

## 模型选型速查

| 任务 | 模型(网页端名称) | 依据 |
|---|---|---|
| 商品图生成、参考图修改与带文字的版式 | [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5) | 在工作台选择 Flare / Sunburst，先做一张代表图并核对商品与文字；再按[商品图与套图衔接指南](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/ecommerce-workflow.md)决定后续流程 |
| 品牌主视觉、海报概念与氛围探索 | [Midjourney V7 Imagine](https://flux-art.cn/zh/models/midjourney-v7-imagine) | 先比较构图、色调、光线与品牌氛围,再把通过的方向交给写实筛选和产品图定稿（[实操工作流](docs/models/midjourney-v7-imagine.md)） |
| 多张参考图分别控制商品、场景、风格与细节 | [Kling Image O1](https://flux-art.cn/zh/models/kling-image-o1) | 先给每张图指定唯一职责，再写保留项、变化范围和交付画幅；步骤见[多参考图工作流](docs/models/kling-image-o1.md) |
| 单张参考图编辑 | [Kling V3 Image](https://flux-art.cn/zh/models/kling-v3-image) | 用于一次单参考图编辑；核对商品身份、变更范围和当前输出设置 |
| 多张参考图角色分工、交付一张静态图 | [Kling V3 Omni Image](https://flux-art.cn/zh/models/kling-v3-omni-image) | 商品事实、环境和风格参考分别说明；当前 Flux Art 页面未开放 Image Series，步骤见[Omni 电商参考图工作流](docs/models/kling-v3-omni-image.md) |
| 快速写实产品方向筛选 | [Z-Image Turbo](https://flux-art.cn/zh/models/z-image-turbo) | 用快速写实图片草图判断构图、场景与光线,通过后再进入产品图定稿（[实操工作流](docs/models/z-image-turbo.md)） |
| 产品图、写实商业摄影 | [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2) | 适合先锁定商品事实,再制作白底图、场景图或主视觉 |
| 新的图片生成或参考图编辑候选 | [Nano Banana 2.1](https://flux-art.cn/zh/models/nano-banana-2-1) | 页面列出最高 4K；先用同一商品资料做代表样本，核对商品结构、文字与未修改区域 |
| 大幅商品静态图或细节裁切 | [Nano Banana 3](https://flux-art.cn/zh/models/nano-banana-3) · [EN](https://flux-art.cn/en/models/nano-banana-3) | 有 1K 至 8K 预设；以裁切后实际像素和实物核对决定用途 |
| 系列款一致性图片编辑 | [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2) | 用一致性编辑扩展同系列版本;需要组合素材时可使用 Flux Art 多图融合 |
| 暂停旧版后制作产品视频草稿 | [Seedance 2.5](https://flux-art.cn/zh/models/seedance-2-5) | 先用同一商品和一个关键镜头试做；参阅[产品视频工作流](docs/models/seedance-2-5.md)。Seedance 1.0 Pro Fast 已列入[暂停公告](https://flux-art.cn/zh/changelog)，原任务不能用该模型重跑 |
| 产品视频、广告短片 | [Seedance 2.0](https://flux-art.cn/zh/models/seedance-2-0) | 先确定单一卖点、镜头顺序与验收条件,再生成短片 |

## 快速开始(网页端)

1. 打开 [AI 电商专区](https://flux-art.cn/zh/ai-ecommerce)，按[工具选择指南](docs/10-ecommerce-tools.md)选任务，再按[积分预检清单](docs/11-credit-preflight.md)核对当前账户权益与费用预览。
2. 白底处理从[一键换背景](https://flux-art.cn/zh/ai-ecommerce/product-background)开始，并按 [docs/01](docs/01-white-background.md)核对商品；需要整套图片时进入[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)。
3. 需要场景版本时，按 [docs/03](docs/03-scene-fusion.md)检查光线与接触面；需要颜色、尺寸等 SKU 版本时使用[SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch)并逐张核对。
4. 上架前过一遍 [docs/06 合规清单](docs/06-compliance.md)。

## 资产库与电商素材交接

[Flux Art 资产库](https://flux-art.cn/zh/assets)可集中管理上传的图片、视频、音频与 AI 生成结果，并支持创作素材复用。把已验收图片交给后续工作流时，可按下列方式减少错用；SKU 清单与版本记录由团队自己的目录或表格维护：

1. 保留未经覆盖的原始商品图，并给副本标明完整 SKU 和图片用途。
2. 将生成候选与原图分开保存；在自己的记录中注明模型、Flare / Sunburst 等界面选项、修订号和验收状态。
3. 复用前重新核对素材授权、商品版本、包装文案和上线渠道；商品或包装变更后重新验收，不沿用旧结论。

资产库的集中管理和复用不等于平台已提供 SKU 自动匹配、审批权限或版本追踪。具体入口与动态功能以[官网更新日志](https://flux-art.net/zh/changelog)和工作台当前页面为准。

## 模型页面直达 / Model Pages

| 模型 | 定位(据官方页) | English |
|---|---|---|
| [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5) | 图片生成与参考图编辑（[使用渠道与新手步骤](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/getting-started.md) · [Flare / Sunburst 选择](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/flare-vs-sunburst.md)） | [EN](https://flux-art.cn/en/models/gpt-image-2-5) |
| [Midjourney V7 Imagine](https://flux-art.cn/zh/models/midjourney-v7-imagine) | 海报概念、品牌氛围与艺术方向探索（[实操工作流](docs/models/midjourney-v7-imagine.md)） | [EN](https://flux-art.cn/en/models/midjourney-v7-imagine) |
| [Z-Image Turbo](https://flux-art.cn/zh/models/z-image-turbo) | 快速写实图片草图（[实操工作流](docs/models/z-image-turbo.md)） | [EN](https://flux-art.cn/en/models/z-image-turbo) |
| [Grok Imagine Image Pro](https://flux-art.cn/zh/models/grok-imagine-image-pro) | 暂停生成；[历史工作流](docs/models/grok-imagine-image-pro.md)保留供查阅 | [EN](https://flux-art.cn/en/models/grok-imagine-image-pro) |
| [Nano Banana 2 Lite](https://flux-art.cn/zh/models/nano-banana-2-lite) | 快速 1K 草图 | [EN](https://flux-art.cn/en/models/nano-banana-2-lite) |
| [Seedream 5.0 Pro](https://flux-art.cn/zh/models/seedream-5-0-pro) | AI 信息图与精准改图 | [EN](https://flux-art.cn/en/models/seedream-5-0-pro) |
| [Seedream 5.5](https://flux-art.cn/zh/models/seedream-5-5) | 已有实拍用图片编辑，先验证商品，再按需加布景参考 | [EN](https://flux-art.cn/en/models/seedream-5-5) |
| [Muse Image 2.0](https://flux-art.cn/zh/models/muse-image-2-0) | 图片生成和参考图编辑；商品样貌和光线分别取证 | [EN](https://flux-art.cn/en/models/muse-image-2-0) |
| [HappyHorse 1.1](https://flux-art.cn/zh/models/happyhorse-1-1) | 电影感产品短片（[实操工作流](docs/models/happyhorse-1-1.md)） | [EN](https://flux-art.cn/en/models/happyhorse-1-1) |
| [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2) | 一致性图片编辑 | [EN](https://flux-art.cn/en/models/nano-banana-2) |
| [Nano Banana 2.1](https://flux-art.cn/zh/models/nano-banana-2-1) | 图片生成与编辑，最高 4K；检查当前页面设置与代表样本（[网页、API 与 MCP 入口辨析](https://github.com/flux-art-ai/flux-art/blob/main/articles/nano-banana-2-1-access-and-mcp.md)） | [EN](https://flux-art.cn/en/models/nano-banana-2-1) |
| [Kling Image O1](https://flux-art.cn/zh/models/kling-image-o1) | 多参考图生成与编辑，最多 10 张；按图分配主体、商品、场景或风格职责（[实操工作流](docs/models/kling-image-o1.md)） | [EN](https://flux-art.cn/en/models/kling-image-o1) |
| [Seedance 1.0 Pro Fast](https://flux-art.cn/zh/models/seedance-1-0-pro-fast) | 暂停生成；[历史工作流](docs/models/seedance-1-0-pro-fast.md)保留供查阅 | [EN](https://flux-art.cn/en/models/seedance-1-0-pro-fast) |
| [Seedance 2.0](https://flux-art.cn/zh/models/seedance-2-0) | 产品视频与广告短片 | [EN](https://flux-art.cn/en/models/seedance-2-0) |
| [Seedance 2.5](https://flux-art.cn/zh/models/seedance-2-5) | 商品图驱动的短视频、视频编辑与延长（[工作流](docs/models/seedance-2-5.md)） | [EN](https://flux-art.cn/en/models/seedance-2-5) |
| [Seedance 2.5 Flash](https://flux-art.cn/zh/models/seedance-2-5-flash) | 文字试镜和参考视频驱动的商品运镜（[素材职责与验收](docs/models/seedance-2-5-flash-product-camera.md)） | [EN](https://flux-art.cn/en/models/seedance-2-5-flash) |
| [Seedance 2.6](https://flux-art.cn/zh/models/seedance-2-6) · [2.6 Flash](https://flux-art.cn/zh/models/seedance-2-6-flash) | [商品短片选型](docs/models/seedance-2-6-vs-flash-product-video.md)：按交付分辨率和素材走对应入口 | [2.6 EN](https://flux-art.cn/en/models/seedance-2-6) · [Flash EN](https://flux-art.cn/en/models/seedance-2-6-flash) |
| [MiniMax H3](https://flux-art.cn/zh/models/minimax-h3) | 从商品参考图和文字动作描述起步 | [EN](https://flux-art.cn/en/models/minimax-h3) |
| [Magi-2](https://flux-art.cn/zh/models/magi-2) | 用获准的参考视频描述运镜方向或动作 | [EN](https://flux-art.cn/en/models/magi-2) |
| [HappyWan](https://flux-art.cn/zh/models/happywan) | 支持文字、图片、音频和视频参考；先验证商品动作，再按需求选择时长 | [EN](https://flux-art.cn/en/models/happywan) |
| [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2) | 产品图与写实商拍 | [EN](https://flux-art.cn/en/models/gpt-image-2) |
| [Nano Banana](https://flux-art.cn/zh/models/nano-banana) | 快速图片编辑 | [EN](https://flux-art.cn/en/models/nano-banana) |
| [Grok Video](https://flux-art.cn/zh/models/grok-video) | 暂停生成；保留历史专题 | [EN](https://flux-art.cn/en/models/grok-video) |

## 自动化(OpenAPI)

平台提供异步任务式 OpenAPI,接口基址为 `https://open-api.flux-art.net/openapi/v1`。鉴权、幂等键、任务状态与调用示例见 [api/README.md](api/README.md) 和 [api/generate_image.py](api/generate_image.py)；需要定时提交并恢复异步任务时,参考 [GitHub Actions 定时出图工作流](docs/github-actions-scheduled-image-generation.md)。

## 贡献与声明

欢迎 PR 补充品类模板与失败案例。本仓库是 Flux Art 官方维护的工作流文档，不代表各模型提供方；Flux Art 是平台，不是 Black Forest Labs 的 FLUX.1 或其他单一模型。模型能力与商标归相应提供方，平台功能、价格与参数以 Flux Art 官网当前说明为准。License: MIT。

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
