# 目录说明：`src/utils/swarm`

## 目录定位
该目录是 `src/utils` 下的子模块，围绕 `swarm` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/utils/swarm`
- 直接文件数：13
- 直接子目录数：1
- 递归文件数：22
- 主要文件类型：`.ts` x 12、`.tsx` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (48)、`src/utils/permissions` (7)、`src/utils/swarm/backends` (5)、`src` (4)、`src/constants` (4)、`src/state` (4)、`src/tasks/InProcessTeammateTask` (4)
- 最常引用该目录的仓库内目录：`src/hooks` (10)、`src/tools/shared` (8)、`src/utils/swarm/backends` (6)、`src/tools/TeamCreateTool` (4)、`src/screens` (3)、`src/tools/TeamDeleteTool` (3)、`src/utils` (3)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `It2SetupPrompt.tsx` | 380 | `It2SetupPrompt` | 提示词/提示模板定义；导出符号以 `It2SetupPrompt` 为主，顶部注释说明：eslint-disable-next-line custom-rules/prefer-use-keybindings -- enter to proceed through setup steps |
| `constants.ts` | 33 | `TEAM_LEAD_NAME`, `SWARM_SESSION_NAME`, `SWARM_VIEW_WINDOW_NAME`, `TMUX_COMMAND`, `HIDDEN_SESSION_NAME`, `getSwarmSocketName` | 常量定义；导出符号以 `TEAM_LEAD_NAME, SWARM_SESSION_NAME, SWARM_VIEW_WINDOW_NAME, TMUX_COMMAND` 为主，顶部注释说明：Gets the socket name for external swarm sessions (when user is not in tmux). Uses a separate socket to isolate swarm ... |
| `inProcessRunner.ts` | 1552 | `InProcessRunnerConfig`, `InProcessRunnerResult`, `runInProcessTeammate`, `startInProcessTeammate` | 基础辅助逻辑；导出符号以 `InProcessRunnerConfig, InProcessRunnerResult, runInProcessTeammate, startInProcessTeammate` 为主，顶部注释说明：In-process teammate runner Wraps runAgent() for in-process teammates, providing: - AsyncLocalStorage-based context is... |
| `leaderPermissionBridge.ts` | 54 | `SetToolUseConfirmQueueFn`, `SetToolPermissionContextFn`, `registerLeaderToolUseConfirmQueue`, `getLeaderToolUseConfirmQueue`, `unregisterLeaderToolUseConfirmQueue`, `registerLeaderSetToolPermissionContext` | 权限相关逻辑；导出符号以 `SetToolUseConfirmQueueFn, SetToolPermissionContextFn, registerLeaderToolUseConfirmQueue, getLeaderToolUseConfirmQueue` 为主，顶部注释说明：Leader Permission Bridge Module-level bridge that allows the REPL to register its setToolUseConfirmQueue and setToolP... |
| `permissionSync.ts` | 928 | `SwarmPermissionRequestSchema`, `SwarmPermissionRequest`, `PermissionResolution`, `getPermissionDir`, `generateRequestId`, `createPermissionRequest` | 权限相关逻辑；导出符号以 `SwarmPermissionRequestSchema, SwarmPermissionRequest, PermissionResolution, getPermissionDir` 为主，顶部注释说明：Synchronized Permission Prompts for Agent Swarms This module provides infrastructure for coordinating permission prom... |
| `reconnection.ts` | 119 | `computeInitialTeamContext`, `initializeTeammateContextFromSession` | 基础辅助逻辑；导出符号以 `computeInitialTeamContext, initializeTeammateContextFromSession` 为主，顶部注释说明：Swarm Reconnection Module Handles initialization of swarm context for teammates. - Fresh spawns: Initialize from CLI ... |
| `spawnInProcess.ts` | 328 | `SpawnContext`, `InProcessSpawnConfig`, `InProcessSpawnOutput`, `spawnInProcessTeammate`, `killInProcessTeammate` | 基础辅助逻辑；导出符号以 `SpawnContext, InProcessSpawnConfig, InProcessSpawnOutput, spawnInProcessTeammate` 为主，顶部注释说明：In-process teammate spawning Creates and registers an in-process teammate task. Unlike process-based teammates (tmux/... |
| `spawnUtils.ts` | 146 | `getTeammateCommand`, `buildInheritedCliFlags`, `buildInheritedEnvVars` | 通用辅助逻辑；导出符号以 `getTeammateCommand, buildInheritedCliFlags, buildInheritedEnvVars` 为主，顶部注释说明：Shared utilities for spawning teammates across different backends. |
| `teamHelpers.ts` | 683 | `inputSchema`, `SpawnTeamOutput`, `CleanupOutput`, `TeamAllowedPath`, `TeamFile`, `Input` | 辅助函数集合；导出符号以 `inputSchema, SpawnTeamOutput, CleanupOutput, TeamAllowedPath` 为主，结合所在目录可判断其服务于 `src/utils/swarm` 这条功能线。 |
| `teammateInit.ts` | 129 | `initializeTeammateHooks` | 基础辅助逻辑；导出符号以 `initializeTeammateHooks` 为主，顶部注释说明：Teammate Initialization Module Handles initialization for Claude Code instances running as teammates in a swarm. Regi... |
| `teammateLayoutManager.ts` | 107 | `assignTeammateColor`, `getTeammateColor`, `clearTeammateColors`, `isInsideTmux`, `createTeammatePaneInSwarmView`, `enablePaneBorderStatus` | 资源或生命周期管理器；导出符号以 `assignTeammateColor, getTeammateColor, clearTeammateColors, isInsideTmux` 为主，顶部注释说明：Track color assignments for teammates (persisted per session) |
| `teammateModel.ts` | 10 | `getHardcodedTeammateModelFallback` | 模型选择、模型能力或模型映射逻辑；导出符号以 `getHardcodedTeammateModelFallback` 为主，顶部注释说明：@[MODEL LAUNCH]: Update the fallback model below. |
| `teammatePromptAddendum.ts` | 18 | `TEAMMATE_SYSTEM_PROMPT_ADDENDUM` | 提示词/提示模板定义；导出符号以 `TEAMMATE_SYSTEM_PROMPT_ADDENDUM` 为主，顶部注释说明：Teammate-specific system prompt addendum. This is appended to the full main agent system prompt for teammates. It exp... |

## 直接子目录说明
| 子目录 | 直接文件数 | 直接子目录数 | 说明 |
|---|---:|---:|---|
| [src/utils/swarm/backends](./src__utils__swarm__backends.md) | 9 | 0 | 该目录围绕 `backends` 组织实现文件，通常承担同名功能域或同一类资源的聚合职责。 |
