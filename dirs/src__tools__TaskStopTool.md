# 目录说明：`src/tools/TaskStopTool`

## 目录定位
该目录是 `src/tools` 下的子模块，围绕 `TaskStopTool` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/tools/TaskStopTool`
- 直接文件数：3
- 直接子目录数：0
- 递归文件数：3
- 主要文件类型：`.ts` x 2、`.tsx` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src` (3)、`src/utils` (3)、`src/tasks` (1)、`src/components` (1)、`src/ink` (1)
- 最常引用该目录的仓库内目录：`src/utils/permissions` (2)、`src` (1)、`src/coordinator` (1)、`src/constants` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `TaskStopTool.ts` | 131 | `Output`, `TaskStopTool` | 工具实现或工具适配层；导出符号以 `Output, TaskStopTool` 为主，结合所在目录可判断其服务于 `src/tools/TaskStopTool` 这条功能线。 |
| `UI.tsx` | 41 | `renderToolUseMessage`, `renderToolResultMessage` | 界面组件或交互视图；导出符号以 `renderToolUseMessage, renderToolResultMessage` 为主，结合所在目录可判断其服务于 `src/tools/TaskStopTool` 这条功能线。 |
| `prompt.ts` | 8 | `TASK_STOP_TOOL_NAME`, `DESCRIPTION` | 提示词/提示模板定义；导出符号以 `TASK_STOP_TOOL_NAME, DESCRIPTION` 为主，结合所在目录可判断其服务于 `src/tools/TaskStopTool` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

