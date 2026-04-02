# 目录说明：`src/components/permissions`

## 目录定位
权限相关 UI 组件目录，负责不同工具、不同动作的批准/拒绝弹窗与规则视图。

## 目录快照
- 相对路径：`src/components/permissions`
- 直接文件数：15
- 直接子目录数：15
- 递归文件数：51
- 主要文件类型：`.tsx` x 12、`.ts` x 3

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils/permissions` (15)、`src/utils` (13)、`src` (11)、`src/services/analytics` (6)、`src/state` (5)、`src/keybindings` (4)、`utils/permissions` (3)
- 最常引用该目录的仓库内目录：`src/components/permissions/PowerShellPermissionRequest` (9)、`src/components/permissions/BashPermissionRequest` (9)、`src/components/permissions/FilePermissionDialog` (6)、`src/hooks` (6)、`src/components/permissions/SkillPermissionRequest` (5)、`src/components/permissions/WebFetchPermissionRequest` (5)、`src/components/permissions/AskUserQuestionPermissionRequest` (5)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `FallbackPermissionRequest.tsx` | 333 | `FallbackPermissionRequest` | 权限相关逻辑；导出符号以 `FallbackPermissionRequest` 为主，结合所在目录可判断其服务于 `src/components/permissions` 这条功能线。 |
| `PermissionDecisionDebugInfo.tsx` | 460 | `PermissionDecisionDebugInfo` | 权限相关逻辑；导出符号以 `PermissionDecisionDebugInfo` 为主，结合所在目录可判断其服务于 `src/components/permissions` 这条功能线。 |
| `PermissionDialog.tsx` | 72 | `PermissionDialog` | 对话框或弹窗组件；导出符号以 `PermissionDialog` 为主，结合所在目录可判断其服务于 `src/components/permissions` 这条功能线。 |
| `PermissionExplanation.tsx` | 272 | `usePermissionExplainerUI`, `PermissionExplainerContent` | 权限相关逻辑；导出符号以 `usePermissionExplainerUI, PermissionExplainerContent` 为主，结合所在目录可判断其服务于 `src/components/permissions` 这条功能线。 |
| `PermissionPrompt.tsx` | 336 | `FeedbackType`, `PermissionPromptOption`, `ToolAnalyticsContext`, `PermissionPromptProps`, `PermissionPrompt` | 提示词/提示模板定义；导出符号以 `FeedbackType, PermissionPromptOption, ToolAnalyticsContext, PermissionPromptProps` 为主，结合所在目录可判断其服务于 `src/components/permissions` 这条功能线。 |
| `PermissionRequest.tsx` | 217 | `PermissionRequestProps`, `ToolUseConfirm`, `PermissionRequest` | 权限相关逻辑；导出符号以 `PermissionRequestProps, ToolUseConfirm, PermissionRequest` 为主，结合所在目录可判断其服务于 `src/components/permissions` 这条功能线。 |
| `PermissionRequestTitle.tsx` | 66 | `PermissionRequestTitle` | 权限相关逻辑；导出符号以 `PermissionRequestTitle` 为主，结合所在目录可判断其服务于 `src/components/permissions` 这条功能线。 |
| `PermissionRuleExplanation.tsx` | 121 | `PermissionRuleExplanationProps`, `PermissionRuleExplanation` | 权限相关逻辑；导出符号以 `PermissionRuleExplanationProps, PermissionRuleExplanation` 为主，顶部注释说明：When set, reasonString is plain text rendered with this theme color instead of <Ansi>. |
| `SandboxPermissionRequest.tsx` | 163 | `SandboxPermissionRequestProps`, `SandboxPermissionRequest` | 权限相关逻辑；导出符号以 `SandboxPermissionRequestProps, SandboxPermissionRequest` 为主，结合所在目录可判断其服务于 `src/components/permissions` 这条功能线。 |
| `WorkerBadge.tsx` | 49 | `WorkerBadgeProps`, `WorkerBadge` | 界面组件或交互视图；导出符号以 `WorkerBadgeProps, WorkerBadge` 为主，顶部注释说明：Renders a colored badge showing the worker's name for permission prompts. Used to indicate which swarm worker is requ... |
| `WorkerPendingPermission.tsx` | 105 | `WorkerPendingPermission` | 权限相关逻辑；导出符号以 `WorkerPendingPermission` 为主，顶部注释说明：Visual indicator shown on workers while waiting for leader to approve a permission request. Displays the pending tool... |
| `hooks.ts` | 209 | `UnaryEvent`, `usePermissionRequestLogging` | hook 或 hook 执行逻辑；导出符号以 `UnaryEvent, usePermissionRequestLogging` 为主，结合所在目录可判断其服务于 `src/components/permissions` 这条功能线。 |
| `shellPermissionHelpers.tsx` | 164 | `generateShellSuggestionsLabel` | 辅助函数集合；导出符号以 `generateShellSuggestionsLabel` 为主，结合所在目录可判断其服务于 `src/components/permissions` 这条功能线。 |
| `useShellPermissionFeedback.ts` | 148 | `useShellPermissionFeedback` | 权限相关逻辑；导出符号以 `useShellPermissionFeedback` 为主，顶部注释说明：Shared feedback-mode state + handlers for shell permission dialogs (Bash, PowerShell). Encapsulates the yes/no input-... |
| `utils.ts` | 25 | `logUnaryPermissionEvent` | 通用辅助逻辑；导出符号以 `logUnaryPermissionEvent` 为主，结合所在目录可判断其服务于 `src/components/permissions` 这条功能线。 |

## 直接子目录说明
| 子目录 | 直接文件数 | 直接子目录数 | 说明 |
|---|---:|---:|---|
| [src/components/permissions/AskUserQuestionPermissionRequest](./src__components__permissions__AskUserQuestionPermissionRequest.md) | 7 | 0 | 该目录是 `src/components/permissions` 下的子模块，围绕 `AskUserQuestionPermissionRequest` 这一主题组织实现文件。 |
| [src/components/permissions/BashPermissionRequest](./src__components__permissions__BashPermissionRequest.md) | 2 | 0 | 该目录是 `src/components/permissions` 下的子模块，围绕 `BashPermissionRequest` 这一主题组织实现文件。 |
| [src/components/permissions/ComputerUseApproval](./src__components__permissions__ComputerUseApproval.md) | 1 | 0 | 该目录是 `src/components/permissions` 下的子模块，围绕 `ComputerUseApproval` 这一主题组织实现文件。 |
| [src/components/permissions/EnterPlanModePermissionRequest](./src__components__permissions__EnterPlanModePermissionRequest.md) | 1 | 0 | 该目录是 `src/components/permissions` 下的子模块，围绕 `EnterPlanModePermissionRequest` 这一主题组织实现文件。 |
| [src/components/permissions/ExitPlanModePermissionRequest](./src__components__permissions__ExitPlanModePermissionRequest.md) | 1 | 0 | 该目录是 `src/components/permissions` 下的子模块，围绕 `ExitPlanModePermissionRequest` 这一主题组织实现文件。 |
| [src/components/permissions/FileEditPermissionRequest](./src__components__permissions__FileEditPermissionRequest.md) | 1 | 0 | 该目录是 `src/components/permissions` 下的子模块，围绕 `FileEditPermissionRequest` 这一主题组织实现文件。 |
| [src/components/permissions/FilePermissionDialog](./src__components__permissions__FilePermissionDialog.md) | 5 | 0 | 该目录是 `src/components/permissions` 下的子模块，围绕 `FilePermissionDialog` 这一主题组织实现文件。 |
| [src/components/permissions/FileWritePermissionRequest](./src__components__permissions__FileWritePermissionRequest.md) | 2 | 0 | 该目录是 `src/components/permissions` 下的子模块，围绕 `FileWritePermissionRequest` 这一主题组织实现文件。 |
| [src/components/permissions/FilesystemPermissionRequest](./src__components__permissions__FilesystemPermissionRequest.md) | 1 | 0 | 该目录是 `src/components/permissions` 下的子模块，围绕 `FilesystemPermissionRequest` 这一主题组织实现文件。 |
| [src/components/permissions/NotebookEditPermissionRequest](./src__components__permissions__NotebookEditPermissionRequest.md) | 2 | 0 | 该目录是 `src/components/permissions` 下的子模块，围绕 `NotebookEditPermissionRequest` 这一主题组织实现文件。 |
| [src/components/permissions/PowerShellPermissionRequest](./src__components__permissions__PowerShellPermissionRequest.md) | 2 | 0 | 该目录是 `src/components/permissions` 下的子模块，围绕 `PowerShellPermissionRequest` 这一主题组织实现文件。 |
| [src/components/permissions/SedEditPermissionRequest](./src__components__permissions__SedEditPermissionRequest.md) | 1 | 0 | 该目录是 `src/components/permissions` 下的子模块，围绕 `SedEditPermissionRequest` 这一主题组织实现文件。 |
| [src/components/permissions/SkillPermissionRequest](./src__components__permissions__SkillPermissionRequest.md) | 1 | 0 | 该目录是 `src/components/permissions` 下的子模块，围绕 `SkillPermissionRequest` 这一主题组织实现文件。 |
| [src/components/permissions/WebFetchPermissionRequest](./src__components__permissions__WebFetchPermissionRequest.md) | 1 | 0 | 该目录是 `src/components/permissions` 下的子模块，围绕 `WebFetchPermissionRequest` 这一主题组织实现文件。 |
| [src/components/permissions/rules](./src__components__permissions__rules.md) | 8 | 0 | 该目录是 `src/components/permissions` 下的子模块，围绕 `rules` 这一主题组织实现文件。 |
