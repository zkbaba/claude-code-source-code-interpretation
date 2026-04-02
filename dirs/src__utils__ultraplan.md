# 目录说明：`src/utils/ultraplan`

## 目录定位
该目录是 `src/utils` 下的子模块，围绕 `ultraplan` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/utils/ultraplan`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.ts` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (3)、`src/entrypoints` (1)、`src/tools/ExitPlanModeTool` (1)、`src/utils/teleport` (1)
- 最常引用该目录的仓库内目录：`src/commands` (2)、`src/components/PromptInput` (1)、`src/tasks/RemoteAgentTask` (1)、`src/utils/processUserInput` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `ccrSession.ts` | 349 | `PollFailReason`, `UltraplanPollError`, `ULTRAPLAN_TELEPORT_SENTINEL`, `ScanResult`, `UltraplanPhase`, `ExitPlanModeScanner` | 基础辅助逻辑；导出符号以 `PollFailReason, UltraplanPollError, ULTRAPLAN_TELEPORT_SENTINEL, ScanResult` 为主，顶部注释说明：CCR session polling for /ultraplan. Waits for an approved ExitPlanMode |
| `keyword.ts` | 127 | `findUltraplanTriggerPositions`, `findUltrareviewTriggerPositions`, `hasUltraplanKeyword`, `hasUltrareviewKeyword`, `replaceUltraplanKeyword` | 基础辅助逻辑；导出符号以 `findUltraplanTriggerPositions, findUltrareviewTriggerPositions, hasUltraplanKeyword, hasUltrareviewKeyword` 为主，结合所在目录可判断其服务于 `src/utils/ultraplan` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

