# 栏目、素材与内容发布

## 栏目

用 `categories_list`（`archive-category`）核对类型、父级和源语言路径。文章、产品、项目需要同站同类型的有效栏目，单页可独立发布。

`categories_create` 和 `categories_update` 需 `publish`，会影响公开页。用默认语言建栏目或修改共享字段。更新传 `categoryId` 和局部 `category`，父级须类型兼容且不形成循环。其他语言仅传 `languageCode` 和所改的 `name`、`translatedSlug`、`seoTitle`、`seoDescription`。首次补译同时提供名称和译文路径。

## 素材

需 `archive-attachment`。`assets_list` 默认查引用。查完整素材库用 `mode: "library"`，可按文件名、类型或 `includeIds` 定位。

1. 缺少素材时用 `assets_upload`（`write`）提交 `filename`、真实 `mimeType` 和 `sizeBytes`，可带 `usage` 和按语言组织的 `altText`。单文件最多 30 MiB。图片按主体或用途命名，如 `oak-table.webp`、`factory-hero.jpg`。优先用小写英文和连字符，主名控制在 20 个字符内，保留真实扩展名，避免相机编号、时间戳和 UUID。授权的 `filename` 与 multipart 的文件名必须完全一致，可在发送时指定文件名。只传文件名，CMS 按租户、站点和北京时间年月（YYMM，如 2612）自动分目录并加防重名后缀，始终使用返回的 URL。
2. 核实 `uploadUrl` 属于可信 CMS。在 `expiresAt` 前按返回的 `method` 发送 multipart 文件，字段名为 `file`，只用返回的 `headers.Authorization`，不发送 MCP 密钥。授权过期或响应丢失时重试原 MCP 操作，已完成则取回结果，否则使用新授权。
3. 从素材库核对正式 ID、文件名、URL、ALT 和状态。封面填 `coverAssetId`。普通内容正文 `bodyHtml` 使用正式图片 URL 和转义后的 ALT，保存后检查 HTML 清洗结果。

## 模块内容

企业荣誉、团队、图集等嵌入正文用下列四个工具。区块标题、导语和按钮仍用站点字典。产品、文章、案例、单页及联系设置沿用各自入口。每次明确指定 `siteId` 和 `language`，账号需要 `content-blocks` 或所属 `archive` 权限。写入和发布都要传 `idempotencyKey`（8 到 160 字符），同一操作重试沿用原值，不同操作使用新值。

| 工具 | scope | 操作 |
|---|---|---|
| `content_block_list` | `read` | 默认返回模板声明的引用和缺项，`all: true` 同时列出未引用记录。 |
| `content_block_get` | `read` | 传 `key` 读取 `exists`、`draft`、`published`、`revision` 和 `uses`。修订号为空表示该语言还未创建。 |
| `content_block_upsert` | `write` | 提交完整 `draft`。标准项直接传标准 `key`。新建本站自定义项时传 `name` 并省略 `key`，记下返回标识。修改时必须传原标识及当前语言最新修订号。 |
| `content_block_publish` | `publish` | 传 `key`、最新 `revision` 及 `action`（`publish` 或 `unpublish`）。默认语言发布同步公开语言，撤下仅影响指定语言。必填引用需先解除才能撤下。 |

**译文同步。** 用 `site_get` 确定默认语言。保存默认语言正文时，系统使用站点 AI 连接同步公开及准备中语言的译文草稿，按现有规则计费。只翻译文字、链接标签及图片替代文字，保留素材 ID、链接地址、顺序和分组。未变更且译文已齐全时不重复翻译。仅默认语言可修改已有管理名称。

- 保存返回 `translating` 表示已排队，`saved` 表示草稿已保存且无需排队。若返回 `translation_failed`，草稿已保存，按 `translationError` 处理后重读并重试。
- 发布默认语言会检查译文并复用在途任务，齐全后原文和全部公开语言在同一事务发布。准备中语言仅生成草稿，停用语言不参与。返回 `waiting` 时发布尚未完成，不能报告已上线。
- 用 `content_block_get` 轮询默认语言的 `translation.status` 和 `translation.error`，回读各公开语言的 `published`。处理失败或冲突后以最新修订号和新的幂等键重试。单独校订或发布译文、撤下发布版本只影响指定语言。

