# 目录说明：`src/utils/swarm/backends`

## 目录定位
该目录围绕 `backends` 组织实现文件，通常承担同名功能域或同一类资源的聚合职责。

## 目录快照
- 相对路径：`src/utils/swarm/backends`
- 直接文件数：9
- 直接子目录数：0
- 递归文件数：9
- 主要文件类型：`.ts` x 9

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (27)、`src/utils/swarm` (6)、`src/tools/AgentTool` (3)、`src` (2)、`src/bootstrap` (2)、`src/tasks/InProcessTeammateTask` (1)、`src/utils/bash` (1)
- 最常引用该目录的仓库内目录：`src/tools/shared` (5)、`src/utils/swarm` (5)、`src/components/PromptInput` (4)、`src/components/teams` (3)、`src/utils` (3)、`src/hooks` (3)、`src` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `ITermBackend.ts` | 370 | `ITermBackend` | 基础辅助逻辑；导出符号以 `ITermBackend` 为主，顶部注释说明：Track session IDs for teammates |
| `InProcessBackend.ts` | 339 | `InProcessBackend`, `createInProcessBackend` | 基础辅助逻辑；导出符号以 `InProcessBackend, createInProcessBackend` 为主，顶部注释说明：InProcessBackend implements TeammateExecutor for in-process teammates. Unlike pane-based backends (tmux/iTerm2), in-p... |
| `PaneBackendExecutor.ts` | 354 | `PaneBackendExecutor`, `createPaneBackendExecutor` | 基础辅助逻辑；导出符号以 `PaneBackendExecutor, createPaneBackendExecutor` 为主，顶部注释说明：PaneBackendExecutor adapts a PaneBackend to the TeammateExecutor interface. This allows pane-based backends (tmux, iT... |
| `TmuxBackend.ts` | 764 | `TmuxBackend` | 基础辅助逻辑；导出符号以 `TmuxBackend` 为主，结合所在目录可判断其服务于 `src/utils/swarm/backends` 这条功能线。 |
| `detection.ts` | 128 | `isInsideTmuxSync`, `isInsideTmux`, `getLeaderPaneId`, `isTmuxAvailable`, `isInITerm2`, `IT2_COMMAND` | 基础辅助逻辑；导出符号以 `isInsideTmuxSync, isInsideTmux, getLeaderPaneId, isTmuxAvailable` 为主，顶部注释说明：Captured at module load time to detect if the user started Claude from within tmux. Shell.ts may override TMUX env va... |
| `it2Setup.ts` | 245 | `PythonPackageManager`, `It2InstallResult`, `It2VerifyResult`, `detectPythonPackageManager`, `isIt2CliAvailable`, `installIt2` | 基础辅助逻辑；导出符号以 `PythonPackageManager, It2InstallResult, It2VerifyResult, detectPythonPackageManager` 为主，顶部注释说明：Package manager types for installing it2. Listed in order of preference. |
| `registry.ts` | 464 | `ensureBackendsRegistered`, `registerTmuxBackend`, `registerITermBackend`, `detectAndGetBackend`, `getBackendByType`, `getCachedBackend` | 基础辅助逻辑；导出符号以 `ensureBackendsRegistered, registerTmuxBackend, registerITermBackend, detectAndGetBackend` 为主，顶部注释说明：Cached backend detection result. Once detected, the backend selection is fixed for the lifetime of the process. |
| `teammateModeSnapshot.ts` | 87 | `TeammateMode`, `setCliTeammateModeOverride`, `getCliTeammateModeOverride`, `clearCliTeammateModeOverride`, `captureTeammateModeSnapshot`, `getTeammateModeFromSnapshot` | 基础辅助逻辑；导出符号以 `TeammateMode, setCliTeammateModeOverride, getCliTeammateModeOverride, clearCliTeammateModeOverride` 为主，顶部注释说明：Teammate mode snapshot module. Captures the teammate mode at session startup, following the same pattern as hooksConf... |
| `types.ts` | 311 | `BackendType`, `PaneBackendType`, `PaneId`, `CreatePaneResult`, `PaneBackend`, `BackendDetectionResult` | 类型定义；导出符号以 `BackendType, PaneBackendType, PaneId, CreatePaneResult` 为主，顶部注释说明：Types of backends available for teammate execution. - 'tmux': Uses tmux for pane management (works in tmux or standal... |

## 直接子目录说明
该目录没有直接子目录。

