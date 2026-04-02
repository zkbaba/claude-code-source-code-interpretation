# 目录说明：`src/remote`

## 目录定位
该目录是 `src` 下的子模块，围绕 `remote` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/remote`
- 直接文件数：4
- 直接子目录数：0
- 递归文件数：4
- 主要文件类型：`.ts` x 4

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (11)、`src/entrypoints` (3)、`src/entrypoints/sdk` (3)、`src/types` (2)、`src/utils/teleport` (1)、`src/constants` (1)、`src` (1)
- 最常引用该目录的仓库内目录：`src/hooks` (10)、`src` (1)、`src/screens` (1)、`src/server` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `RemoteSessionManager.ts` | 343 | `RemotePermissionResponse`, `RemoteSessionConfig`, `RemoteSessionCallbacks`, `RemoteSessionManager`, `createRemoteSessionConfig` | 资源或生命周期管理器；导出符号以 `RemotePermissionResponse, RemoteSessionConfig, RemoteSessionCallbacks, RemoteSessionManager` 为主，顶部注释说明：Type guard to check if a message is an SDKMessage (not a control message) |
| `SessionsWebSocket.ts` | 404 | `SessionsWebSocketCallbacks`, `SessionsWebSocket` | 功能实现文件；导出符号以 `SessionsWebSocketCallbacks, SessionsWebSocket` 为主，顶部注释说明：Maximum retries for 4001 (session not found). During compaction the server may briefly consider the session stale; a ... |
| `remotePermissionBridge.ts` | 78 | `createSyntheticAssistantMessage`, `createToolStub` | 权限相关逻辑；导出符号以 `createSyntheticAssistantMessage, createToolStub` 为主，顶部注释说明：Create a synthetic AssistantMessage for remote permission requests. The ToolUseConfirm type requires an AssistantMess... |
| `sdkMessageAdapter.ts` | 302 | `ConvertedMessage`, `convertSDKMessage`, `isSessionEndMessage`, `isSuccessResult`, `getResultText` | 功能实现文件；导出符号以 `ConvertedMessage, convertSDKMessage, isSessionEndMessage, isSuccessResult` 为主，顶部注释说明：Converts SDKMessage from CCR to REPL Message types. The CCR backend sends SDK-format messages via WebSocket. The REPL... |

## 直接子目录说明
该目录没有直接子目录。

