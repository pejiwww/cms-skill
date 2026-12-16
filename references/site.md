# 站点与首页

## 建站与语言

仅在明确新建时使用 `site_create`（`site:create` + `site-admin`）。提交 `code`（2–6 位小写字母或数字）、`name`、`domain`，不传租户或站点 ID。指定语言时同时传 `defaultLanguage` 和含它的 `enabledLanguages`，避免引入默认的中文。可选 `themeKey`、`previewDomain`。保存 `result.siteId`，用 `sites_list` 确认可访问。新站不可见时核对账号分配和密钥授权，勿重复开站。

用 `site_get` 查语言代码、ID 和状态。下列操作需 `publish` + `website-language`，只管理非默认语言。

- 缺少该语言时用 `site_language_create` 传 `code`、`name`，可选 `nativeName`、`sortOrder`、`lifecycle`。默认进入 `preparing`。
- 已有记录用 `site_language_update` 传 `languageId` 和 `lifecycle`。停用传 `disabled`，重新启用传 `preparing`。翻译就绪后系统自动转为 `public`，以回读为准。语言 ID 不能用作任务 ID。

建站按去重后的语言数核额。`preparing` 和 `public` 都占名额。额度不足时报告缺口，勿自行停用其他语言。

## 首页与展示数据

下表写入需 `publish`，可直接影响公开页。

| 目标与后台权限 | 操作 |
| --- | --- |
| 资料与品牌 `site-overview` | `site_update` 改名称、简介和联系方式，`site_theme_update` 改 Logo、品牌色、字体和页脚。用 `patch` 只传变化字段。 |
| 导航 `setting-nav` | 从 `navigation_list` 取原值。`navigation_create`、`navigation_update` 提交完整 `item`。翻译标签改 `languageCode` 和 `label`，保留链接、层级、位置、排序和启用状态。删除用 `navigation_delete`。 |
| 模块 `design-modules` | `modules_list` 找到已有模块，`modules_update` 改顺序、可见性或绑定。 |
| 可编辑主题文案 `setting-ui-text` | `dictionary_get` 查已有键，`dictionary_update` 写指定语种。翻译单键时给 `dictionary_translate` 传 `entryKey`，返回的 `taskId` 用 `ai_task_get` 查询。 |

### 轮播（`publish` + `setting-banner`）

用 `banners_list` 定位。缺图按[素材](content.md#素材)上传，仅用本站有效图片 ID。

- 新建用 `banners_create`，在 `banner` 中传 `desktopAssetId`、非空 `title` 和布尔值 `enabled`。使用站点默认语言，不传 `languageCode`。可选移动图、链接、副标题、按钮文字和排序。
- 更新用 `banners_update`，传 `bannerId` 和 `banner`。只改图或启停时省略文案。`mobileAssetId: null` 清空移动图。改文案必须同时传 `languageCode`、`title`、`subtitle`、`buttonLabel`。列表仅含默认语言文案，不要据此覆盖其他语言。
- 启用后仍需模板展示轮播。检查桌面图、移动图和点击目标。

## 域名

均需 `website-domain`。用 `site_domains_list`（`read`）查记录 ID、主域名、状态和核验时间。`site_domain_create`（`publish`）只接受完整主机名 `domain`，不含协议、端口或路径。新增记录为非主域名，初始 `pending`，不会创建 DNS 解析。

以下两项各需独立授权，目标必须为本站 `verified` 记录。除公共写入参数外只传 `domainId` 和用户按站点策略提供的 `confirmation`。缺少确认时不得代填。不要用这两个工具验证待核验域名。

- `site_domain_configure_caddy`（`site:domain-caddy`）仅在部署核验通过的环境可用。结果不明时先核实运行配置和审计，禁止盲目重放。分别检查 DNS、代理目标、TLS 证书、外网 HTTPS 和页面内容。
- `site_domain_set_primary`（`site:domain-primary`）切换前保存旧域名 ID，确认新旧域名均可直接通过 HTTPS 访问本站。切换后核对唯一主域名、`site_get` 和公开页 canonical。若 `primarySwitched=true` 且 `publicVerified=false`，切换已经提交，沿用原请求复核，勿重新切换或擅自切回。
