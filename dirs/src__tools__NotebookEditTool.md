# 目录说明：`src/tools/NotebookEditTool`

## 目录定位
该目录是 `src/tools` 下的子模块，围绕 `NotebookEditTool` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/tools/NotebookEditTool`
- 直接文件数：4
- 直接子目录数：0
- 递归文件数：4
- 主要文件类型：`.ts` x 3、`.tsx` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (9)、`src/components` (5)、`utils` (3)、`src` (3)、`src/utils/permissions` (2)、`src/types` (1)、`types` (1)
- 最常引用该目录的仓库内目录：`src/tools/REPLTool` (2)、`src` (1)、`src/components/permissions` (1)、`src/components/permissions/NotebookEditPermissionRequest` (1)、`src/services/tools` (1)、`src/constants` (1)、`src/tools/FileEditTool` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `NotebookEditTool.ts` | 490 | `inputSchema`, `outputSchema`, `Output`, `NotebookEditTool` | 工具实现或工具适配层；导出符号以 `inputSchema, outputSchema, Output, NotebookEditTool` 为主，结合所在目录可判断其服务于 `src/tools/NotebookEditTool` 这条功能线。 |
| `UI.tsx` | 93 | `getToolUseSummary`, `renderToolUseMessage`, `renderToolUseRejectedMessage`, `renderToolUseErrorMessage`, `renderToolResultMessage` | 界面组件或交互视图；导出符号以 `getToolUseSummary, renderToolUseMessage, renderToolUseRejectedMessage, renderToolUseErrorMessage` 为主，结合所在目录可判断其服务于 `src/tools/NotebookEditTool` 这条功能线。 |
| `constants.ts` | 2 | `NOTEBOOK_EDIT_TOOL_NAME` | 常量定义；导出符号以 `NOTEBOOK_EDIT_TOOL_NAME` 为主，顶部注释说明：In its own file to avoid circular dependencies |
| `prompt.ts` | 3 | `DESCRIPTION`, `PROMPT` | 提示词/提示模板定义；导出符号以 `DESCRIPTION, PROMPT` 为主，结合所在目录可判断其服务于 `src/tools/NotebookEditTool` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

