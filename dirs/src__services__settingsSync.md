# 目录说明：`src/services/settingsSync`

## 目录定位
该目录是 `src/services` 下的子模块，围绕 `settingsSync` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/services/settingsSync`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.ts` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (9)、`src/utils/settings` (3)、`src/services/analytics` (2)、`src/bootstrap` (1)、`src/constants` (1)、`src/utils/model` (1)、`src/services/api` (1)
- 最常引用该目录的仓库内目录：`src/commands/reload-plugins` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `index.ts` | 581 | `uploadUserSettingsInBackground`, `_resetDownloadPromiseForTesting`, `downloadUserSettings`, `redownloadUserSettings` | 目录导出或注册入口；导出符号以 `uploadUserSettingsInBackground, _resetDownloadPromiseForTesting, downloadUserSettings, redownloadUserSettings` 为主，顶部注释说明：Settings Sync Service Syncs user settings and memory files across Claude Code environments. - Interactive CLI: Upload... |
| `types.ts` | 67 | `UserSyncContentSchema`, `UserSyncDataSchema`, `UserSyncData`, `SettingsSyncFetchResult`, `SettingsSyncUploadResult`, `SYNC_KEYS` | 类型定义；导出符号以 `UserSyncContentSchema, UserSyncDataSchema, UserSyncData, SettingsSyncFetchResult` 为主，顶部注释说明：Settings Sync Types Zod schemas and types for the user settings sync API. Based on the backend API contract from anth... |

## 直接子目录说明
该目录没有直接子目录。

