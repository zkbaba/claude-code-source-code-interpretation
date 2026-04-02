# 目录说明：`src/coordinator`

## 目录定位
该目录是 `src` 下的子模块，围绕 `coordinator` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/coordinator`
- 直接文件数：1
- 直接子目录数：0
- 递归文件数：1
- 主要文件类型：`.ts` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/services/analytics` (2)、`src/constants` (1)、`src/tools/AgentTool` (1)、`src/tools/BashTool` (1)、`src/tools/FileEditTool` (1)、`src/tools/FileReadTool` (1)、`src/tools/SendMessageTool` (1)、`src/tools/SyntheticOutputTool` (1)
- 最常引用该目录的仓库内目录：`src/screens` (5)、`src/tools/AgentTool` (4)、`src` (3)、`src/utils` (2)、`src/components/PromptInput` (1)、`src/cli` (1)、`src/commands/clear` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `coordinatorMode.ts` | 369 | `isCoordinatorMode`, `matchSessionMode`, `getCoordinatorUserContext`, `getCoordinatorSystemPrompt` | 功能实现文件；导出符号以 `isCoordinatorMode, matchSessionMode, getCoordinatorUserContext, getCoordinatorSystemPrompt` 为主，结合所在目录可判断其服务于 `src/coordinator` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

