# 目录说明：`src/services/teamMemorySync`

## 目录定位
该目录是 `src/services` 下的子模块，围绕 `teamMemorySync` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/services/teamMemorySync`
- 直接文件数：5
- 直接子目录数：0
- 递归文件数：5
- 主要文件类型：`.ts` x 5

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (14)、`src/memdir` (3)、`src/services/analytics` (3)、`src/constants` (1)、`src/utils/model` (1)、`src/services/api` (1)
- 最常引用该目录的仓库内目录：`src/tools/FileWriteTool` (1)、`src/tools/FileEditTool` (1)、`src/utils` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `index.ts` | 1256 | `SyncState`, `createSyncState`, `hashContent`, `batchDeltaByBytes`, `isTeamMemorySyncAvailable`, `pullTeamMemory` | 目录导出或注册入口；导出符号以 `SyncState, createSyncState, hashContent, batchDeltaByBytes` 为主，顶部注释说明：Team Memory Sync Service Syncs team memory files between the local filesystem and the server API. Team memory is scop... |
| `secretScanner.ts` | 324 | `SecretMatch`, `scanForSecrets`, `getSecretLabel`, `redactSecrets` | 服务逻辑；导出符号以 `SecretMatch, scanForSecrets, getSecretLabel, redactSecrets` 为主，顶部注释说明：Client-side secret scanner for team memory (PSR M22174). Scans content for credentials before upload so secrets never... |
| `teamMemSecretGuard.ts` | 44 | `checkTeamMemSecrets` | 服务逻辑；导出符号以 `checkTeamMemSecrets` 为主，顶部注释说明：Check if a file write/edit to a team memory path contains secrets. Returns an error message if secrets are detected, ... |
| `types.ts` | 156 | `TeamMemoryContentSchema`, `TeamMemoryDataSchema`, `TeamMemoryTooManyEntriesSchema`, `TeamMemoryData`, `SkippedSecretFile`, `TeamMemorySyncFetchResult` | 类型定义；导出符号以 `TeamMemoryContentSchema, TeamMemoryDataSchema, TeamMemoryTooManyEntriesSchema, TeamMemoryData` 为主，顶部注释说明：Team Memory Sync Types Zod schemas and types for the repo-scoped team memory sync API. Based on the backend API contr... |
| `watcher.ts` | 387 | `isPermanentFailure`, `startTeamMemoryWatcher`, `notifyTeamMemoryWrite`, `stopTeamMemoryWatcher`, `_resetWatcherStateForTesting`, `_startFileWatcherForTesting` | 服务逻辑；导出符号以 `isPermanentFailure, startTeamMemoryWatcher, notifyTeamMemoryWrite, stopTeamMemoryWatcher` 为主，顶部注释说明：Team Memory File Watcher Watches the team memory directory for changes and triggers a debounced push to the server wh... |

## 直接子目录说明
该目录没有直接子目录。

