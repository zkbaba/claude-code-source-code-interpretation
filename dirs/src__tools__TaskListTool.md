# 目录说明：`src/tools/TaskListTool`

## 目录定位
该目录是 `src/tools` 下的子模块，围绕 `TaskListTool` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/tools/TaskListTool`
- 直接文件数：3
- 直接子目录数：0
- 递归文件数：3
- 主要文件类型：`.ts` x 3

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (3)、`src` (1)
- 最常引用该目录的仓库内目录：`src` (1)、`src/constants` (1)、`src/utils/swarm` (1)、`src/utils/permissions` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `TaskListTool.ts` | 116 | `Output`, `TaskListTool` | 工具实现或工具适配层；导出符号以 `Output, TaskListTool` 为主，结合所在目录可判断其服务于 `src/tools/TaskListTool` 这条功能线。 |
| `constants.ts` | 1 | `TASK_LIST_TOOL_NAME` | 常量定义；导出符号以 `TASK_LIST_TOOL_NAME` 为主，结合所在目录可判断其服务于 `src/tools/TaskListTool` 这条功能线。 |
| `prompt.ts` | 49 | `DESCRIPTION`, `getPrompt` | 提示词/提示模板定义；导出符号以 `DESCRIPTION, getPrompt` 为主，结合所在目录可判断其服务于 `src/tools/TaskListTool` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

