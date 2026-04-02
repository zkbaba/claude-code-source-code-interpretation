# 目录说明：`src/tasks/InProcessTeammateTask`

## 目录定位
该目录是 `src/tasks` 下的子模块，围绕 `InProcessTeammateTask` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/tasks/InProcessTeammateTask`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.tsx` x 1、`.ts` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src` (2)、`src/types` (2)、`src/utils` (2)、`src/tools/AgentTool` (2)、`src/utils/swarm` (1)、`src/utils/task` (1)、`src/utils/permissions` (1)
- 最常引用该目录的仓库内目录：`src/hooks` (6)、`src/utils/swarm` (4)、`src/components` (3)、`src/components/Spinner` (3)、`src/components/PromptInput` (2)、`src/state` (2)、`src/screens` (2)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `InProcessTeammateTask.tsx` | 126 | `InProcessTeammateTask`, `requestTeammateShutdown`, `appendTeammateMessage`, `injectUserMessageToTeammate`, `findTeammateTaskByAgentId`, `getAllInProcessTeammateTasks` | 界面组件或交互视图；导出符号以 `InProcessTeammateTask, requestTeammateShutdown, appendTeammateMessage, injectUserMessageToTeammate` 为主，顶部注释说明：InProcessTeammateTask - Manages in-process teammate lifecycle This component implements the Task interface for in-pro... |
| `types.ts` | 121 | `TeammateIdentity`, `InProcessTeammateTaskState`, `isInProcessTeammateTask`, `TEAMMATE_MESSAGES_UI_CAP`, `appendCappedMessage` | 类型定义；导出符号以 `TeammateIdentity, InProcessTeammateTaskState, isInProcessTeammateTask, TEAMMATE_MESSAGES_UI_CAP` 为主，顶部注释说明：Teammate identity stored in task state. Same shape as TeammateContext (runtime) but stored as plain data. TeammateCon... |

## 直接子目录说明
该目录没有直接子目录。

