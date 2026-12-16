# 栏目、素材与内容发布

## 栏目

用 `categories_list`（`archive-category`）核对类型、父级和源语言路径。文章、产品、项目需要同站同类型的有效栏目，单页可独立发布。

`categories_create` 和 `categories_update` 需 `publish`，会影响公开页。用默认语言建栏目或修改共享字段。更新传 `categoryId` 和局部 `category`，父级须类型兼容且不形成循环。其他语言仅传 `languageCode` 和所改的 `name`、`translatedSlug`、`seoTitle`、`seoDescription`。首次补译同时提供名称和译文路径。

## 素材

需 `archive-attachment`。`assets_list` 默认查引用。查完整素材库用 `mode: "library"`，可按文件名、类型或 `includeIds` 定位。

1. 缺少素材时用 `assets_upload`（`write`）提交 `filename`、真实 `mimeType` 和 `sizeBytes`，可带 `usage` 和按语言组织的 `altText`。单文件最多 30 MiB。
2. 核实 `uploadUrl` 属于可信 CMS。在 `expiresAt` 前按返回的 `method` 发送 multipart 文件，字段名为 `file`，只用返回的 `headers.Authorization`，不发送 MCP 密钥。授权过期或响应丢失时重试原 MCP 操作，已完成则取回结果，否则使用新授权。
3. 从素材库核对正式 ID、文件名、URL、ALT 和状态。封面填 `coverAssetId`。正文 `bodyHtml` 使用正式图片 URL 和转义后的 ALT，保存后检查 HTML 清洗结果。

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
