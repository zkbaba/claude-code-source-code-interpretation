# 目录说明：`src/tools/ExitPlanModeTool`

## 目录定位
该目录是 `src/tools` 下的子模块，围绕 `ExitPlanModeTool` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/tools/ExitPlanModeTool`
- 直接文件数：4
- 直接子目录数：0
- 递归文件数：4
- 主要文件类型：`.ts` x 3、`.tsx` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (13)、`src` (3)、`src/services/analytics` (2)、`src/utils/permissions` (2)、`components` (2)、`src/bootstrap` (1)、`src/tools/AgentTool` (1)
- 最常引用该目录的仓库内目录：`src/components/permissions/ExitPlanModePermissionRequest` (2)、`src/utils` (2)、`src` (1)、`src/components/tasks` (1)、`src/constants` (1)、`src/state` (1)、`src/skills/bundled` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `ExitPlanModeV2Tool.ts` | 493 | `AllowedPrompt`, `_sdkInputSchema`, `outputSchema`, `Output`, `ExitPlanModeV2Tool` | 工具实现或工具适配层；导出符号以 `AllowedPrompt, _sdkInputSchema, outputSchema, Output` 为主，结合所在目录可判断其服务于 `src/tools/ExitPlanModeTool` 这条功能线。 |
| `UI.tsx` | 82 | `renderToolUseMessage`, `renderToolResultMessage`, `renderToolUseRejectedMessage` | 界面组件或交互视图；导出符号以 `renderToolUseMessage, renderToolResultMessage, renderToolUseRejectedMessage` 为主，结合所在目录可判断其服务于 `src/tools/ExitPlanModeTool` 这条功能线。 |
| `constants.ts` | 2 | `EXIT_PLAN_MODE_TOOL_NAME`, `EXIT_PLAN_MODE_V2_TOOL_NAME` | 常量定义；导出符号以 `EXIT_PLAN_MODE_TOOL_NAME, EXIT_PLAN_MODE_V2_TOOL_NAME` 为主，结合所在目录可判断其服务于 `src/tools/ExitPlanModeTool` 这条功能线。 |
| `prompt.ts` | 29 | `EXIT_PLAN_MODE_V2_TOOL_PROMPT` | 提示词/提示模板定义；导出符号以 `EXIT_PLAN_MODE_V2_TOOL_PROMPT` 为主，顶部注释说明：External stub for ExitPlanModeTool prompt - excludes Ant-only allowedPrompts section |

## 直接子目录说明
该目录没有直接子目录。

