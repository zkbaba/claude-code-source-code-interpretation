# 目录说明：`src/services/extractMemories`

## 目录定位
该目录是 `src/services` 下的子模块，围绕 `extractMemories` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/services/extractMemories`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.ts` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/memdir` (5)、`src/utils` (5)、`src/services/analytics` (3)、`src/tools/BashTool` (2)、`src/tools/FileEditTool` (2)、`src/tools/FileReadTool` (2)、`src/tools/FileWriteTool` (2)、`src/tools/GlobTool` (2)
- 最常引用该目录的仓库内目录：`src/services/autoDream` (1)、`src/cli` (1)、`src/utils` (1)、`src/query` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `extractMemories.ts` | 615 | `createAutoMemCanUseTool`, `initExtractMemories`, `executeExtractMemories`, `drainPendingExtraction` | 服务逻辑；导出符号以 `createAutoMemCanUseTool, initExtractMemories, executeExtractMemories, drainPendingExtraction` 为主，顶部注释说明：Extracts durable memories from the current session transcript and writes them to the auto-memory directory (~/.claude... |
| `prompts.ts` | 154 | `buildExtractAutoOnlyPrompt`, `buildExtractCombinedPrompt` | 提示词/提示模板定义；导出符号以 `buildExtractAutoOnlyPrompt, buildExtractCombinedPrompt` 为主，顶部注释说明：Prompt templates for the background memory extraction agent. The extraction agent runs as a perfect fork of the main ... |

## 直接子目录说明
该目录没有直接子目录。

