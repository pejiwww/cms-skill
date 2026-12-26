# 模板工作副本与发布

模板工具需 `design-my`。先按项目模板指南确定目标和审批要求。项目已固定模板时沿用指定 ID，否则用 `templates_list` 定位，活动模板见 `site_get` 返回的 `site.activeTemplateId`。

## 模板备份与恢复

- **创建**（write）目标已知时只调用一次 `template_backup`，传 `siteId`、活动模板的 `templateId` 和 `idempotencyKey`。服务器保存已发布文件、当前展示设置及引用素材，排除未发布文件和站点页脚字段。直接报告返回的 `backupId`、名称、版本、创建时间和剩余名额。工具缺失时说明缺口，禁止用复制模板、下载文件或先发布工作副本代替备份。
- **查询**（read）用 `template_backups_list` 只传 `siteId`。按返回的 `result.items` 从新到旧列出 `createdAt`（注明时区）、`name`、`templateId`、`revision` 和 `backupId`。备份用量看 `total`、`limit`、`remainingSlots`，与 `templates_list` 返回的套餐每站模板额度独立。满额时列出备份供用户选择，不自动删除。
- **删除**（write）或**恢复**（publish）只处理用户明确指定的本站备份。按日期或名称选择时先查列表，按用户时区匹配，无法唯一确定时先确认。两项均传 `siteId`、`backupId` 和 `idempotencyKey`。
  - `template_backup_delete` 仅删除指定备份。检查 `deleted` 和 `cleanup.warning`，如有文件清理异常须告知用户。回查列表确认该 ID 已移除。
  - `template_backup_restore` 要求来源模板当前已启用。另传 `template_files` 返回的当前工作 `revision`，不要传备份版本。仅在明确获准丢弃未发布修改时传 `discardWork: true`。恢复立即生效，核对返回的新版本与公开页面。

## 选择工作副本

- 修改已有模板直接用 `template_files` 取入口、文件和当前 `revision`。
- 仅在要求新建时检查模板额度。从主题库创建用 `themes_list` 选 `themeKey` 后调用 `template_install`，复制本站模板用 `template_duplicate`。后续使用返回的新 `templateId`。
- 参考站改版先确定区块、交互、移动布局、数据来源与空状态。保留本站正式数据和真实链接。

## 编辑（`write`）

`template_write` 只写 `components/site/` 下的 TS、TSX、CSS 相对路径。`template_config` 修改工作副本的展示配置。每次接续返回的 `revision`，冲突时重读合并，保留他人改动。

- 单次最多 30 个文件，每文件最多 500,000 字符。整套最多 150 个文件、5,000,000 字节。按序列化后的 UTF-8 大小满足 MCP 请求体 2,000,000 字节上限。
- 沿用入口的导出、导入和 renderer 参数。标准主题保留 `createStandardContentComponents` 和 `createHomeModules` 的组合方式。主题入口为服务端组件，交互放在首行声明 `"use client"` 的独立文件，用命名函数导出。沙箱内沿用完整页面导航和原表单提交方式。不得引入新依赖、Node 内置模块、数据库、服务端接口或其他主题源码。
- 按 `data.modules` 的顺序和启用状态渲染。产品、文章、案例用 `data.products`、`data.articles`、`data.projects`。用 `SafeImage` 接收完整素材对象。缺数据时隐藏区块或使用现有空状态。
- 各模板保留独立布局和字段范围，同义文案沿用站点标准 Key。可选文案为空时隐藏对应段落或按钮，列表按原序号配对标题与说明。必填项缺失时报告 Key 和语言。
- 基础控件取 `copy`，可编辑文案沿用 `moduleCopy` 等读取函数，业务内容和导航用正式记录及译文。调整数据来源见[站点与首页](site.md#首页与展示数据)。

## 预览与生效

1. `template_preview`（`write`）构建当前版本。在无后台会话的浏览器中打开 `previewUrl`，仅覆盖默认语言首页。`previewPath` 是后台路径。构建失败先修复，签名过期可重试原请求。若 MCP 返回 410，重读并核对工作版本，用当前 `revision` 和新幂等键重新构建。
2. 仅预览到此停止。保存非活动模板用 `template_save`（`write`），不会自动启用。发布活动模板用 `template_publish`（`publish`）。
3. 切换到已保存模板用 `template_switch`（`publish`）。先核对目标布局、配置和模块。切换只补目标模板使用的空原文及配套空译文，保留已有文案。恢复备份也沿用当前站点字典。手动清空的字段切换时可能被补回，长期隐藏模块用模块开关。有未保存工作时先停止切换，只有获准丢弃时才传 `discardWork: true`。`template_delete`（`write`）仅可删除非活动模板。

视觉改动检查桌面和移动端布局、图片、导航、按钮及相关语言，保留脱敏截图。区分构建成功、预览可访问和公开页面已生效。

## 引用模块内容

先按[模块内容](content.md#模块内容)确定标识和已有引用。经过项目要求的模板审批后，使用 `template_config` 的 `config.contentBlocks` 声明完整引用清单，例如 `[{"key":"certifications","page":"home","required":false}]`。首页使用 `home`，单页使用 `/page/<slug>`，根据 SiteShell 的 path 选择引用位置。保留其他有效引用。模板呈现代码和声明需要一致，声明本身不创建版面。模板切换不会复制模块记录或绑定。

从 `data.site.contentBlocks?.[key]?.items` 读取解析后的有序元素。按 `type` 展示 `img`（url、alt）、`video`（url、poster）、`a`（href、value）、`text`（value）、`p` 和 `div`（children）。整组展示，禁止拆组、丢项或执行原始 HTML。样式归模板控制。可选项缺失时隐藏整区及标题按钮。必填项需在发布前准备各公开语言正文，禁止借用行业样本或其他语言。
