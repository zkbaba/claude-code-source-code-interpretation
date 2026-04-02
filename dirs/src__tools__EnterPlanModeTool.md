# 目录说明：`src/tools/EnterPlanModeTool`

## 目录定位
该目录是 `src/tools` 下的子模块，围绕 `EnterPlanModeTool` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/tools/EnterPlanModeTool`
- 直接文件数：4
- 直接子目录数：0
- 递归文件数：4
- 主要文件类型：`.ts` x 3、`.tsx` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src` (4)、`src/utils` (4)、`src/utils/permissions` (2)、`src/bootstrap` (1)、`constants` (1)、`utils/permissions` (1)、`src/types` (1)
- 最常引用该目录的仓库内目录：`src` (1)、`src/constants` (1)、`src/skills/bundled` (1)、`src/utils/permissions` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `EnterPlanModeTool.ts` | 126 | `Output`, `EnterPlanModeTool` | 工具实现或工具适配层；导出符号以 `Output, EnterPlanModeTool` 为主，结合所在目录可判断其服务于 `src/tools/EnterPlanModeTool` 这条功能线。 |
| `UI.tsx` | 33 | `renderToolUseMessage`, `renderToolResultMessage`, `renderToolUseRejectedMessage` | 界面组件或交互视图；导出符号以 `renderToolUseMessage, renderToolResultMessage, renderToolUseRejectedMessage` 为主，结合所在目录可判断其服务于 `src/tools/EnterPlanModeTool` 这条功能线。 |
| `constants.ts` | 1 | `ENTER_PLAN_MODE_TOOL_NAME` | 常量定义；导出符号以 `ENTER_PLAN_MODE_TOOL_NAME` 为主，结合所在目录可判断其服务于 `src/tools/EnterPlanModeTool` 这条功能线。 |
| `prompt.ts` | 170 | `getEnterPlanModeToolPrompt` | 提示词/提示模板定义；导出符号以 `getEnterPlanModeToolPrompt` 为主，结合所在目录可判断其服务于 `src/tools/EnterPlanModeTool` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

