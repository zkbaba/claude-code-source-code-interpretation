# 目录说明：`src/tools/TeamDeleteTool`

## 目录定位
该目录是 `src/tools` 下的子模块，围绕 `TeamDeleteTool` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/tools/TeamDeleteTool`
- 直接文件数：4
- 直接子目录数：0
- 递归文件数：4
- 主要文件类型：`.ts` x 3、`.tsx` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (5)、`src/utils/swarm` (3)、`src/services/analytics` (2)、`src` (2)
- 最常引用该目录的仓库内目录：`src` (1)、`src/coordinator` (1)、`src/utils/swarm` (1)、`src/utils/permissions` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `TeamDeleteTool.ts` | 139 | `Output`, `Input`, `TeamDeleteTool` | 工具实现或工具适配层；导出符号以 `Output, Input, TeamDeleteTool` 为主，结合所在目录可判断其服务于 `src/tools/TeamDeleteTool` 这条功能线。 |
| `UI.tsx` | 20 | `renderToolUseMessage`, `renderToolResultMessage` | 界面组件或交互视图；导出符号以 `renderToolUseMessage, renderToolResultMessage` 为主，结合所在目录可判断其服务于 `src/tools/TeamDeleteTool` 这条功能线。 |
| `constants.ts` | 1 | `TEAM_DELETE_TOOL_NAME` | 常量定义；导出符号以 `TEAM_DELETE_TOOL_NAME` 为主，结合所在目录可判断其服务于 `src/tools/TeamDeleteTool` 这条功能线。 |
| `prompt.ts` | 16 | `getPrompt` | 提示词/提示模板定义；导出符号以 `getPrompt` 为主，结合所在目录可判断其服务于 `src/tools/TeamDeleteTool` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

