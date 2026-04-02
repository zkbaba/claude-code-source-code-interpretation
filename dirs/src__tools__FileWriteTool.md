# 目录说明：`src/tools/FileWriteTool`

## 目录定位
该目录是 `src/tools` 下的子模块，围绕 `FileWriteTool` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/tools/FileWriteTool`
- 直接文件数：3
- 直接子目录数：0
- 递归文件数：3
- 主要文件类型：`.ts` x 2、`.tsx` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (20)、`src/components` (6)、`src` (4)、`src/utils/permissions` (3)、`src/services/lsp` (2)、`src/tools/FileEditTool` (2)、`services/analytics` (1)
- 最常引用该目录的仓库内目录：`src/utils` (6)、`src/services/extractMemories` (2)、`src/constants` (2)、`src/tools/AgentTool` (2)、`src/tools/REPLTool` (2)、`src` (1)、`src/components/permissions` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `FileWriteTool.ts` | 434 | `Output`, `FileWriteToolInput`, `FileWriteTool` | 工具实现或工具适配层；导出符号以 `Output, FileWriteToolInput, FileWriteTool` 为主，结合所在目录可判断其服务于 `src/tools/FileWriteTool` 这条功能线。 |
| `UI.tsx` | 405 | `countLines`, `userFacingName`, `isResultTruncated`, `getToolUseSummary`, `renderToolUseMessage`, `renderToolUseRejectedMessage` | 界面组件或交互视图；导出符号以 `countLines, userFacingName, isResultTruncated, getToolUseSummary` 为主，结合所在目录可判断其服务于 `src/tools/FileWriteTool` 这条功能线。 |
| `prompt.ts` | 18 | `FILE_WRITE_TOOL_NAME`, `DESCRIPTION`, `getWriteToolDescription` | 提示词/提示模板定义；导出符号以 `FILE_WRITE_TOOL_NAME, DESCRIPTION, getWriteToolDescription` 为主，结合所在目录可判断其服务于 `src/tools/FileWriteTool` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