标准标识有 `certifications`、`team`、`pricing`、`process`、`statistics`、`testimonials`、`gallery`、`history`、`careers`、`events`、`downloads`、`support`、`locations`。新增记录不会自动展示。

以追加第 13 张证书为例，先读取 `certifications` 当前语言的草稿，保留已有 12 张及说明，按顺序在末尾追加图片或以下图文组。示例素材 ID 须替换为本站正式素材 ID。

```html
<div><img data-asset-id="101" alt="质量管理体系认证"><p>质量管理体系认证</p></div>
```

轻量 HTML 只允许段落、图片、视频、文字链接和单层分组。视频用 `<video data-asset-id="102" data-poster-id="103"></video>`，封面可省略。文件用 `<a data-asset-id="104">下载资料</a>`，网页链接使用站内路径或 HTTP(S) 地址。禁止加粗、样式、脚本、嵌套分组及跨站素材。

保存后回读并核对顺序、语言和受影响页面。冲突时重读合并，不覆盖其他人的修改。首页和已发布单页的引用可在后台“模块内容”预览已保存草稿，模板构建预览不代替草稿预览。仅在获得授权后发布或撤下，操作后回读并检查引用页。

行业模拟模块正文有独立的行业范围。它按行业数据集的版本、`industryKey`、稳定 `key` 和 `languageCode` 保存，素材只能来自该行业的素材库。行业编辑服务提供 `listIndustryBlocks`、`getIndustryBlock`、`upsertIndustryBlock`、`publishIndustryBlocks` 和 `withdrawIndustryBlock`，保存时执行同一套轻量 HTML 和素材归属校验，使用当前修订号检测冲突，发布后预览只读取已发布正文，撤下保留草稿，回退版本时同步恢复对应正文并写入操作审计。行业正文不通过 `content_block_*` 的站点 `siteId` 接口维护，也不能写入站点模块表、预设或行业版本 `content.blocks`。

## 草稿与翻译

内容工具需 `archive-list`。先落实项目对选题、研究、封面和审稿的要求。用 `content_list` 定位，`content_get` 按语言读取有效草稿及关联 ID。

以下写入使用 `write`，数据放在 `content` 内。更新时以当前草稿或有效记录组装 schema 接受的完整输入，再替换指定字段。省略字段可能清空封面、栏目、标签、规格、FAQ、关联内容或 SEO。

- `content_create` 新建草稿。`content_update` 更新源语言，使用匹配的 `contentId`、`translationId` 和语言。
- `content_translation_update` 用 `contentId` 和目标 `languageCode` 保存草稿，可补建缺失译文。此步不传 `translationId`。保留原标签关联，翻译正文、规格、FAQ 和 SEO 字段。

## 发布

发布需 `publish`。源语言用 `content_publish` 传 `contentId`。`published` 表示记录当前的公开状态，本次结果看 `outcome`。

| outcome | 处理 |
| --- | --- |
| `published` | 本次已发布，准备中的语言仍可能有翻译任务。 |
| `waiting` | 等待翻译。即使 `published=true`，也不能认定本次修改已全部上线。 |
| `failed` | 查看错误并核对线上正文。源草稿可能已生效，不要假定旧版仍在。 |

对本次返回的每个 `jobIds` 元素用 `task_get`（需后台权限 `plugin-translate`）传 `jobId` 跟踪。任务失败或持续等待时保留任务 ID 和状态，不重复发布。

仅发布译文时，确认源内容已发布，再用 `content_translation_publish` 传 `contentId` 和目标 `translationId`。发布译文无需等待语言变为 `public`。该语言开放后再检查列表和详情中的新内容、封面、正文图和链接。

## SEO 与 GEO

按问题核对目标语言的 title、描述、H1、正文、slug、canonical、hreflang、索引指令和结构化数据。手填 canonical 时使用本站对应语言和实际路径的绝对 URL，去掉查询参数与片段。排查收录时再查跳转、robots.txt 和 sitemap。内容字段在草稿中改，页面结构按模板流程处理。

涉及答案引擎引用时，按项目要求保留原始问题、完整回答、日期和实际引用页。分别说明公开可访问、搜索收录和被引用的证据。
