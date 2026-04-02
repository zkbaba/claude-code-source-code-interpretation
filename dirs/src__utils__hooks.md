# 目录说明：`src/utils/hooks`

## 目录定位
该目录主要放置 hooks，用于封装状态派生、副作用和复用交互逻辑。

## 目录快照
- 相对路径：`src/utils/hooks`
- 直接文件数：17
- 直接子目录数：0
- 递归文件数：17
- 主要文件类型：`.ts` x 17

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (56)、`src/utils/settings` (15)、`entrypoints` (9)、`src` (8)、`src/types` (6)、`src/services/analytics` (4)、`src/bootstrap` (4)
- 最常引用该目录的仓库内目录：`src/utils` (14)、`src/components/hooks` (5)、`src` (4)、`src/services/PromptSuggestion` (2)、`src/state` (2)、`src/tools/AgentTool` (2)、`src/hooks` (2)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `AsyncHookRegistry.ts` | 309 | `PendingAsyncHook`, `registerPendingAsyncHook`, `getPendingAsyncHooks`, `checkForAsyncHookResponses`, `removeDeliveredAsyncHooks`, `finalizePendingAsyncHooks` | hook 或 hook 执行逻辑；导出符号以 `PendingAsyncHook, registerPendingAsyncHook, getPendingAsyncHooks, checkForAsyncHookResponses` 为主，结合所在目录可判断其服务于 `src/utils/hooks` 这条功能线。 |
| `apiQueryHookHelper.ts` | 141 | `ApiQueryHookContext`, `ApiQueryHookConfig`, `ApiQueryResult`, `createApiQueryHook` | 辅助函数集合；导出符号以 `ApiQueryHookContext, ApiQueryHookConfig, ApiQueryResult, createApiQueryHook` 为主，结合所在目录可判断其服务于 `src/utils/hooks` 这条功能线。 |
| `execAgentHook.ts` | 339 | `execAgentHook` | hook 或 hook 执行逻辑；导出符号以 `execAgentHook` 为主，结合所在目录可判断其服务于 `src/utils/hooks` 这条功能线。 |
| `execHttpHook.ts` | 242 | `execHttpHook` | hook 或 hook 执行逻辑；导出符号以 `execHttpHook` 为主，顶部注释说明：Import as namespace so spyOn works in tests (direct imports bypass spies) |
| `execPromptHook.ts` | 211 | `execPromptHook` | 提示词/提示模板定义；导出符号以 `execPromptHook` 为主，顶部注释说明：Execute a prompt-based hook using an LLM |
| `fileChangedWatcher.ts` | 191 | `setEnvHookNotifier`, `initializeFileChangedWatcher`, `updateWatchPaths`, `onCwdChangedForHooks`, `resetFileChangedWatcherForTesting` | 基础辅助逻辑；导出符号以 `setEnvHookNotifier, initializeFileChangedWatcher, updateWatchPaths, onCwdChangedForHooks` 为主，结合所在目录可判断其服务于 `src/utils/hooks` 这条功能线。 |
| `hookEvents.ts` | 192 | `HookStartedEvent`, `HookProgressEvent`, `HookResponseEvent`, `HookExecutionEvent`, `HookEventHandler`, `registerHookEventHandler` | hook 或 hook 执行逻辑；导出符号以 `HookStartedEvent, HookProgressEvent, HookResponseEvent, HookExecutionEvent` 为主，顶部注释说明：Hook event system for broadcasting hook execution events. This module provides a generic event system that is separat... |
| `hookHelpers.ts` | 83 | `hookResponseSchema`, `addArgumentsToPrompt`, `createStructuredOutputTool`, `registerStructuredOutputEnforcement` | 辅助函数集合；导出符号以 `hookResponseSchema, addArgumentsToPrompt, createStructuredOutputTool, registerStructuredOutputEnforcement` 为主，顶部注释说明：Schema for hook responses (shared by prompt and agent hooks) |
| `hooksConfigManager.ts` | 400 | `MatcherMetadata`, `HookEventMetadata`, `getHookEventMetadata`, `groupHooksByEventAndMatcher`, `getSortedMatchersForEvent`, `getHooksForMatcher` | 配置读取或配置定义；导出符号以 `MatcherMetadata, HookEventMetadata, getHookEventMetadata, groupHooksByEventAndMatcher` 为主，结合所在目录可判断其服务于 `src/utils/hooks` 这条功能线。 |
| `hooksConfigSnapshot.ts` | 133 | `shouldAllowManagedHooksOnly`, `shouldDisableAllHooksIncludingManaged`, `captureHooksConfigSnapshot`, `updateHooksConfigSnapshot`, `getHooksConfigFromSnapshot`, `resetHooksConfigSnapshot` | 配置读取或配置定义；导出符号以 `shouldAllowManagedHooksOnly, shouldDisableAllHooksIncludingManaged, captureHooksConfigSnapshot, updateHooksConfigSnapshot` 为主，顶部注释说明：Import as module object so spyOn works in tests (direct imports bypass spies) |
| `hooksSettings.ts` | 271 | `HookSource`, `IndividualHookConfig`, `isHookEqual`, `getHookDisplayText`, `getAllHooks`, `getHooksForEvent` | hook 或 hook 执行逻辑；导出符号以 `HookSource, IndividualHookConfig, isHookEqual, getHookDisplayText` 为主，顶部注释说明：Check if two hooks are equal (comparing only command/prompt content, not timeout) |
| `postSamplingHooks.ts` | 70 | `REPLHookContext`, `PostSamplingHook`, `registerPostSamplingHook`, `clearPostSamplingHooks`, `executePostSamplingHooks` | hook 或 hook 执行逻辑；导出符号以 `REPLHookContext, PostSamplingHook, registerPostSamplingHook, clearPostSamplingHooks` 为主，顶部注释说明：Post-sampling hook - not exposed in settings.json config (yet), only used programmatically |
| `registerFrontmatterHooks.ts` | 67 | `registerFrontmatterHooks` | hook 或 hook 执行逻辑；导出符号以 `registerFrontmatterHooks` 为主，顶部注释说明：Register hooks from frontmatter (agent or skill) into session-scoped hooks. These hooks will be active for the durati... |
| `registerSkillHooks.ts` | 64 | `registerSkillHooks` | hook 或 hook 执行逻辑；导出符号以 `registerSkillHooks` 为主，顶部注释说明：Registers hooks from a skill's frontmatter as session hooks. Hooks are registered as session-scoped hooks that persis... |
| `sessionHooks.ts` | 447 | `FunctionHookCallback`, `FunctionHook`, `SessionStore`, `SessionHooksState`, `addSessionHook`, `addFunctionHook` | hook 或 hook 执行逻辑；导出符号以 `FunctionHookCallback, FunctionHook, SessionStore, SessionHooksState` 为主，顶部注释说明：Function hook callback - returns true if check passes, false to block |
| `skillImprovement.ts` | 267 | `SkillUpdate`, `initSkillImprovement`, `applySkillImprovement` | 基础辅助逻辑；导出符号以 `SkillUpdate, initSkillImprovement, applySkillImprovement` 为主，结合所在目录可判断其服务于 `src/utils/hooks` 这条功能线。 |
| `ssrfGuard.ts` | 294 | `isBlockedAddress`, `ssrfGuardedLookup` | 基础辅助逻辑；导出符号以 `isBlockedAddress, ssrfGuardedLookup` 为主，顶部注释说明：SSRF guard for HTTP hooks. Blocks private, link-local, and other non-routable address ranges to prevent project-confi... |

## 直接子目录说明
该目录没有直接子目录。

