# 目录说明：`src/hooks`

## 目录定位
React/Ink hooks 目录，封装状态派生、通知、权限与界面行为逻辑。

## 目录快照
- 相对路径：`src/hooks`
- 直接文件数：83
- 直接子目录数：2
- 递归文件数：104
- 主要文件类型：`.ts` x 68、`.tsx` x 15

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (142)、`src` (38)、`src/types` (29)、`src/state` (24)、`src/context` (16)、`src/keybindings` (15)、`src/utils/plugins` (14)、`src/services/analytics` (13)
- 最常引用该目录的仓库内目录：`src/components` (50)、`src/screens` (41)、`src/components/PromptInput` (26)、`src/components/tasks` (7)、`src/components/design-system` (6)、`src/components/permissions/AskUserQuestionPermissionRequest` (6)、`src/utils` (6)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `fileSuggestions.ts` | 811 | `onIndexBuildComplete`, `clearFileSuggestionCaches`, `pathListSignature`, `getDirectoryNames`, `getDirectoryNamesAsync`, `getPathsForSuggestions` | 功能实现文件；导出符号以 `onIndexBuildComplete, clearFileSuggestionCaches, pathListSignature, getDirectoryNames` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `renderPlaceholder.ts` | 51 | `renderPlaceholder` | 功能实现文件；导出符号以 `renderPlaceholder` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `unifiedSuggestions.ts` | 202 | `generateUnifiedSuggestions` | 功能实现文件；导出符号以 `generateUnifiedSuggestions` 为主，顶部注释说明：Creates a unified suggestion item from a source |
| `useAfterFirstRender.ts` | 17 | `useAfterFirstRender` | 功能实现文件；导出符号以 `useAfterFirstRender` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useApiKeyVerification.ts` | 84 | `VerificationStatus`, `ApiKeyVerificationResult`, `useApiKeyVerification` | 远程 API 调用封装；导出符号以 `VerificationStatus, ApiKeyVerificationResult, useApiKeyVerification` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useArrowKeyHistory.tsx` | 229 | `HistoryMode`, `useArrowKeyHistory` | 界面组件或交互视图；导出符号以 `HistoryMode, useArrowKeyHistory` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useAssistantHistory.ts` | 250 | `useAssistantHistory` | 功能实现文件；导出符号以 `useAssistantHistory` 为主，顶部注释说明：Gated on viewerOnly — non-viewer sessions have no remote history to page. |
| `useAwaySummary.ts` | 125 | `useAwaySummary` | 功能实现文件；导出符号以 `useAwaySummary` 为主，顶部注释说明：Appends a "while you were away" summary message after the terminal has been blurred for 5 minutes. Fires only when (a... |
| `useBackgroundTaskNavigation.ts` | 251 | `useBackgroundTaskNavigation` | 功能实现文件；导出符号以 `useBackgroundTaskNavigation` 为主，顶部注释说明：eslint-disable-next-line custom-rules/prefer-use-keybindings -- backward-compat bridge until REPL wires handleKeyDown... |
| `useBlink.ts` | 34 | `useBlink` | 功能实现文件；导出符号以 `useBlink` 为主，顶部注释说明：Hook for synchronized blinking animations that pause when offscreen. Returns a ref to attach to the animated element ... |
| `useCanUseTool.tsx` | 204 | `CanUseToolFn` | 工具实现或工具适配层；导出符号以 `CanUseToolFn` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useCancelRequest.ts` | 276 | `CancelRequestHandler` | 功能实现文件；导出符号以 `CancelRequestHandler` 为主，顶部注释说明：CancelRequestHandler component for handling cancel/escape keybinding. Must be rendered inside KeybindingSetup to have... |
| `useChromeExtensionNotification.tsx` | 50 | `useChromeExtensionNotification` | 界面组件或交互视图；导出符号以 `useChromeExtensionNotification` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useClaudeCodeHintRecommendation.tsx` | 129 | `useClaudeCodeHintRecommendation` | 界面组件或交互视图；导出符号以 `useClaudeCodeHintRecommendation` 为主，顶部注释说明：Surfaces plugin-install prompts driven by `<claude-code-hint />` tags that CLIs/SDKs emit to stderr. See docs/claude-... |
| `useClipboardImageHint.ts` | 77 | `useClipboardImageHint` | 功能实现文件；导出符号以 `useClipboardImageHint` 为主，顶部注释说明：Small debounce to batch rapid focus changes |
| `useCommandKeybindings.tsx` | 108 | `CommandKeybindingHandlers` | 命令实现或命令适配层；导出符号以 `CommandKeybindingHandlers` 为主，顶部注释说明：Component that registers keybinding handlers for command bindings. Must be rendered inside KeybindingSetup to have ac... |
| `useCommandQueue.ts` | 15 | `useCommandQueue` | 命令实现或命令适配层；导出符号以 `useCommandQueue` 为主，顶部注释说明：React hook to subscribe to the unified command queue. Returns a frozen array that only changes reference on mutation.... |
| `useCopyOnSelect.ts` | 98 | `useCopyOnSelect`, `useSelectionBgColor` | 功能实现文件；导出符号以 `useCopyOnSelect, useSelectionBgColor` 为主，顶部注释说明：Auto-copy the selection to the clipboard when the user finishes dragging (mouse-up with a non-empty selection) or mul... |
| `useDeferredHookMessages.ts` | 46 | `useDeferredHookMessages` | hook 或 hook 执行逻辑；导出符号以 `useDeferredHookMessages` 为主，顶部注释说明：Manages deferred SessionStart hook messages so the REPL can render immediately instead of blocking on hook execution ... |
| `useDiffData.ts` | 110 | `DiffFile`, `DiffData`, `useDiffData` | 功能实现文件；导出符号以 `DiffFile, DiffData, useDiffData` 为主，顶部注释说明：Hook to fetch current git diff data on demand. Fetches both stats and hunks when component mounts. |
| `useDiffInIDE.ts` | 379 | `useDiffInIDE`, `computeEditsFromContents` | 功能实现文件；导出符号以 `useDiffInIDE, computeEditsFromContents` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useDirectConnect.ts` | 229 | `useDirectConnect` | 功能实现文件；导出符号以 `useDirectConnect` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useDoublePress.ts` | 62 | `DOUBLE_PRESS_TIMEOUT_MS`, `useDoublePress` | 功能实现文件；导出符号以 `DOUBLE_PRESS_TIMEOUT_MS, useDoublePress` 为主，顶部注释说明：Creates a function that calls one function on the first call and another |
| `useDynamicConfig.ts` | 22 | `useDynamicConfig` | 配置读取或配置定义；导出符号以 `useDynamicConfig` 为主，顶部注释说明：React hook for dynamic config values. Returns the default value initially, then updates when the config is fetched. |
| `useElapsedTime.ts` | 37 | `useElapsedTime` | 功能实现文件；导出符号以 `useElapsedTime` 为主，顶部注释说明：Hook that returns formatted elapsed time since startTime. Uses useSyncExternalStore with interval-based updates for e... |
| `useExitOnCtrlCD.ts` | 95 | `ExitState`, `useExitOnCtrlCD` | 功能实现文件；导出符号以 `ExitState, useExitOnCtrlCD` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useExitOnCtrlCDWithKeybindings.ts` | 24 | `useExitOnCtrlCDWithKeybindings` | 功能实现文件；导出符号以 `useExitOnCtrlCDWithKeybindings` 为主，顶部注释说明：Convenience hook that wires up useExitOnCtrlCD with useKeybindings. This is the standard way to use useExitOnCtrlCD i... |
| `useFileHistorySnapshotInit.ts` | 25 | `useFileHistorySnapshotInit` | 功能实现文件；导出符号以 `useFileHistorySnapshotInit` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useGlobalKeybindings.tsx` | 249 | `GlobalKeybindingHandlers` | 界面组件或交互视图；导出符号以 `GlobalKeybindingHandlers` 为主，顶部注释说明：Component that registers global keybinding handlers. Must be rendered inside KeybindingSetup to have access to the ke... |
| `useHistorySearch.ts` | 303 | `useHistorySearch` | 功能实现文件；导出符号以 `useHistorySearch` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useIDEIntegration.tsx` | 70 | `useIDEIntegration` | 界面组件或交互视图；导出符号以 `useIDEIntegration` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useIdeAtMentioned.ts` | 76 | `IDEAtMentioned`, `useIdeAtMentioned` | 功能实现文件；导出符号以 `IDEAtMentioned, useIdeAtMentioned` 为主，顶部注释说明：A hook that tracks IDE at-mention notifications by directly registering with MCP client notification handlers, |
| `useIdeConnectionStatus.ts` | 33 | `IdeStatus`, `useIdeConnectionStatus` | 功能实现文件；导出符号以 `IdeStatus, useIdeConnectionStatus` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useIdeLogging.ts` | 41 | `useIdeLogging` | 功能实现文件；导出符号以 `useIdeLogging` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useIdeSelection.ts` | 150 | `SelectionPoint`, `SelectionData`, `IDESelection`, `useIdeSelection` | 功能实现文件；导出符号以 `SelectionPoint, SelectionData, IDESelection, useIdeSelection` 为主，顶部注释说明：A hook that tracks IDE text selection information by directly registering with MCP client notification handlers |
| `useInboxPoller.ts` | 969 | `useInboxPoller` | 功能实现文件；导出符号以 `useInboxPoller` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useInputBuffer.ts` | 132 | `BufferEntry`, `UseInputBufferProps`, `UseInputBufferResult`, `useInputBuffer` | 功能实现文件；导出符号以 `BufferEntry, UseInputBufferProps, UseInputBufferResult, useInputBuffer` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useIssueFlagBanner.ts` | 133 | `isSessionContainerCompatible`, `hasFrictionSignal`, `useIssueFlagBanner` | 功能实现文件；导出符号以 `isSessionContainerCompatible, hasFrictionSignal, useIssueFlagBanner` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useLogMessages.ts` | 119 | `useLogMessages` | 功能实现文件；导出符号以 `useLogMessages` 为主，顶部注释说明：Hook that logs messages to the transcript conversation ID that only changes when a new conversation is started. @para... |
| `useLspPluginRecommendation.tsx` | 194 | `LspRecommendationState`, `useLspPluginRecommendation` | 界面组件或交互视图；导出符号以 `LspRecommendationState, useLspPluginRecommendation` 为主，顶部注释说明：Hook for LSP plugin recommendations Detects file edits and recommends LSP plugins when: - File extension matches an L... |
| `useMailboxBridge.ts` | 21 | `useMailboxBridge` | 功能实现文件；导出符号以 `useMailboxBridge` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useMainLoopModel.ts` | 34 | `useMainLoopModel` | 主入口或启动流程；导出符号以 `useMainLoopModel` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useManagePlugins.ts` | 304 | `useManagePlugins` | 功能实现文件；导出符号以 `useManagePlugins` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useMemoryUsage.ts` | 39 | `MemoryUsageStatus`, `MemoryUsageInfo`, `useMemoryUsage` | 功能实现文件；导出符号以 `MemoryUsageStatus, MemoryUsageInfo, useMemoryUsage` 为主，顶部注释说明：Hook to monitor Node.js process memory usage. Polls every 10 seconds; returns null while status is 'normal'. |
| `useMergedClients.ts` | 23 | `mergeClients`, `useMergedClients` | 功能实现文件；导出符号以 `mergeClients, useMergedClients` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useMergedCommands.ts` | 15 | `useMergedCommands` | 命令实现或命令适配层；导出符号以 `useMergedCommands` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useMergedTools.ts` | 44 | `useMergedTools` | 工具实现或工具适配层；导出符号以 `useMergedTools` 为主，顶部注释说明：biome-ignore-all assist/source/organizeImports: ANT-ONLY import markers must not be reordered |
| `useMinDisplayTime.ts` | 35 | `useMinDisplayTime` | 功能实现文件；导出符号以 `useMinDisplayTime` 为主，顶部注释说明：Throttles a value so each distinct value stays visible for at least `minMs`. Prevents fast-cycling progress text from... |
| `useNotifyAfterTimeout.ts` | 65 | `DEFAULT_INTERACTION_THRESHOLD_MS`, `useNotifyAfterTimeout` | 功能实现文件；导出符号以 `DEFAULT_INTERACTION_THRESHOLD_MS, useNotifyAfterTimeout` 为主，顶部注释说明：The time threshold in milliseconds for considering an interaction "recent" (6 seconds) |
| `useOfficialMarketplaceNotification.tsx` | 48 | `useOfficialMarketplaceNotification` | 界面组件或交互视图；导出符号以 `useOfficialMarketplaceNotification` 为主，顶部注释说明：Hook that handles official marketplace auto-installation and shows notifications for success/failure in the bottom ri... |
| `usePasteHandler.ts` | 285 | `usePasteHandler` | 功能实现文件；导出符号以 `usePasteHandler` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `usePluginRecommendationBase.tsx` | 105 | `usePluginRecommendationBase`, `installPluginAndNotify` | 界面组件或交互视图；导出符号以 `usePluginRecommendationBase, installPluginAndNotify` 为主，顶部注释说明：Shared state machine + install helper for plugin-recommendation hooks (LSP, claude-code-hint). Centralizes the gate c... |
| `usePrStatus.ts` | 106 | `PrStatusState`, `usePrStatus` | 功能实现文件；导出符号以 `PrStatusState, usePrStatus` 为主，顶部注释说明：Polls PR review status every 60s while the session is active. When no interaction is detected for 60 minutes, the loo... |
| `usePromptSuggestion.ts` | 177 | `usePromptSuggestion` | 提示词/提示模板定义；导出符号以 `usePromptSuggestion` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `usePromptsFromClaudeInChrome.tsx` | 71 | `usePromptsFromClaudeInChrome` | 提示词/提示模板定义；导出符号以 `usePromptsFromClaudeInChrome` 为主，顶部注释说明：A hook that listens for prompt notifications from the Claude for Chrome extension, enqueues them as user prompts, and... |
| `useQueueProcessor.ts` | 68 | `useQueueProcessor` | 功能实现文件；导出符号以 `useQueueProcessor` 为主，顶部注释说明：Hook that processes queued commands when conditions are met. Uses a single unified command queue (module-level store)... |
| `useRemoteSession.ts` | 605 | `useRemoteSession` | 功能实现文件；导出符号以 `useRemoteSession` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useReplBridge.tsx` | 723 | `BRIDGE_FAILURE_DISMISS_MS`, `useReplBridge` | 界面组件或交互视图；导出符号以 `BRIDGE_FAILURE_DISMISS_MS, useReplBridge` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useSSHSession.ts` | 241 | `useSSHSession` | 功能实现文件；导出符号以 `useSSHSession` 为主，顶部注释说明：REPL integration hook for `claude ssh` sessions. Sibling to useDirectConnect — same shape (isRemoteMode/sendMessage/ ... |
| `useScheduledTasks.ts` | 139 | `useScheduledTasks` | 功能实现文件；导出符号以 `useScheduledTasks` 为主，顶部注释说明：When true, bypasses the isLoading gate so tasks can enqueue while a query is streaming rather than deferring to the n... |
| `useSearchInput.ts` | 364 | `useSearchInput` | 功能实现文件；导出符号以 `useSearchInput` 为主，顶部注释说明：eslint-disable-next-line custom-rules/prefer-use-keybindings -- backward-compat bridge until consumers wire handleKey... |
| `useSessionBackgrounding.ts` | 158 | `useSessionBackgrounding` | 功能实现文件；导出符号以 `useSessionBackgrounding` 为主，顶部注释说明：Hook for managing session backgrounding (Ctrl+B to background/foreground sessions). Handles: - Calling onBackgroundQu... |
| `useSettings.ts` | 17 | `ReadonlySettings`, `useSettings` | 功能实现文件；导出符号以 `ReadonlySettings, useSettings` 为主，顶部注释说明：Settings type as stored in AppState (DeepImmutable wrapped). Use this type when you need to annotate variables that h... |
| `useSettingsChange.ts` | 25 | `useSettingsChange` | 功能实现文件；导出符号以 `useSettingsChange` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useSkillImprovementSurvey.ts` | 105 | `useSkillImprovementSurvey` | 功能实现文件；导出符号以 `useSkillImprovementSurvey` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useSkillsChange.ts` | 62 | `useSkillsChange` | 功能实现文件；导出符号以 `useSkillsChange` 为主，顶部注释说明：Keep the commands list fresh across two triggers: 1. Skill file changes (watcher) — full cache clear + disk re-scan, ... |
| `useSwarmInitialization.ts` | 81 | `useSwarmInitialization` | 功能实现文件；导出符号以 `useSwarmInitialization` 为主，顶部注释说明：Swarm Initialization Hook Initializes swarm features: teammate hooks and context. Handles both fresh spawns and resum... |
| `useSwarmPermissionPoller.ts` | 330 | `PermissionResponseCallback`, `registerPermissionCallback`, `unregisterPermissionCallback`, `hasPermissionCallback`, `clearAllPendingCallbacks`, `processMailboxPermissionResponse` | 权限相关逻辑；导出符号以 `PermissionResponseCallback, registerPermissionCallback, unregisterPermissionCallback, hasPermissionCallback` 为主，顶部注释说明：Swarm Permission Poller Hook This hook polls for permission responses from the team leader when running as a worker a... |
| `useTaskListWatcher.ts` | 221 | `useTaskListWatcher` | 功能实现文件；导出符号以 `useTaskListWatcher` 为主，顶部注释说明：When undefined, the hook does nothing. The task list id is also used as the agent ID. |
| `useTasksV2.ts` | 250 | `useTasksV2`, `useTasksV2WithCollapseEffect` | 功能实现文件；导出符号以 `useTasksV2, useTasksV2WithCollapseEffect` 为主，顶部注释说明：Singleton store for the TodoV2 task list. Owns the file watcher, timers, and cached task list. Multiple hook instance... |
| `useTeammateViewAutoExit.ts` | 63 | `useTeammateViewAutoExit` | 功能实现文件；导出符号以 `useTeammateViewAutoExit` 为主，顶部注释说明：Auto-exits teammate viewing mode when the viewed teammate is killed or encounters an error. Users stay viewing comple... |
| `useTeleportResume.tsx` | 85 | `TeleportResumeError`, `TeleportSource`, `useTeleportResume` | 界面组件或交互视图；导出符号以 `TeleportResumeError, TeleportSource, useTeleportResume` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useTerminalSize.ts` | 15 | `useTerminalSize` | 功能实现文件；导出符号以 `useTerminalSize` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useTextInput.ts` | 529 | `UseTextInputProps`, `useTextInput` | 功能实现文件；导出符号以 `UseTextInputProps, useTextInput` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useTimeout.ts` | 14 | `useTimeout` | 功能实现文件；导出符号以 `useTimeout` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useTurnDiffs.ts` | 213 | `TurnFileDiff`, `TurnDiff`, `useTurnDiffs` | 功能实现文件；导出符号以 `TurnFileDiff, TurnDiff, useTurnDiffs` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useTypeahead.tsx` | 1385 | `extractSearchToken`, `formatReplacementValue`, `applyShellSuggestion`, `applyDirectorySuggestion`, `extractCompletionToken`, `useTypeahead` | 界面组件或交互视图；导出符号以 `extractSearchToken, formatReplacementValue, applyShellSuggestion, applyDirectorySuggestion` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useUpdateNotification.ts` | 34 | `getSemverPart`, `shouldShowUpdateNotification`, `useUpdateNotification` | 功能实现文件；导出符号以 `getSemverPart, shouldShowUpdateNotification, useUpdateNotification` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useVimInput.ts` | 316 | `useVimInput` | 功能实现文件；导出符号以 `useVimInput` 为主，结合所在目录可判断其服务于 `src/hooks` 这条功能线。 |
| `useVirtualScroll.ts` | 721 | `VirtualScrollResult`, `useVirtualScroll` | 功能实现文件；导出符号以 `VirtualScrollResult, useVirtualScroll` 为主，顶部注释说明：Estimated height (rows) for items not yet measured. Intentionally LOW: overestimating causes blank space (we stop mou... |
| `useVoice.ts` | 1144 | `normalizeLanguageForSTT`, `FIRST_PRESS_FALLBACK_MS`, `computeLevel`, `useVoice` | 功能实现文件；导出符号以 `normalizeLanguageForSTT, FIRST_PRESS_FALLBACK_MS, computeLevel, useVoice` 为主，顶部注释说明：React hook for hold-to-talk voice input using Anthropic voice_stream STT. |
| `useVoiceEnabled.ts` | 25 | `useVoiceEnabled` | 功能实现文件；导出符号以 `useVoiceEnabled` 为主，顶部注释说明：Combines user intent (settings.voiceEnabled) with auth + GB kill-switch. Only the auth half is memoized on authVersio... |
| `useVoiceIntegration.tsx` | 677 | `useVoiceIntegration`, `useVoiceKeybindingHandler`, `VoiceKeybindingHandler` | 界面组件或交互视图；导出符号以 `useVoiceIntegration, useVoiceKeybindingHandler, VoiceKeybindingHandler` 为主，顶部注释说明：eslint-disable-next-line custom-rules/prefer-use-keybindings -- backward-compat bridge until REPL wires handleKeyDown... |

## 直接子目录说明
| 子目录 | 直接文件数 | 直接子目录数 | 说明 |
|---|---:|---:|---|
| [src/hooks/notifs](./src__hooks__notifs.md) | 16 | 0 | 该目录是 `src/hooks` 下的子模块，围绕 `notifs` 这一主题组织实现文件。 |
| [src/hooks/toolPermission](./src__hooks__toolPermission.md) | 2 | 1 | 该目录是 `src/hooks` 下的子模块，围绕 `toolPermission` 这一主题组织实现文件。 |
