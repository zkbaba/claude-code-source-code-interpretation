# 目录说明：`src/components/messages`

## 目录定位
该目录是 `src/components` 下的子模块，围绕 `messages` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/components/messages`
- 直接文件数：33
- 直接子目录数：1
- 递归文件数：41
- 主要文件类型：`.tsx` x 31、`.ts` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (45)、`src/components` (42)、`src` (30)、`src/constants` (15)、`utils` (10)、`src/types` (7)、`src/state` (4)
- 最常引用该目录的仓库内目录：`src/components` (17)、`src/components/messages/UserToolResultMessage` (1)、`src/components/tasks` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `AdvisorMessage.tsx` | 158 | `AdvisorMessage` | 界面组件或交互视图；导出符号以 `AdvisorMessage` 为主，结合所在目录可判断其服务于 `src/components/messages` 这条功能线。 |
| `AssistantRedactedThinkingMessage.tsx` | 31 | `AssistantRedactedThinkingMessage` | 界面组件或交互视图；导出符号以 `AssistantRedactedThinkingMessage` 为主，结合所在目录可判断其服务于 `src/components/messages` 这条功能线。 |
| `AssistantTextMessage.tsx` | 270 | `AssistantTextMessage` | 界面组件或交互视图；导出符号以 `AssistantTextMessage` 为主，结合所在目录可判断其服务于 `src/components/messages` 这条功能线。 |
| `AssistantThinkingMessage.tsx` | 86 | `AssistantThinkingMessage` | 界面组件或交互视图；导出符号以 `AssistantThinkingMessage` 为主，顶部注释说明：Accept either full ThinkingBlock/ThinkingBlockParam or a minimal shape with just type and thinking |
| `AssistantToolUseMessage.tsx` | 368 | `AssistantToolUseMessage` | 工具实现或工具适配层；导出符号以 `AssistantToolUseMessage` 为主，结合所在目录可判断其服务于 `src/components/messages` 这条功能线。 |
| `AttachmentMessage.tsx` | 536 | `AttachmentMessage` | 界面组件或交互视图；导出符号以 `AttachmentMessage` 为主，顶部注释说明：biome-ignore-all assist/source/organizeImports: ANT-ONLY import markers must not be reordered |
| `CollapsedReadSearchContent.tsx` | 484 | `CollapsedReadSearchContent` | 界面组件或交互视图；导出符号以 `CollapsedReadSearchContent` 为主，结合所在目录可判断其服务于 `src/components/messages` 这条功能线。 |
| `CompactBoundaryMessage.tsx` | 18 | `CompactBoundaryMessage` | 界面组件或交互视图；导出符号以 `CompactBoundaryMessage` 为主，结合所在目录可判断其服务于 `src/components/messages` 这条功能线。 |
| `GroupedToolUseContent.tsx` | 58 | `GroupedToolUseContent` | 工具实现或工具适配层；导出符号以 `GroupedToolUseContent` 为主，结合所在目录可判断其服务于 `src/components/messages` 这条功能线。 |
| `HighlightedThinkingText.tsx` | 162 | `HighlightedThinkingText` | 界面组件或交互视图；导出符号以 `HighlightedThinkingText` 为主，结合所在目录可判断其服务于 `src/components/messages` 这条功能线。 |
| `HookProgressMessage.tsx` | 116 | `HookProgressMessage` | hook 或 hook 执行逻辑；导出符号以 `HookProgressMessage` 为主，结合所在目录可判断其服务于 `src/components/messages` 这条功能线。 |
| `PlanApprovalMessage.tsx` | 222 | `PlanApprovalRequestDisplay`, `PlanApprovalResponseDisplay`, `tryRenderPlanApprovalMessage`, `formatTeammateMessageContent` | 界面组件或交互视图；导出符号以 `PlanApprovalRequestDisplay, PlanApprovalResponseDisplay, tryRenderPlanApprovalMessage, formatTeammateMessageContent` 为主，顶部注释说明：Renders a plan approval request with a planMode-colored border, showing the plan content and instructions for approvi... |
| `RateLimitMessage.tsx` | 161 | `getUpsellMessage`, `RateLimitMessage` | 界面组件或交互视图；导出符号以 `getUpsellMessage, RateLimitMessage` 为主，结合所在目录可判断其服务于 `src/components/messages` 这条功能线。 |
| `ShutdownMessage.tsx` | 132 | `ShutdownRequestDisplay`, `ShutdownRejectedDisplay`, `tryRenderShutdownMessage`, `getShutdownMessageSummary` | 界面组件或交互视图；导出符号以 `ShutdownRequestDisplay, ShutdownRejectedDisplay, tryRenderShutdownMessage, getShutdownMessageSummary` 为主，顶部注释说明：Renders a shutdown request with a warning-colored border. |
| `SystemAPIErrorMessage.tsx` | 141 | `SystemAPIErrorMessage` | 远程 API 调用封装；导出符号以 `SystemAPIErrorMessage` 为主，结合所在目录可判断其服务于 `src/components/messages` 这条功能线。 |
| `SystemTextMessage.tsx` | 827 | `SystemTextMessage` | 界面组件或交互视图；导出符号以 `SystemTextMessage` 为主，顶部注释说明：biome-ignore-all assist/source/organizeImports: ANT-ONLY import markers must not be reordered |
| `TaskAssignmentMessage.tsx` | 76 | `TaskAssignmentDisplay`, `tryRenderTaskAssignmentMessage`, `getTaskAssignmentSummary` | 界面组件或交互视图；导出符号以 `TaskAssignmentDisplay, tryRenderTaskAssignmentMessage, getTaskAssignmentSummary` 为主，顶部注释说明：Renders a task assignment with a cyan border (team-related color). |
| `UserAgentNotificationMessage.tsx` | 83 | `UserAgentNotificationMessage` | 界面组件或交互视图；导出符号以 `UserAgentNotificationMessage` 为主，结合所在目录可判断其服务于 `src/components/messages` 这条功能线。 |
| `UserBashInputMessage.tsx` | 58 | `UserBashInputMessage` | 界面组件或交互视图；导出符号以 `UserBashInputMessage` 为主，结合所在目录可判断其服务于 `src/components/messages` 这条功能线。 |
| `UserBashOutputMessage.tsx` | 54 | `UserBashOutputMessage` | 界面组件或交互视图；导出符号以 `UserBashOutputMessage` 为主，结合所在目录可判断其服务于 `src/components/messages` 这条功能线。 |
| `UserChannelMessage.tsx` | 137 | `UserChannelMessage` | 界面组件或交互视图；导出符号以 `UserChannelMessage` 为主，结合所在目录可判断其服务于 `src/components/messages` 这条功能线。 |
| `UserCommandMessage.tsx` | 108 | `UserCommandMessage` | 命令实现或命令适配层；导出符号以 `UserCommandMessage` 为主，结合所在目录可判断其服务于 `src/components/messages` 这条功能线。 |
| `UserImageMessage.tsx` | 59 | `UserImageMessage` | 界面组件或交互视图；导出符号以 `UserImageMessage` 为主，顶部注释说明：Renders an image attachment in user messages. Shows as a clickable link if the image is stored and terminal supports ... |
| `UserLocalCommandOutputMessage.tsx` | 167 | `UserLocalCommandOutputMessage` | 命令实现或命令适配层；导出符号以 `UserLocalCommandOutputMessage` 为主，结合所在目录可判断其服务于 `src/components/messages` 这条功能线。 |
| `UserMemoryInputMessage.tsx` | 75 | `UserMemoryInputMessage` | 界面组件或交互视图；导出符号以 `UserMemoryInputMessage` 为主，结合所在目录可判断其服务于 `src/components/messages` 这条功能线。 |
| `UserPlanMessage.tsx` | 42 | `UserPlanMessage` | 界面组件或交互视图；导出符号以 `UserPlanMessage` 为主，结合所在目录可判断其服务于 `src/components/messages` 这条功能线。 |
| `UserPromptMessage.tsx` | 80 | `UserPromptMessage` | 提示词/提示模板定义；导出符号以 `UserPromptMessage` 为主，结合所在目录可判断其服务于 `src/components/messages` 这条功能线。 |
| `UserResourceUpdateMessage.tsx` | 121 | `UserResourceUpdateMessage` | 界面组件或交互视图；导出符号以 `UserResourceUpdateMessage` 为主，顶部注释说明：URI for resource updates, tool name for polling updates |
| `UserTeammateMessage.tsx` | 206 | `UserTeammateMessage`, `TeammateMessageContent` | 界面组件或交互视图；导出符号以 `UserTeammateMessage, TeammateMessageContent` 为主，顶部注释说明：Parse all teammate messages from XML format: <teammate-message teammate_id="alice" color="red" summary="Brief update"... |
| `UserTextMessage.tsx` | 275 | `UserTextMessage` | 界面组件或交互视图；导出符号以 `UserTextMessage` 为主，结合所在目录可判断其服务于 `src/components/messages` 这条功能线。 |
| `nullRenderingAttachments.ts` | 70 | `NullRenderingAttachmentType`, `isNullRenderingAttachment` | 界面组件或交互视图；导出符号以 `NullRenderingAttachmentType, isNullRenderingAttachment` 为主，顶部注释说明：Attachment types that AttachmentMessage renders as `null` unconditionally (no visible output regardless of runtime st... |
| `teamMemCollapsed.tsx` | 140 | `checkHasTeamMemOps`, `TeamMemCountParts` | 界面组件或交互视图；导出符号以 `checkHasTeamMemOps, TeamMemCountParts` 为主，顶部注释说明：Plain function (not a React component) so the React Compiler won't hoist the teamMemory* property accesses for memoiz... |
| `teamMemSaved.ts` | 19 | `teamMemSavedPart` | 界面组件或交互视图；导出符号以 `teamMemSavedPart` 为主，顶部注释说明：Returns the team-memory segment for the memory-saved UI, plus the count so the caller can derive the private count wi... |

## 直接子目录说明
| 子目录 | 直接文件数 | 直接子目录数 | 说明 |
|---|---:|---:|---|
| [src/components/messages/UserToolResultMessage](./src__components__messages__UserToolResultMessage.md) | 8 | 0 | 该目录围绕 `UserToolResultMessage` 组织实现文件，通常承担同名功能域或同一类资源的聚合职责。 |
