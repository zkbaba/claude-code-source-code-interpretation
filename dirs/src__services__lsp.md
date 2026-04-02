# 目录说明：`src/services/lsp`

## 目录定位
该目录是 `src/services` 下的子模块，围绕 `lsp` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/services/lsp`
- 直接文件数：7
- 直接子目录数：0
- 递归文件数：7
- 主要文件类型：`.ts` x 7

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (27)、`src/services` (2)、`src/utils/plugins` (2)、`src/types` (1)
- 最常引用该目录的仓库内目录：`src/tools/FileWriteTool` (2)、`src/tools/FileEditTool` (2)、`src/utils/plugins` (2)、`src` (1)、`src/entrypoints` (1)、`src/services/api` (1)、`src/tools/LSPTool` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `LSPClient.ts` | 447 | `LSPClient`, `createLSPClient` | 服务逻辑；导出符号以 `LSPClient, createLSPClient` 为主，顶部注释说明：LSP client interface. |
| `LSPDiagnosticRegistry.ts` | 386 | `PendingLSPDiagnostic`, `registerPendingLSPDiagnostic`, `checkForLSPDiagnostics`, `clearAllLSPDiagnostics`, `resetAllLSPDiagnosticState`, `clearDeliveredDiagnosticsForFile` | 服务逻辑；导出符号以 `PendingLSPDiagnostic, registerPendingLSPDiagnostic, checkForLSPDiagnostics, clearAllLSPDiagnostics` 为主，顶部注释说明：Pending LSP diagnostic notification |
| `LSPServerInstance.ts` | 511 | `LSPServerInstance`, `createLSPServerInstance` | 服务逻辑；导出符号以 `LSPServerInstance, createLSPServerInstance` 为主，顶部注释说明：LSP error code for "content modified" - indicates the server's state changed during request processing (e.g., rust-an... |
| `LSPServerManager.ts` | 420 | `LSPServerManager`, `createLSPServerManager` | 资源或生命周期管理器；导出符号以 `LSPServerManager, createLSPServerManager` 为主，顶部注释说明：LSP Server Manager interface returned by createLSPServerManager. Manages multiple LSP server instances and routes req... |
| `config.ts` | 79 | `getAllLspServers` | 配置读取或配置定义；导出符号以 `getAllLspServers` 为主，顶部注释说明：Get all configured LSP servers from plugins. LSP servers are only supported via plugins, not user/project settings. @... |
| `manager.ts` | 289 | `_resetLspManagerForTesting`, `getLspServerManager`, `getInitializationStatus`, `isLspConnected`, `waitForInitialization`, `initializeLspServerManager` | 资源或生命周期管理器；导出符号以 `_resetLspManagerForTesting, getLspServerManager, getInitializationStatus, isLspConnected` 为主，顶部注释说明：Initialization state of the LSP server manager |
| `passiveFeedback.ts` | 328 | `formatDiagnosticsForAttachment`, `HandlerRegistrationResult`, `registerLSPNotificationHandlers` | 服务逻辑；导出符号以 `formatDiagnosticsForAttachment, HandlerRegistrationResult, registerLSPNotificationHandlers` 为主，顶部注释说明：Map LSP severity to Claude diagnostic severity Maps LSP severity numbers to Claude diagnostic severity strings. Accep... |

## 直接子目录说明
该目录没有直接子目录。

