# 目录说明：`src/migrations`

## 目录定位
版本迁移脚本目录，用于升级配置、模型名和设置字段。

## 目录快照
- 相对路径：`src/migrations`
- 直接文件数：11
- 直接子目录数：0
- 递归文件数：11
- 主要文件类型：`.ts` x 11

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (15)、`src/utils/settings` (10)、`services/analytics` (5)、`src/utils/model` (5)、`src/services/analytics` (3)、`src/bootstrap` (1)、`src/utils/permissions` (1)
- 最常引用该目录的仓库内目录：`src` (11)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `migrateAutoUpdatesToSettings.ts` | 61 | `migrateAutoUpdatesToSettings` | 功能实现文件；导出符号以 `migrateAutoUpdatesToSettings` 为主，顶部注释说明：Migration: Move user-set autoUpdates preference to settings.json env var Only migrates if user explicitly disabled au... |
| `migrateBypassPermissionsAcceptedToSettings.ts` | 40 | `migrateBypassPermissionsAcceptedToSettings` | 权限相关逻辑；导出符号以 `migrateBypassPermissionsAcceptedToSettings` 为主，顶部注释说明：Migration: Move bypassPermissionsModeAccepted from global config to settings.json as skipDangerousModePermissionPromp... |
| `migrateEnableAllProjectMcpServersToSettings.ts` | 118 | `migrateEnableAllProjectMcpServersToSettings` | 功能实现文件；导出符号以 `migrateEnableAllProjectMcpServersToSettings` 为主，顶部注释说明：Migration: Move MCP server approval fields from project config to local settings This migrates both enableAllProjectM... |
| `migrateFennecToOpus.ts` | 45 | `migrateFennecToOpus` | 功能实现文件；导出符号以 `migrateFennecToOpus` 为主，顶部注释说明：Migrate users on removed fennec model aliases to their new Opus 4.6 aliases. - fennec-latest → opus - fennec-latest[1... |
| `migrateLegacyOpusToCurrent.ts` | 57 | `migrateLegacyOpusToCurrent` | 功能实现文件；导出符号以 `migrateLegacyOpusToCurrent` 为主，顶部注释说明：Migrate first-party users off explicit Opus 4.0/4.1 model strings. The 'opus' alias already resolves to Opus 4.6 for ... |
| `migrateOpusToOpus1m.ts` | 43 | `migrateOpusToOpus1m` | 功能实现文件；导出符号以 `migrateOpusToOpus1m` 为主，顶部注释说明：Migrate users with 'opus' pinned in their settings to 'opus[1m]' when they are eligible for the merged Opus 1M experi... |
| `migrateReplBridgeEnabledToRemoteControlAtStartup.ts` | 22 | `migrateReplBridgeEnabledToRemoteControlAtStartup` | 功能实现文件；导出符号以 `migrateReplBridgeEnabledToRemoteControlAtStartup` 为主，顶部注释说明：Migrate the `replBridgeEnabled` config key to `remoteControlAtStartup`. The old key was an implementation detail that... |
| `migrateSonnet1mToSonnet45.ts` | 48 | `migrateSonnet1mToSonnet45` | 功能实现文件；导出符号以 `migrateSonnet1mToSonnet45` 为主，顶部注释说明：Migrate users who had "sonnet[1m]" saved to the explicit "sonnet-4-5-20250929[1m]". The "sonnet" alias now resolves t... |
| `migrateSonnet45ToSonnet46.ts` | 67 | `migrateSonnet45ToSonnet46` | 功能实现文件；导出符号以 `migrateSonnet45ToSonnet46` 为主，顶部注释说明：Migrate Pro/Max/Team Premium first-party users off explicit Sonnet 4.5 model strings to the 'sonnet' alias (which now... |
| `resetAutoModeOptInForDefaultOffer.ts` | 51 | `resetAutoModeOptInForDefaultOffer` | 功能实现文件；导出符号以 `resetAutoModeOptInForDefaultOffer` 为主，顶部注释说明：One-shot migration: clear skipAutoPermissionPrompt for users who accepted the old 2-option AutoModeOptInDialog but do... |
| `resetProToOpusDefault.ts` | 51 | `resetProToOpusDefault` | 功能实现文件；导出符号以 `resetProToOpusDefault` 为主，结合所在目录可判断其服务于 `src/migrations` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

