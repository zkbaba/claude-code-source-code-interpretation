# 目录说明：`src/tools`

## 目录定位
模型可调用工具目录，覆盖文件、Shell、搜索、MCP、任务、团队、计划等能力。

## 目录快照
- 相对路径：`src/tools`
- 直接文件数：1
- 直接子目录数：42
- 递归文件数：184
- 主要文件类型：`.ts` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`types` (1)
- 最常引用该目录的仓库内目录：`src/tools/SkillTool` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `utils.ts` | 40 | `tagMessagesWithToolUseID`, `getToolUseIDFromParentMessage` | 通用辅助逻辑；导出符号以 `tagMessagesWithToolUseID, getToolUseIDFromParentMessage` 为主，顶部注释说明：Tags user messages with a sourceToolUseID so they stay transient until the tool resolves. This prevents the "is runni... |

## 直接子目录说明
| 子目录 | 直接文件数 | 直接子目录数 | 说明 |
|---|---:|---:|---|
| [src/tools/AgentTool](./src__tools__AgentTool.md) | 14 | 1 | 子代理工具目录，负责代理定义、内建代理、运行、恢复与显示逻辑。 |
| [src/tools/AskUserQuestionTool](./src__tools__AskUserQuestionTool.md) | 2 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `AskUserQuestionTool` 这一主题组织实现文件。 |
| [src/tools/BashTool](./src__tools__BashTool.md) | 18 | 0 | Bash 工具目录，负责 shell 命令执行、权限检查、输出流处理与 UI 呈现。 |
| [src/tools/BriefTool](./src__tools__BriefTool.md) | 5 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `BriefTool` 这一主题组织实现文件。 |
| [src/tools/ConfigTool](./src__tools__ConfigTool.md) | 5 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `ConfigTool` 这一主题组织实现文件。 |
| [src/tools/EnterPlanModeTool](./src__tools__EnterPlanModeTool.md) | 4 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `EnterPlanModeTool` 这一主题组织实现文件。 |
| [src/tools/EnterWorktreeTool](./src__tools__EnterWorktreeTool.md) | 4 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `EnterWorktreeTool` 这一主题组织实现文件。 |
| [src/tools/ExitPlanModeTool](./src__tools__ExitPlanModeTool.md) | 4 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `ExitPlanModeTool` 这一主题组织实现文件。 |
| [src/tools/ExitWorktreeTool](./src__tools__ExitWorktreeTool.md) | 4 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `ExitWorktreeTool` 这一主题组织实现文件。 |
| [src/tools/FileEditTool](./src__tools__FileEditTool.md) | 6 | 0 | 文件编辑工具目录，负责补丁式编辑、类型定义、提示词与前端反馈。 |
| [src/tools/FileReadTool](./src__tools__FileReadTool.md) | 5 | 0 | 文件读取工具目录，提供文本/图像读取与读取限制控制。 |
| [src/tools/FileWriteTool](./src__tools__FileWriteTool.md) | 3 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `FileWriteTool` 这一主题组织实现文件。 |
| [src/tools/GlobTool](./src__tools__GlobTool.md) | 3 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `GlobTool` 这一主题组织实现文件。 |
| [src/tools/GrepTool](./src__tools__GrepTool.md) | 3 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `GrepTool` 这一主题组织实现文件。 |
| [src/tools/LSPTool](./src__tools__LSPTool.md) | 6 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `LSPTool` 这一主题组织实现文件。 |
| [src/tools/ListMcpResourcesTool](./src__tools__ListMcpResourcesTool.md) | 3 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `ListMcpResourcesTool` 这一主题组织实现文件。 |
| [src/tools/MCPTool](./src__tools__MCPTool.md) | 4 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `MCPTool` 这一主题组织实现文件。 |
| [src/tools/McpAuthTool](./src__tools__McpAuthTool.md) | 1 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `McpAuthTool` 这一主题组织实现文件。 |
| [src/tools/NotebookEditTool](./src__tools__NotebookEditTool.md) | 4 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `NotebookEditTool` 这一主题组织实现文件。 |
| [src/tools/PowerShellTool](./src__tools__PowerShellTool.md) | 14 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `PowerShellTool` 这一主题组织实现文件。 |
| [src/tools/REPLTool](./src__tools__REPLTool.md) | 2 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `REPLTool` 这一主题组织实现文件。 |
| [src/tools/ReadMcpResourceTool](./src__tools__ReadMcpResourceTool.md) | 3 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `ReadMcpResourceTool` 这一主题组织实现文件。 |
| [src/tools/RemoteTriggerTool](./src__tools__RemoteTriggerTool.md) | 3 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `RemoteTriggerTool` 这一主题组织实现文件。 |
| [src/tools/ScheduleCronTool](./src__tools__ScheduleCronTool.md) | 5 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `ScheduleCronTool` 这一主题组织实现文件。 |
| [src/tools/SendMessageTool](./src__tools__SendMessageTool.md) | 4 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `SendMessageTool` 这一主题组织实现文件。 |
| [src/tools/SkillTool](./src__tools__SkillTool.md) | 4 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `SkillTool` 这一主题组织实现文件。 |
| [src/tools/SleepTool](./src__tools__SleepTool.md) | 1 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `SleepTool` 这一主题组织实现文件。 |
| [src/tools/SyntheticOutputTool](./src__tools__SyntheticOutputTool.md) | 1 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `SyntheticOutputTool` 这一主题组织实现文件。 |
| [src/tools/TaskCreateTool](./src__tools__TaskCreateTool.md) | 3 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `TaskCreateTool` 这一主题组织实现文件。 |
| [src/tools/TaskGetTool](./src__tools__TaskGetTool.md) | 3 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `TaskGetTool` 这一主题组织实现文件。 |
| [src/tools/TaskListTool](./src__tools__TaskListTool.md) | 3 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `TaskListTool` 这一主题组织实现文件。 |
| [src/tools/TaskOutputTool](./src__tools__TaskOutputTool.md) | 2 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `TaskOutputTool` 这一主题组织实现文件。 |
| [src/tools/TaskStopTool](./src__tools__TaskStopTool.md) | 3 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `TaskStopTool` 这一主题组织实现文件。 |
| [src/tools/TaskUpdateTool](./src__tools__TaskUpdateTool.md) | 3 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `TaskUpdateTool` 这一主题组织实现文件。 |
| [src/tools/TeamCreateTool](./src__tools__TeamCreateTool.md) | 4 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `TeamCreateTool` 这一主题组织实现文件。 |
| [src/tools/TeamDeleteTool](./src__tools__TeamDeleteTool.md) | 4 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `TeamDeleteTool` 这一主题组织实现文件。 |
| [src/tools/TodoWriteTool](./src__tools__TodoWriteTool.md) | 3 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `TodoWriteTool` 这一主题组织实现文件。 |
| [src/tools/ToolSearchTool](./src__tools__ToolSearchTool.md) | 3 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `ToolSearchTool` 这一主题组织实现文件。 |
| [src/tools/WebFetchTool](./src__tools__WebFetchTool.md) | 5 | 0 | 网页抓取工具目录，处理远程内容抓取、提示与结果 UI。 |
| [src/tools/WebSearchTool](./src__tools__WebSearchTool.md) | 3 | 0 | 网页搜索工具目录，负责搜索调用与结果呈现。 |
| [src/tools/shared](./src__tools__shared.md) | 2 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `shared` 这一主题组织实现文件。 |
| [src/tools/testing](./src__tools__testing.md) | 1 | 0 | 该目录是 `src/tools` 下的子模块，围绕 `testing` 这一主题组织实现文件。 |
