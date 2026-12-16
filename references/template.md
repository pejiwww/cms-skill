# 模板工作副本与发布

模板工具需 `design-my`。先按项目模板指南确定目标和审批要求。项目已固定模板时沿用指定 ID，否则用 `templates_list` 定位，活动模板见 `site_get` 返回的 `site.activeTemplateId`。

## 选择工作副本

- 修改已有模板直接用 `template_files` 取入口、文件和当前 `revision`。
- 仅在要求新建时检查模板额度。从主题库创建用 `themes_list` 选 `themeKey` 后调用 `template_install`，复制本站模板用 `template_duplicate`。后续使用返回的新 `templateId`。
- 参考站改版先确定区块、交互、移动布局、数据来源与空状态。保留本站正式数据和真实链接。

## 编辑（`write`）

`template_write` 只写 `components/site/` 下的 TS、TSX、CSS 相对路径。`template_config` 修改工作副本的展示配置。每次接续返回的 `revision`，冲突时重读合并，保留他人改动。

- 单次最多 30 个文件，每文件最多 500,000 字符。整套最多 150 个文件、5,000,000 字节。按序列化后的 UTF-8 大小满足 MCP 请求体 2,000,000 字节上限。
- 沿用入口的导出、导入和 renderer 参数。标准主题保留 `createStandardContentComponents` 和 `createHomeModules` 的组合方式。主题入口为服务端组件，交互放在首行声明 `"use client"` 的独立文件，用命名函数导出。沙箱内沿用完整页面导航和原表单提交方式。不得引入新依赖、Node 内置模块、数据库、服务端接口或其他主题源码。
- 按 `data.modules` 的顺序和启用状态渲染。产品、文章、案例用 `data.products`、`data.articles`、`data.projects`。用 `SafeImage` 接收完整素材对象。缺数据时隐藏区块或使用现有空状态。
- 基础控件取 `copy`，可编辑文案沿用 `moduleCopy` 等读取函数，业务内容和导航用正式记录及译文。调整数据来源见[站点与首页](site.md#首页与展示数据)。

## 预览与生效

1. `template_preview`（`write`）构建当前版本。在无后台会话的浏览器中打开 `previewUrl`，仅覆盖默认语言首页。`previewPath` 是后台路径。构建失败先修复，签名过期可重试原请求。若 MCP 返回 410，重读并核对工作版本，用当前 `revision` 和新幂等键重新构建。
2. 仅预览到此停止。保存非活动模板用 `template_save`（`write`），不会自动启用。发布活动模板用 `template_publish`（`publish`）。
3. 启用或恢复已保存模板用 `template_switch`（`publish`）。先核对主题配置、字典和模块快照。切换不会回滚内容。有未保存工作时先停止切换，只有获准丢弃时才传 `discardWork: true`。`template_delete`（`write`）仅可删除非活动模板。

视觉改动检查桌面和移动端布局、图片、导航、按钮及相关语言，保留脱敏截图。区分构建成功、预览可访问和公开页面已生效。
