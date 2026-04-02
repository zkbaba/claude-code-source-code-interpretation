# 目录说明：`src/commands/review`

## 目录定位
该目录是 `src/commands` 下的子模块，围绕 `review` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/commands/review`
- 直接文件数：4
- 直接子目录数：0
- 递归文件数：4
- 主要文件类型：`.tsx` x 2、`.ts` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (5)、`src/services/analytics` (3)、`src` (2)、`src/services/api` (2)、`src/components/CustomSelect` (1)、`src/components/design-system` (1)、`src/tasks/RemoteAgentTask` (1)
- 最常引用该目录的仓库内目录：`src/components/PromptInput` (1)、`src/commands` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `UltrareviewOverageDialog.tsx` | 96 | `UltrareviewOverageDialog` | 对话框或弹窗组件；导出符号以 `UltrareviewOverageDialog` 为主，结合所在目录可判断其服务于 `src/commands/review` 这条功能线。 |
| `reviewRemote.ts` | 316 | `confirmOverage`, `OverageGate`, `checkOverageGate`, `launchRemoteReview` | 命令实现；导出符号以 `confirmOverage, OverageGate, checkOverageGate, launchRemoteReview` 为主，顶部注释说明：Teleported /ultrareview execution. Creates a CCR session with the current repo, sends the review prompt as the initia... |
| `ultrareviewCommand.tsx` | 58 | `call` | 命令实现或命令适配层；导出符号以 `call` 为主，结合所在目录可判断其服务于 `src/commands/review` 这条功能线。 |
| `ultrareviewEnabled.ts` | 14 | `isUltrareviewEnabled` | 命令实现；导出符号以 `isUltrareviewEnabled` 为主，顶部注释说明：Runtime gate for /ultrareview. GB config's `enabled` field controls visibility — isEnabled() on the command filters i... |

## 直接子目录说明
该目录没有直接子目录。

