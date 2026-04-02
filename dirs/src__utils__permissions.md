# 目录说明：`src/utils/permissions`

## 目录定位
权限基础设施目录，负责模式、规则、分类器、自动模式与路径权限。

## 目录快照
- 相对路径：`src/utils/permissions`
- 直接文件数：24
- 直接子目录数：0
- 递归文件数：24
- 主要文件类型：`.ts` x 24

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (55)、`src/utils/settings` (12)、`src/services/analytics` (10)、`src/types` (9)、`src` (9)、`src/bootstrap` (5)、`src/utils/model` (4)
- 最常引用该目录的仓库内目录：`src/tools/BashTool` (23)、`src/utils` (18)、`src/components/permissions` (15)、`src/components/permissions/rules` (12)、`src/tools/PowerShellTool` (11)、`src` (8)、`src/components/permissions/BashPermissionRequest` (7)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `PermissionMode.ts` | 141 | `permissionModeSchema`, `externalPermissionModeSchema`, `isExternalPermissionMode`, `toExternalPermissionMode`, `permissionModeFromString`, `permissionModeTitle` | 权限相关逻辑；导出符号以 `permissionModeSchema, externalPermissionModeSchema, isExternalPermissionMode, toExternalPermissionMode` 为主，顶部注释说明：Types extracted to src/types/permissions.ts to break import cycles |
| `PermissionPromptToolResultSchema.ts` | 127 | `inputSchema`, `Input`, `outputSchema`, `Output`, `permissionPromptToolResultToPermissionDecision` | 提示词/提示模板定义；导出符号以 `inputSchema, Input, outputSchema, Output` 为主，结合所在目录可判断其服务于 `src/utils/permissions` 这条功能线。 |
| `PermissionResult.ts` | 35 | `getRuleBehaviorDescription` | 权限相关逻辑；导出符号以 `getRuleBehaviorDescription` 为主，顶部注释说明：Types extracted to src/types/permissions.ts to break import cycles |
| `PermissionRule.ts` | 40 | `permissionBehaviorSchema`, `permissionRuleValueSchema` | 权限相关逻辑；导出符号以 `permissionBehaviorSchema, permissionRuleValueSchema` 为主，顶部注释说明：Types extracted to src/types/permissions.ts to break import cycles |
| `PermissionUpdate.ts` | 389 | `extractRules`, `hasRules`, `applyPermissionUpdate`, `applyPermissionUpdates`, `supportsPersistence`, `persistPermissionUpdate` | 权限相关逻辑；导出符号以 `extractRules, hasRules, applyPermissionUpdate, applyPermissionUpdates` 为主，顶部注释说明：Types extracted to src/types/permissions.ts to break import cycles |
| `PermissionUpdateSchema.ts` | 78 | `permissionUpdateDestinationSchema`, `permissionUpdateSchema` | schema 或约束定义；导出符号以 `permissionUpdateDestinationSchema, permissionUpdateSchema` 为主，顶部注释说明：Zod schemas for permission updates. This file is intentionally kept minimal with no complex dependencies so it can be... |
| `autoModeState.ts` | 39 | `setAutoModeActive`, `isAutoModeActive`, `setAutoModeFlagCli`, `getAutoModeFlagCli`, `setAutoModeCircuitBroken`, `isAutoModeCircuitBroken` | 状态存取与派生逻辑；导出符号以 `setAutoModeActive, isAutoModeActive, setAutoModeFlagCli, getAutoModeFlagCli` 为主，顶部注释说明：Auto mode state functions — lives in its own module so callers can |
| `bashClassifier.ts` | 61 | `PROMPT_PREFIX`, `ClassifierResult`, `ClassifierBehavior`, `extractPromptDescription`, `createPromptRuleContent`, `isClassifierPermissionsEnabled` | 基础辅助逻辑；导出符号以 `PROMPT_PREFIX, ClassifierResult, ClassifierBehavior, extractPromptDescription` 为主，顶部注释说明：Stub for external builds - classifier permissions feature is ANT-ONLY |
| `bypassPermissionsKillswitch.ts` | 155 | `checkAndDisableBypassPermissionsIfNeeded`, `resetBypassPermissionsCheck`, `useKickOffCheckAndDisableBypassPermissionsIfNeeded`, `checkAndDisableAutoModeIfNeeded`, `resetAutoModeGateCheck`, `useKickOffCheckAndDisableAutoModeIfNeeded` | 权限相关逻辑；导出符号以 `checkAndDisableBypassPermissionsIfNeeded, resetBypassPermissionsCheck, useKickOffCheckAndDisableBypassPermissionsIfNeeded, checkAndDisableAutoModeIfNeeded` 为主，顶部注释说明：Reset the run-once flag for checkAndDisableBypassPermissionsIfNeeded. Call this after /login so the gate check re-run... |
| `classifierDecision.ts` | 98 | `isAutoModeAllowlistedTool` | 基础辅助逻辑；导出符号以 `isAutoModeAllowlistedTool` 为主，结合所在目录可判断其服务于 `src/utils/permissions` 这条功能线。 |
| `classifierShared.ts` | 39 | `extractToolUseBlock`, `parseClassifierResponse` | 基础辅助逻辑；导出符号以 `extractToolUseBlock, parseClassifierResponse` 为主，顶部注释说明：Shared infrastructure for classifier-based permission systems. This module provides common types, schemas, and utilit... |
| `dangerousPatterns.ts` | 80 | `CROSS_PLATFORM_CODE_EXEC`, `DANGEROUS_BASH_PATTERNS` | 基础辅助逻辑；导出符号以 `CROSS_PLATFORM_CODE_EXEC, DANGEROUS_BASH_PATTERNS` 为主，顶部注释说明：Pattern lists for dangerous shell-tool allow-rule prefixes. An allow rule like `Bash(python:*)` or `PowerShell(node:*... |
| `denialTracking.ts` | 45 | `DenialTrackingState`, `DENIAL_LIMITS`, `createDenialTrackingState`, `recordDenial`, `recordSuccess`, `shouldFallbackToPrompting` | 基础辅助逻辑；导出符号以 `DenialTrackingState, DENIAL_LIMITS, createDenialTrackingState, recordDenial` 为主，顶部注释说明：Denial tracking infrastructure for permission classifiers. Tracks consecutive denials and total denials to determine ... |
| `filesystem.ts` | 1777 | `DANGEROUS_FILES`, `DANGEROUS_DIRECTORIES`, `normalizeCaseForComparison`, `getClaudeSkillScope`, `relativePath`, `toPosixPath` | 基础辅助逻辑；导出符号以 `DANGEROUS_FILES, DANGEROUS_DIRECTORIES, normalizeCaseForComparison, getClaudeSkillScope` 为主，结合所在目录可判断其服务于 `src/utils/permissions` 这条功能线。 |
| `getNextPermissionMode.ts` | 101 | `getNextPermissionMode`, `cyclePermissionMode` | 权限相关逻辑；导出符号以 `getNextPermissionMode, cyclePermissionMode` 为主，顶部注释说明：Determines the next permission mode when cycling through modes with Shift+Tab. |
| `pathValidation.ts` | 485 | `FileOperationType`, `PathCheckResult`, `ResolvedPathCheckResult`, `formatDirectoryList`, `getGlobBaseDirectory`, `expandTilde` | 校验逻辑；导出符号以 `FileOperationType, PathCheckResult, ResolvedPathCheckResult, formatDirectoryList` 为主，结合所在目录可判断其服务于 `src/utils/permissions` 这条功能线。 |
| `permissionExplainer.ts` | 250 | `RiskLevel`, `PermissionExplanation`, `isPermissionExplainerEnabled`, `generatePermissionExplanation` | 权限相关逻辑；导出符号以 `RiskLevel, PermissionExplanation, isPermissionExplainerEnabled, generatePermissionExplanation` 为主，结合所在目录可判断其服务于 `src/utils/permissions` 这条功能线。 |
| `permissionRuleParser.ts` | 198 | `normalizeLegacyToolName`, `getLegacyToolNames`, `escapeRuleContent`, `unescapeRuleContent`, `permissionRuleValueFromString`, `permissionRuleValueToString` | 解析逻辑；导出符号以 `normalizeLegacyToolName, getLegacyToolNames, escapeRuleContent, unescapeRuleContent` 为主，顶部注释说明：Dead code elimination: ant-only tool names are conditionally required so |
| `permissionSetup.ts` | 1532 | `isDangerousBashPermission`, `isDangerousPowerShellPermission`, `isDangerousTaskPermission`, `DangerousPermissionInfo`, `findDangerousClassifierPermissions`, `isOverlyBroadBashAllowRule` | 权限相关逻辑；导出符号以 `isDangerousBashPermission, isDangerousPowerShellPermission, isDangerousTaskPermission, DangerousPermissionInfo` 为主，结合所在目录可判断其服务于 `src/utils/permissions` 这条功能线。 |
| `permissions.ts` | 1486 | `permissionRuleSourceDisplayString`, `getAllowRules`, `createPermissionRequestMessage`, `getDenyRules`, `getAskRules`, `toolAlwaysAllowedRule` | 权限相关逻辑；导出符号以 `permissionRuleSourceDisplayString, getAllowRules, createPermissionRequestMessage, getDenyRules` 为主，结合所在目录可判断其服务于 `src/utils/permissions` 这条功能线。 |
| `permissionsLoader.ts` | 296 | `shouldAllowManagedPermissionRulesOnly`, `shouldShowAlwaysAllowOptions`, `loadAllPermissionRulesFromDisk`, `getPermissionRulesForSource`, `PermissionRuleFromEditableSettings`, `deletePermissionRuleFromSettings` | 权限相关逻辑；导出符号以 `shouldAllowManagedPermissionRulesOnly, shouldShowAlwaysAllowOptions, loadAllPermissionRulesFromDisk, getPermissionRulesForSource` 为主，顶部注释说明：Returns true if allowManagedPermissionRulesOnly is enabled in managed settings (policySettings). When enabled, only p... |
| `shadowedRuleDetection.ts` | 234 | `ShadowType`, `UnreachableRule`, `DetectUnreachableRulesOptions`, `isSharedSettingSource`, `detectUnreachableRules` | 基础辅助逻辑；导出符号以 `ShadowType, UnreachableRule, DetectUnreachableRulesOptions, isSharedSettingSource` 为主，顶部注释说明：Type of shadowing that makes a rule unreachable |
| `shellRuleMatching.ts` | 228 | `ShellPermissionRule`, `permissionRuleExtractPrefix`, `hasWildcards`, `matchWildcardPattern`, `parsePermissionRule`, `suggestionForExactCommand` | 基础辅助逻辑；导出符号以 `ShellPermissionRule, permissionRuleExtractPrefix, hasWildcards, matchWildcardPattern` 为主，顶部注释说明：Shared permission rule matching utilities for shell tools. Extracts common logic for: - Parsing permission rules (exa... |
| `yoloClassifier.ts` | 1495 | `AutoModeRules`, `getDefaultExternalAutoModeRules`, `buildDefaultExternalSystemPrompt`, `getAutoModeClassifierErrorDumpPath`, `getAutoModeClassifierTranscript`, `YOLO_CLASSIFIER_TOOL_NAME` | 基础辅助逻辑；导出符号以 `AutoModeRules, getDefaultExternalAutoModeRules, buildDefaultExternalSystemPrompt, getAutoModeClassifierErrorDumpPath` 为主，结合所在目录可判断其服务于 `src/utils/permissions` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

