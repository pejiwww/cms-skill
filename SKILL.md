---
name: cms-mcp-operations
description: "Use the CMS MCP to manage authorized sites, update navigation and display settings, create or revise templates, publish content and translations, and verify SEO/GEO changes."
---

# CMS MCP 操作

## 确认目标与权限

1. 读取适用的 `AGENTS.md`。首次接入或排查连接时，查阅工作区的 `MCP_AGENT_GUIDE.md`（如有）。使用当前 MCP 工具列表和输入 schema。
2. 沿用用户或项目已明确的目标。需要发现站点时，用 `sites_list` 匹配名称或域名，再用 `site_get` 读取所需信息。目标仍有歧义时询问用户。内容、模板、素材和关联记录均使用目标站点的真实 ID。
3. 工具按 API key 的 `read`、`write`、`publish` scope 注册，调用时另查站点授权和后台账号权限。缺少工具时检查连接、scope 和服务版本。遇到 `403` 时根据错误定位授权问题。连接检查使用只读工具。
4. 写入前确认用户与项目规则授权的范围，包括对公开页面的影响。同站写入串行执行；每次新操作使用新的 `idempotencyKey`，同一次写入重试沿用原参数与原 key。遇到 `429` 时等当前操作结束再重试。

## 更新站点展示数据

以下写入使用 `publish` scope，可影响公开页面。写入后回读对应记录，并检查受影响的页面和语言。

| 目标 | 先读 | 写入 |
| --- | --- | --- |
| 导航与标签翻译 | `navigation_list` | `navigation_create`、`navigation_update`；明确要求删除时用 `navigation_delete`。 |
| 轮播 | `banners_list` | `banners_update` 更新已有项。改语言文案时同时提交 `languageCode`、`title`、`subtitle`、`buttonLabel`。 |
| 页面模块 | `modules_list` | `modules_update` 修改已有模块的顺序、可见性和数据绑定。 |
| 主题可编辑文案 | `dictionary_get` | `dictionary_update` 更新已有键。`dictionary_translate` 返回的 `taskId` 用 `ai_task_get` 查询。 |

## 创建或修改模板

1. 查阅适用的模板指南，用 `templates_list` 读取模板记录。需要判断活动模板时查看 `site_get.activeTemplateId`。项目已固定目标和工作方式时按项目规则执行。若项目要求写入前审批，先提交文件或组件、现状与拟改逻辑、数据来源、触发条件、用户可见结果、修改范围及验收方式。
2. **创建新模板。** 在任务明确要求新建时，先通过 `templates_list` 检查额度。以主题库为起点时，用 `themes_list` 取 `themeKey`，再用 `template_install`；从目标站已有模板起步时用 `template_duplicate`。后续使用返回的新 `templateId`。如有参考站，Agent 可用浏览器分析页面，再按模板指南实现组件并映射目标站的 CMS 数据。进入 MCP 写入阶段时，应已确定受影响页面、组件和数据来源。
3. 用 `template_files` 读取工作文件和 `revision`。按项目允许的方式编辑工作副本。通过 MCP 改展示文件用 `template_write`，改展示配置用 `template_config`。Logo 素材和页脚社交链接走 CMS 已有的素材设置服务。每次写入后接续返回的新 `revision`，用于下一次写入、预览或保存发布。遇到版本冲突，重读并合并差异，保留他人改动。
4. 用 `template_preview` 检查隔离构建。预览 URL 可能需要后台会话，分别记录构建结果和页面访问结果。非活动模板用 `template_save`，活动模板上线用 `template_publish`。明确要求启用或恢复时，用 `template_switch` 切换已保存的模板；切换前核对配置快照中的主题设置、字典和模块，遇到现用模板有未保存工作时保留该工作，除非已明确授权丢弃。模板删除同样需明确授权。
5. 发布或切换后，回读模板状态，并在真实站点检查受影响页面的样式、数据、图片、链接和交互。视觉修改保留桌面与移动端截图。

## 更新与发布内容

1. 用 `content_list` 定位记录，以 `content_get` 读取目标语言、关联字段和 `draftId`。
2. 新内容用 `content_create`。更新源语言用 `content_update` 并提交真实 `contentId`、`translationId` 和匹配语言；目标语言用 `content_translation_update`，可补建缺失的译文。按 schema 从当前草稿或现有记录组装完整输入，覆盖本次指定字段，保留其余正文、栏目、封面、标签、规格、FAQ、关联内容与 SEO 字段。省略字段可能被默认空值覆盖。保存后回读核对差异。
3. `assets_list` 用于查询素材和引用。需要新素材时用当前 CMS 的上传入口建正式素材，关联到内容并回读 ID、文件名和 URL。封面和图片要求按项目规则执行。
4. 发布前按下方 SEO/GEO 清单复核文章及页面内容。源语言提交 `content_publish`，按返回值处理：
   - `published: true`，进入公开页验收。
   - `published: false` 且 `queued > 0`，用返回的 `jobIds` 调 `task_get` 跟进翻译。满足语言条件后系统可自动发布。
   - `published: false` 且 `queued: 0`，读取 `message` 定位阻塞，核对线上状态后再处理。
5. 单独发布目标语言时，确认源内容已发布，再用 `content_translation_publish` 提交该内容和目标译文 ID。
6. 用 `content_get` 核对目标语言和草稿状态。返回值可能同时包含新草稿字段和原有的 `published` 状态。到真实公开 URL 检查本次改动是否已出现，以及相关链接和图片是否正常。

## SEO/GEO 核对

**内容与证据。** 按项目文章工作流或专项 Skill 核对需求、证据与发布条件。标题、H1、开头和正文回答同一读者问题，正文提供适用条件、步骤或可核实的例子。核对 CMS 中的 SEO 标题与描述、摘要、slug、canonical、关键词、语言、链接和图片说明。需求数据缺失时标明代理指标及其范围。主张缺少证据时缩窄范围或暂缓发布。

**答案引擎。** 新文章或实质性 GEO 改写按项目要求采样，保留精确问题、平台界面、日期、完整回答和最终引用 URL，并打开引用页核实。候选搜索结果与最终引用分别记录。单点修改只刷新本次涉及的事实，标明样本缺口。

**技术 SEO。** 在目标公开 URL 检查状态码、跳转及 HTML 中的 title、description、H1、canonical、robots/noindex、hreflang 和相关 JSON-LD，再核对 `robots.txt` 和 sitemap。手填 canonical 要使用本站实际内容路径的绝对 URL，省略查询参数和片段。排查 hreflang、sitemap 与 noindex 时，核对受影响的公开语言、内容及翻译状态和索引资格。内容字段走内容工具，展示结构问题走模板流程。当前 MCP 工具集未暴露 SEO 结构检查或 robots、sitemap 专用写入工具，相关设置走已核实且获授权的 CMS 入口。

## 汇报结果

记录目标站点与相关记录 ID、已保存或已发布的结果、公开 URL、验收证据及阻塞项。按项目要求追踪索引和引用，分别说明公开页可访问、搜索收录和答案引擎实际引用的证据。
