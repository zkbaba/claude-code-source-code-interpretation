# 目录说明：`src/tools/TodoWriteTool`

## 目录定位
该目录是 `src/tools` 下的子模块，围绕 `TodoWriteTool` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/tools/TodoWriteTool`
- 直接文件数：3
- 直接子目录数：0
- 递归文件数：3
- 主要文件类型：`.ts` x 3

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (2)、`src/bootstrap` (1)、`src/services/analytics` (1)、`src` (1)、`src/utils/todo` (1)、`src/tools/AgentTool` (1)、`src/tools/FileEditTool` (1)
- 最常引用该目录的仓库内目录：`src/constants` (2)、`src/utils` (2)、`src` (1)、`src/tasks/RemoteAgentTask` (1)、`src/tools/BashTool` (1)、`src/utils/permissions` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `TodoWriteTool.ts` | 115 | `Output`, `TodoWriteTool` | 工具实现或工具适配层；导出符号以 `Output, TodoWriteTool` 为主，结合所在目录可判断其服务于 `src/tools/TodoWriteTool` 这条功能线。 |
| `constants.ts` | 1 | `TODO_WRITE_TOOL_NAME` | 常量定义；导出符号以 `TODO_WRITE_TOOL_NAME` 为主，结合所在目录可判断其服务于 `src/tools/TodoWriteTool` 这条功能线。 |
| `prompt.ts` | 184 | `PROMPT`, `DESCRIPTION` | 提示词/提示模板定义；导出符号以 `PROMPT, DESCRIPTION` 为主，结合所在目录可判断其服务于 `src/tools/TodoWriteTool` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

