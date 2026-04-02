# 目录说明：`src/utils/telemetry`

## 目录定位
该目录是 `src/utils` 下的子模块，围绕 `telemetry` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/utils/telemetry`
- 直接文件数：9
- 直接子目录数：0
- 递归文件数：9
- 主要文件类型：`.ts` x 9

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (33)、`src/services/analytics` (5)、`src/bootstrap` (3)、`src/types` (3)、`bootstrap` (2)、`utils` (2)、`services/api` (1)
- 最常引用该目录的仓库内目录：`src/utils/processUserInput` (4)、`src/components/FeedbackSurvey` (3)、`src` (2)、`src/services/tools` (2)、`src/utils` (2)、`src/utils/swarm` (2)、`src/entrypoints` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `betaSessionTracing.ts` | 491 | `clearBetaTracingState`, `isBetaTracingEnabled`, `truncateContent`, `LLMRequestNewContext`, `addBetaInteractionAttributes`, `addBetaLLMRequestAttributes` | 基础辅助逻辑；导出符号以 `clearBetaTracingState, isBetaTracingEnabled, truncateContent, LLMRequestNewContext` 为主，顶部注释说明：Beta Session Tracing for Claude Code This module contains beta tracing features enabled when ENABLE_BETA_TRACING_DETA... |
| `bigqueryExporter.ts` | 252 | `BigQueryMetricsExporter` | 基础辅助逻辑；导出符号以 `BigQueryMetricsExporter` 为主，结合所在目录可判断其服务于 `src/utils/telemetry` 这条功能线。 |
| `events.ts` | 75 | `redactIfDisabled`, `logOTelEvent` | 基础辅助逻辑；导出符号以 `redactIfDisabled, logOTelEvent` 为主，顶部注释说明：Monotonically increasing counter for ordering events within a session |
| `instrumentation.ts` | 825 | `bootstrapTelemetry`, `parseExporterTypes`, `isTelemetryEnabled`, `initializeTelemetry`, `flushTelemetry` | 基础辅助逻辑；导出符号以 `bootstrapTelemetry, parseExporterTypes, isTelemetryEnabled, initializeTelemetry` 为主，顶部注释说明：OTLP/Prometheus exporters are dynamically imported inside the protocol |
| `logger.ts` | 26 | `ClaudeCodeDiagLogger` | 基础辅助逻辑；导出符号以 `ClaudeCodeDiagLogger` 为主，结合所在目录可判断其服务于 `src/utils/telemetry` 这条功能线。 |
| `perfettoTracing.ts` | 1120 | `TraceEventPhase`, `TraceEvent`, `initializePerfettoTracing`, `isPerfettoTracingEnabled`, `registerAgent`, `unregisterAgent` | 基础辅助逻辑；导出符号以 `TraceEventPhase, TraceEvent, initializePerfettoTracing, isPerfettoTracingEnabled` 为主，顶部注释说明：Perfetto Tracing for Claude Code (Ant-only) This module generates traces in the Chrome Trace Event format that can be... |
| `pluginTelemetry.ts` | 289 | `hashPluginId`, `TelemetryPluginScope`, `getTelemetryPluginScope`, `EnabledVia`, `InvocationTrigger`, `SkillExecutionContext` | 基础辅助逻辑；导出符号以 `hashPluginId, TelemetryPluginScope, getTelemetryPluginScope, EnabledVia` 为主，顶部注释说明：Plugin telemetry helpers — shared field builders for plugin lifecycle events. Implements the twin-column privacy patt... |
| `sessionTracing.ts` | 927 | `isEnhancedTelemetryEnabled`, `startInteractionSpan`, `endInteractionSpan`, `startLLMRequestSpan`, `endLLMRequestSpan`, `startToolSpan` | 基础辅助逻辑；导出符号以 `isEnhancedTelemetryEnabled, startInteractionSpan, endInteractionSpan, startLLMRequestSpan` 为主，顶部注释说明：Session Tracing for Claude Code using OpenTelemetry (BETA) This module provides a high-level API for creating and man... |
| `skillLoadedEvent.ts` | 39 | `logSkillsLoaded` | 基础辅助逻辑；导出符号以 `logSkillsLoaded` 为主，顶部注释说明：Logs a tengu_skill_loaded event for each skill available at session startup. This enables analytics on which skills a... |

## 直接子目录说明
该目录没有直接子目录。

