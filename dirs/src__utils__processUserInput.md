# 目录说明：`src/utils/processUserInput`

## 目录定位
该目录是 `src/utils` 下的子模块，围绕 `processUserInput` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/utils/processUserInput`
- 直接文件数：4
- 直接子目录数：0
- 递归文件数：4
- 主要文件类型：`.tsx` x 2、`.ts` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (35)、`src/types` (5)、`types` (4)、`src/utils/telemetry` (4)、`.` (3)、`src/services/analytics` (3)、`src/hooks` (3)
- 最常引用该目录的仓库内目录：`src/utils` (3)、`src` (1)、`src/components/PromptInput` (1)、`src/screens` (1)、`src/commands/btw` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `processBashCommand.tsx` | 140 | `processBashCommand` | 命令实现或命令适配层；导出符号以 `processBashCommand` 为主，结合所在目录可判断其服务于 `src/utils/processUserInput` 这条功能线。 |
| `processSlashCommand.tsx` | 922 | `looksLikeCommand`, `processSlashCommand`, `formatSkillLoadingMetadata`, `processPromptSlashCommand` | 命令实现或命令适配层；导出符号以 `looksLikeCommand, processSlashCommand, formatSkillLoadingMetadata, processPromptSlashCommand` 为主，结合所在目录可判断其服务于 `src/utils/processUserInput` 这条功能线。 |
| `processTextPrompt.ts` | 100 | `processTextPrompt` | 提示词/提示模板定义；导出符号以 `processTextPrompt` 为主，结合所在目录可判断其服务于 `src/utils/processUserInput` 这条功能线。 |
| `processUserInput.ts` | 605 | `ProcessUserInputContext`, `ProcessUserInputBaseResult`, `processUserInput` | 基础辅助逻辑；导出符号以 `ProcessUserInputContext, ProcessUserInputBaseResult, processUserInput` 为主，结合所在目录可判断其服务于 `src/utils/processUserInput` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

