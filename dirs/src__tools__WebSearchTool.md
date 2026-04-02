# 目录说明：`src/tools/WebSearchTool`

## 目录定位
网页搜索工具目录，负责搜索调用与结果呈现。

## 目录快照
- 相对路径：`src/tools/WebSearchTool`
- 直接文件数：3
- 直接子目录数：0
- 递归文件数：3
- 主要文件类型：`.ts` x 2、`.tsx` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (6)、`src/types` (3)、`src` (2)、`src/components` (1)、`src/constants` (1)、`utils/model` (1)、`utils/permissions` (1)
- 最常引用该目录的仓库内目录：`src` (1)、`src/services/compact` (1)、`src/constants` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `UI.tsx` | 101 | `renderToolUseMessage`, `renderToolUseProgressMessage`, `renderToolResultMessage`, `getToolUseSummary` | 界面组件或交互视图；导出符号以 `renderToolUseMessage, renderToolUseProgressMessage, renderToolResultMessage, getToolUseSummary` 为主，结合所在目录可判断其服务于 `src/tools/WebSearchTool` 这条功能线。 |
| `WebSearchTool.ts` | 435 | `SearchResult`, `Output`, `WebSearchTool` | 工具实现或工具适配层；导出符号以 `SearchResult, Output, WebSearchTool` 为主，结合所在目录可判断其服务于 `src/tools/WebSearchTool` 这条功能线。 |
| `prompt.ts` | 34 | `WEB_SEARCH_TOOL_NAME`, `getWebSearchPrompt` | 提示词/提示模板定义；导出符号以 `WEB_SEARCH_TOOL_NAME, getWebSearchPrompt` 为主，结合所在目录可判断其服务于 `src/tools/WebSearchTool` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

