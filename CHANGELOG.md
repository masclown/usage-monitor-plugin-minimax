# Changelog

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
