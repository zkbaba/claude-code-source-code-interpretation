# 目录说明：`src/tasks/LocalShellTask`

## 目录定位
该目录是 `src/tasks` 下的子模块，围绕 `LocalShellTask` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/tasks/LocalShellTask`
- 直接文件数：3
- 直接子目录数：0
- 递归文件数：3
- 主要文件类型：`.ts` x 2、`.tsx` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (10)、`src/utils/task` (4)、`src` (3)、`src/types` (3)、`src/state` (2)、`src/constants` (1)、`src/services/PromptSuggestion` (1)
- 最常引用该目录的仓库内目录：`src/tasks` (2)、`src/tools/BashTool` (2)、`src` (1)、`src/components` (1)、`src/components/tasks` (1)、`src/tools/TaskOutputTool` (1)、`src/tools/AgentTool` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `LocalShellTask.tsx` | 523 | `BACKGROUND_BASH_SUMMARY_PREFIX`, `looksLikePrompt`, `LocalShellTask`, `spawnShellTask`, `registerForeground`, `hasForegroundTasks` | 界面组件或交互视图；导出符号以 `BACKGROUND_BASH_SUMMARY_PREFIX, looksLikePrompt, LocalShellTask, spawnShellTask` 为主，顶部注释说明：Prefix that identifies a LocalShellTask summary to the UI collapse transform. |
| `guards.ts` | 41 | `BashTaskKind`, `LocalShellTaskState`, `isLocalShellTask` | 功能实现文件；导出符号以 `BashTaskKind, LocalShellTaskState, isLocalShellTask` 为主，顶部注释说明：Pure type + type guard for LocalShellTask state. |
| `killShellTasks.ts` | 76 | `killTask`, `killShellTasksForAgent` | 功能实现文件；导出符号以 `killTask, killShellTasksForAgent` 为主，顶部注释说明：Pure (non-React) kill helpers for LocalShellTask. |

## 直接子目录说明
该目录没有直接子目录。

