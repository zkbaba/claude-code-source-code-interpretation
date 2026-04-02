# 目录说明：`src/services/analytics`

## 目录定位
该目录是 `src/services` 下的子模块，围绕 `analytics` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/services/analytics`
- 直接文件数：9
- 直接子目录数：0
- 递归文件数：9
- 主要文件类型：`.ts` x 9

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (41)、`src/utils/model` (3)、`src/bootstrap` (3)、`utils` (2)、`src/types/generated/events_mono/claude_code/v1` (2)、`src/types/generated/events_mono/growthbook/v1` (1)、`src/services/oauth` (1)
- 最常引用该目录的仓库内目录：`src/utils` (43)、`src/bridge` (14)、`src/hooks` (13)、`src/services/mcp` (10)、`src/utils/permissions` (10)、`src/utils/plugins` (10)、`src/services/api` (9)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `config.ts` | 38 | `isAnalyticsDisabled`, `isFeedbackSurveyDisabled` | 配置读取或配置定义；导出符号以 `isAnalyticsDisabled, isFeedbackSurveyDisabled` 为主，顶部注释说明：Shared analytics configuration Common logic for determining when analytics should be disabled across all analytics sy... |
| `datadog.ts` | 307 | `initializeDatadog`, `shutdownDatadog`, `trackDatadogEvent` | 服务逻辑；导出符号以 `initializeDatadog, shutdownDatadog, trackDatadogEvent` 为主，结合所在目录可判断其服务于 `src/services/analytics` 这条功能线。 |
| `firstPartyEventLogger.ts` | 449 | `EventSamplingConfig`, `getEventSamplingConfig`, `shouldSampleEvent`, `shutdown1PEventLogging`, `is1PEventLoggingEnabled`, `logEventTo1P` | 服务逻辑；导出符号以 `EventSamplingConfig, getEventSamplingConfig, shouldSampleEvent, shutdown1PEventLogging` 为主，顶部注释说明：Configuration for sampling individual event types. Each event name maps to an object containing sample_rate (0-1). Ev... |
| `firstPartyEventLoggingExporter.ts` | 806 | `FirstPartyEventLoggingExporter` | 服务逻辑；导出符号以 `FirstPartyEventLoggingExporter` 为主，结合所在目录可判断其服务于 `src/services/analytics` 这条功能线。 |
| `growthbook.ts` | 1155 | `GrowthBookUserAttributes`, `onGrowthBookRefresh`, `hasGrowthBookEnvOverride`, `getAllGrowthBookFeatures`, `getGrowthBookConfigOverrides`, `setGrowthBookConfigOverride` | 服务逻辑；导出符号以 `GrowthBookUserAttributes, onGrowthBookRefresh, hasGrowthBookEnvOverride, getAllGrowthBookFeatures` 为主，顶部注释说明：User attributes sent to GrowthBook for targeting. Uses UUID suffix (not Uuid) to align with GrowthBook conventions. |
| `index.ts` | 173 | `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS`, `AnalyticsMetadata_I_VERIFIED_THIS_IS_PII_TAGGED`, `stripProtoFields`, `AnalyticsSink`, `attachAnalyticsSink`, `logEvent` | 目录导出或注册入口；导出符号以 `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS, AnalyticsMetadata_I_VERIFIED_THIS_IS_PII_TAGGED, stripProtoFields, AnalyticsSink` 为主，顶部注释说明：Analytics service - public API for event logging This module serves as the main entry point for analytics events in C... |
| `metadata.ts` | 973 | `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS`, `sanitizeToolNameForAnalytics`, `isToolDetailsLoggingEnabled`, `isAnalyticsToolDetailsLoggingEnabled`, `mcpToolDetailsForAnalytics`, `extractMcpToolDetails` | 服务逻辑；导出符号以 `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS, sanitizeToolNameForAnalytics, isToolDetailsLoggingEnabled, isAnalyticsToolDetailsLoggingEnabled` 为主，顶部注释说明：biome-ignore-all assist/source/organizeImports: ANT-ONLY import markers must not be reordered |
| `sink.ts` | 114 | `initializeAnalyticsGates`, `initializeAnalyticsSink` | 服务逻辑；导出符号以 `initializeAnalyticsGates, initializeAnalyticsSink` 为主，顶部注释说明：Analytics sink implementation This module contains the actual analytics routing logic and should be initialized durin... |
| `sinkKillswitch.ts` | 25 | `SinkName`, `isSinkKilled` | 服务逻辑；导出符号以 `SinkName, isSinkKilled` 为主，顶部注释说明：Mangled name: per-sink analytics killswitch |

## 直接子目录说明
该目录没有直接子目录。

