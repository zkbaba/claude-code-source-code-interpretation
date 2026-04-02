# 目录说明：`src/services/PromptSuggestion`

## 目录定位
该目录是 `src/services` 下的子模块，围绕 `PromptSuggestion` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/services/PromptSuggestion`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.ts` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (22)、`src/state` (3)、`src/types` (3)、`src/services/analytics` (3)、`src/bootstrap` (2)、`src/utils/hooks` (2)、`src/tools/BashTool` (2)
- 最常引用该目录的仓库内目录：`src/components/PromptInput` (2)、`src` (1)、`src/state` (1)、`src/screens` (1)、`src/tasks/LocalShellTask` (1)、`src/tasks/LocalAgentTask` (1)、`src/hooks` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `promptSuggestion.ts` | 523 | `PromptVariant`, `getPromptVariant`, `shouldEnablePromptSuggestion`, `abortPromptSuggestion`, `getSuggestionSuppressReason`, `tryGenerateSuggestion` | 提示词/提示模板定义；导出符号以 `PromptVariant, getPromptVariant, shouldEnablePromptSuggestion, abortPromptSuggestion` 为主，结合所在目录可判断其服务于 `src/services/PromptSuggestion` 这条功能线。 |
| `speculation.ts` | 991 | `ActiveSpeculationState`, `prepareMessagesForInjection`, `isSpeculationEnabled`, `startSpeculation`, `acceptSpeculation`, `abortSpeculation` | 服务逻辑；导出符号以 `ActiveSpeculationState, prepareMessagesForInjection, isSpeculationEnabled, startSpeculation` 为主，结合所在目录可判断其服务于 `src/services/PromptSuggestion` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

