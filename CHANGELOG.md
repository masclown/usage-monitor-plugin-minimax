# Changelog

## usage-monitor-plugin-minimax 2.4.1 (2026-12-19)

- minSdkVersion 0.97.0 → 0.100.0：v2.4.0 声明使用了 blankWhen 门控置空算子（宿主 v0.100.0-beta 落地），旧标 0.97.0 会让 SDK 0.97.0–0.99.x 宿主静默忽略该算子，导致无限档窗口百分比口径漂移且无告警；按"新机制必须阻断旧宿主加载"约定提闸。仅版本闸调整，声明内容与 2.4.0 完全一致。

## usage-monitor-plugin-minimax 2.4.0 (2026-12-19)

- 登录与取数域整体迁移：loginUrl / validateUrl / loginSuccessHost / cookieDomainFilters / requiredCookieDomain / credentialDomains 从 platform.minimaxi.com 迁到 platform.minimax.cn（站点 302 迁移后旧域锚定导致登录判定与取数不稳）。
- loginTimeout 2 分钟 → 5 分钟，重新登录判定等待更充裕。
- 登录失效判定关键字增强：1016 / not login / cookie is missing 归入 auth_invalid 引导。
- minSdkVersion 0.48.0 → 0.97.0：声明新增 MiniGroupBarChart / MiniMultiProgressBars 迷你图表类型，旧版宿主不识别未知图表枚举会整包加载失败，必须提高宿主版本闸。
- i18n 新增与修正：服务端错误引导、取数窗口合计、近30天Token 等词条。
## usage-monitor-plugin-minimax 2.3.0 (2026-09-05)

- 移除 meta.iconUrl / meta.iconUrlDark，logo 改为运行时从网页 favicon 抓取（宿主按主题选择可渲染资源）。

## usage-monitor-plugin-minimax 2.2.0 (2026-09-05)

- 修复多圆环图数据组默认勾选：新增插件首次启用时默认全选所有数据组，避免退化为单环。
- `mm.mini.multiRing` 声明保持不变，版本递增以区分此前同版本号但旧内容（无多圆环图）的内置插件。

## usage-monitor-plugin-minimax 2.1.0 (2026-09-05)

- `supportedTables` 扩展到 `[1, 2]`，支持子日粒度数据表。
- 删除 `objects` 版 `model_daily` 数组（全仓库无消费者，`seriesPivot` 作为唯一写入者）。
- 卡片工具提示字段精简：移除 `daily_cache_hit_value`，仅保留 `daily_token_value`。
- 新增迷你多圆环图 `mm.mini.multiRing`（MiniMultiRingChart）：5h / 双窗口，`colorTiers` 引用全局色阶。
- 下线 X-8 / X-15 / video_quota 相关字段（2026-08-13），统一走 Coalesce 派生。

## usage-monitor-plugin-minimax 1.0.0 (2026-09-02)

Initial release as an independent plugin repository.

迁移自主项目 `src/Plugins/UsageMonitor.Provider.`（如适用）。
