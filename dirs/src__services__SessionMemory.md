# 目录说明：`src/services/SessionMemory`

## 目录定位
该目录是 `src/services` 下的子模块，围绕 `SessionMemory` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/services/SessionMemory`
- 直接文件数：3
- 直接子目录数：0
- 递归文件数：3
- 主要文件类型：`.ts` x 3

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (14)、`src/services/analytics` (3)、`src` (2)、`src/utils/permissions` (2)、`src/services` (1)、`src/bootstrap` (1)、`src/constants` (1)
- 最常引用该目录的仓库内目录：`src/services/compact` (3)、`src` (1)、`src/services` (1)、`src/skills/bundled` (1)、`src/commands/compact` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `prompts.ts` | 324 | `DEFAULT_SESSION_MEMORY_TEMPLATE`, `loadSessionMemoryTemplate`, `loadSessionMemoryPrompt`, `isSessionMemoryEmpty`, `buildSessionMemoryUpdatePrompt`, `truncateSessionMemoryForCompact` | 提示词/提示模板定义；导出符号以 `DEFAULT_SESSION_MEMORY_TEMPLATE, loadSessionMemoryTemplate, loadSessionMemoryPrompt, isSessionMemoryEmpty` 为主，结合所在目录可判断其服务于 `src/services/SessionMemory` 这条功能线。 |
| `sessionMemory.ts` | 495 | `resetLastMemoryMessageUuid`, `shouldExtractMemory`, `initSessionMemory`, `ManualExtractionResult`, `manuallyExtractSessionMemory`, `createMemoryFileCanUseTool` | 服务逻辑；导出符号以 `resetLastMemoryMessageUuid, shouldExtractMemory, initSessionMemory, ManualExtractionResult` 为主，顶部注释说明：Session Memory automatically maintains a markdown file with notes about the current conversation. It runs periodicall... |
| `sessionMemoryUtils.ts` | 207 | `SessionMemoryConfig`, `DEFAULT_SESSION_MEMORY_CONFIG`, `getLastSummarizedMessageId`, `setLastSummarizedMessageId`, `markExtractionStarted`, `markExtractionCompleted` | 通用辅助逻辑；导出符号以 `SessionMemoryConfig, DEFAULT_SESSION_MEMORY_CONFIG, getLastSummarizedMessageId, setLastSummarizedMessageId` 为主，顶部注释说明：Session Memory utility functions that can be imported without circular dependencies. These are separate from the main... |

## 直接子目录说明
该目录没有直接子目录。

