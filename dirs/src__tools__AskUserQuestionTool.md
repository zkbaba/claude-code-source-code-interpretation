# 目录说明：`src/tools/AskUserQuestionTool`

## 目录定位
该目录是 `src/tools` 下的子模块，围绕 `AskUserQuestionTool` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/tools/AskUserQuestionTool`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.tsx` x 1、`.ts` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src` (3)、`bootstrap` (1)、`components` (1)、`constants` (1)、`utils/permissions` (1)、`src/utils` (1)、`src/tools/ExitPlanModeTool` (1)
- 最常引用该目录的仓库内目录：`src/components/permissions/AskUserQuestionPermissionRequest` (6)、`src/constants` (2)、`src/skills/bundled` (2)、`src` (1)、`src/components/tasks` (1)、`src/components/permissions` (1)、`src/tools/EnterPlanModeTool` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `AskUserQuestionTool.tsx` | 266 | `_sdkInputSchema`, `_sdkOutputSchema`, `Question`, `QuestionOption`, `Output`, `AskUserQuestionTool` | 工具实现或工具适配层；导出符号以 `_sdkInputSchema, _sdkOutputSchema, Question, QuestionOption` 为主，结合所在目录可判断其服务于 `src/tools/AskUserQuestionTool` 这条功能线。 |
| `prompt.ts` | 44 | `ASK_USER_QUESTION_TOOL_NAME`, `ASK_USER_QUESTION_TOOL_CHIP_WIDTH`, `DESCRIPTION`, `PREVIEW_FEATURE_PROMPT`, `ASK_USER_QUESTION_TOOL_PROMPT` | 提示词/提示模板定义；导出符号以 `ASK_USER_QUESTION_TOOL_NAME, ASK_USER_QUESTION_TOOL_CHIP_WIDTH, DESCRIPTION, PREVIEW_FEATURE_PROMPT` 为主，结合所在目录可判断其服务于 `src/tools/AskUserQuestionTool` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

