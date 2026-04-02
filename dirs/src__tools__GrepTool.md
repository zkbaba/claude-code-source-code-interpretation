# 目录说明：`src/tools/GrepTool`

## 目录定位
该目录是 `src/tools` 下的子模块，围绕 `GrepTool` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/tools/GrepTool`
- 直接文件数：3
- 直接子目录数：0
- 递归文件数：3
- 主要文件类型：`.ts` x 2、`.tsx` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (13)、`src` (4)、`src/utils/permissions` (3)、`src/components` (3)、`src/utils/plugins` (1)、`src/constants` (1)、`src/types` (1)
- 最常引用该目录的仓库内目录：`src/utils` (4)、`src/services/extractMemories` (2)、`src/tools/REPLTool` (2)、`src` (1)、`src/components/permissions` (1)、`src/services/compact` (1)、`src/constants` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `GrepTool.ts` | 577 | `GrepTool` | 工具实现或工具适配层；导出符号以 `GrepTool` 为主，结合所在目录可判断其服务于 `src/tools/GrepTool` 这条功能线。 |
| `UI.tsx` | 201 | `renderToolUseMessage`, `renderToolUseErrorMessage`, `renderToolResultMessage`, `getToolUseSummary` | 界面组件或交互视图；导出符号以 `renderToolUseMessage, renderToolUseErrorMessage, renderToolResultMessage, getToolUseSummary` 为主，结合所在目录可判断其服务于 `src/tools/GrepTool` 这条功能线。 |
| `prompt.ts` | 18 | `GREP_TOOL_NAME`, `getDescription` | 提示词/提示模板定义；导出符号以 `GREP_TOOL_NAME, getDescription` 为主，结合所在目录可判断其服务于 `src/tools/GrepTool` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

