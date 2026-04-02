# 目录说明：`src/types`

## 目录定位
主类型定义目录，包含消息、事件、生成代码和跨模块共享类型。

## 目录快照
- 相对路径：`src/types`
- 直接文件数：7
- 直接子目录数：1
- 递归文件数：11
- 主要文件类型：`.ts` x 7

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (8)、`src/utils/settings` (3)、`utils/permissions` (3)、`src/services/mcp` (2)、`src` (2)、`entrypoints` (2)、`utils` (2)
- 最常引用该目录的仓库内目录：`src/utils` (64)、`src/hooks` (29)、`src/components` (21)、`src` (16)、`src/tools/AgentTool` (11)、`src/utils/plugins` (11)、`src/screens` (10)、`src/utils/permissions` (9)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `command.ts` | 216 | `LocalCommandResult`, `PromptCommand`, `LocalCommandCall`, `LocalCommandModule`, `LocalJSXCommandContext`, `ResumeEntrypoint` | 命令实现或命令适配层；导出符号以 `LocalCommandResult, PromptCommand, LocalCommandCall, LocalCommandModule` 为主，结合所在目录可判断其服务于 `src/types` 这条功能线。 |
| `hooks.ts` | 290 | `isHookEvent`, `promptRequestSchema`, `PromptRequest`, `PromptResponse`, `syncHookResponseSchema`, `hookJSONOutputSchema` | hook 或 hook 执行逻辑；导出符号以 `isHookEvent, promptRequestSchema, PromptRequest, PromptResponse` 为主，顶部注释说明：biome-ignore-all assist/source/organizeImports: ANT-ONLY import markers must not be reordered |
| `ids.ts` | 44 | `SessionId`, `AgentId`, `asSessionId`, `asAgentId`, `toAgentId` | 类型声明；导出符号以 `SessionId, AgentId, asSessionId, asAgentId` 为主，顶部注释说明：Branded types for session and agent IDs. These prevent accidentally mixing up session IDs and agent IDs at compile time. |
| `logs.ts` | 330 | `SerializedMessage`, `LogOption`, `SummaryMessage`, `CustomTitleMessage`, `AiTitleMessage`, `LastPromptMessage` | 类型声明；导出符号以 `SerializedMessage, LogOption, SummaryMessage, CustomTitleMessage` 为主，结合所在目录可判断其服务于 `src/types` 这条功能线。 |
| `permissions.ts` | 441 | `EXTERNAL_PERMISSION_MODES`, `ExternalPermissionMode`, `InternalPermissionMode`, `PermissionMode`, `INTERNAL_PERMISSION_MODES`, `PERMISSION_MODES` | 权限相关逻辑；导出符号以 `EXTERNAL_PERMISSION_MODES, ExternalPermissionMode, InternalPermissionMode, PermissionMode` 为主，顶部注释说明：Pure permission type definitions extracted to break import cycles. This file contains only type definitions and const... |
| `plugin.ts` | 363 | `BuiltinPluginDefinition`, `PluginRepository`, `PluginConfig`, `LoadedPlugin`, `PluginComponent`, `PluginError` | 类型声明；导出符号以 `BuiltinPluginDefinition, PluginRepository, PluginConfig, LoadedPlugin` 为主，顶部注释说明：Definition for a built-in plugin that ships with the CLI. Built-in plugins appear in the /plugin UI and can be enable... |
| `textInputTypes.ts` | 387 | `InlineGhostText`, `BaseTextInputProps`, `VimTextInputProps`, `VimMode`, `BaseInputState`, `TextInputState` | 类型定义；导出符号以 `InlineGhostText, BaseTextInputProps, VimTextInputProps, VimMode` 为主，顶部注释说明：Inline ghost text for mid-input command autocomplete |

## 直接子目录说明
| 子目录 | 直接文件数 | 直接子目录数 | 说明 |
|---|---:|---:|---|
| [src/types/generated](./src__types__generated.md) | 0 | 2 | 该目录是 `src/types` 下的子模块，围绕 `generated` 这一主题组织实现文件。 |
