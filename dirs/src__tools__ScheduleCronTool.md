# 目录说明：`src/tools/ScheduleCronTool`

## 目录定位
该目录是 `src/tools` 下的子模块，围绕 `ScheduleCronTool` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/tools/ScheduleCronTool`
- 直接文件数：5
- 直接子目录数：0
- 递归文件数：5
- 主要文件类型：`.ts` x 4、`.tsx` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (16)、`src` (6)、`src/bootstrap` (1)、`src/components` (1)、`src/services/analytics` (1)
- 最常引用该目录的仓库内目录：`src` (3)、`src/services/tips` (1)、`src/cli` (1)、`src/constants` (1)、`src/skills/bundled` (1)、`src/hooks` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `CronCreateTool.ts` | 157 | `CreateOutput`, `CronCreateTool` | 工具实现或工具适配层；导出符号以 `CreateOutput, CronCreateTool` 为主，结合所在目录可判断其服务于 `src/tools/ScheduleCronTool` 这条功能线。 |
| `CronDeleteTool.ts` | 95 | `DeleteOutput`, `CronDeleteTool` | 工具实现或工具适配层；导出符号以 `DeleteOutput, CronDeleteTool` 为主，结合所在目录可判断其服务于 `src/tools/ScheduleCronTool` 这条功能线。 |
| `CronListTool.ts` | 97 | `ListOutput`, `CronListTool` | 工具实现或工具适配层；导出符号以 `ListOutput, CronListTool` 为主，结合所在目录可判断其服务于 `src/tools/ScheduleCronTool` 这条功能线。 |
| `UI.tsx` | 60 | `renderCreateToolUseMessage`, `renderCreateResultMessage`, `renderDeleteToolUseMessage`, `renderDeleteResultMessage`, `renderListToolUseMessage`, `renderListResultMessage` | 界面组件或交互视图；导出符号以 `renderCreateToolUseMessage, renderCreateResultMessage, renderDeleteToolUseMessage, renderDeleteResultMessage` 为主，结合所在目录可判断其服务于 `src/tools/ScheduleCronTool` 这条功能线。 |
| `prompt.ts` | 135 | `DEFAULT_MAX_AGE_DAYS`, `isKairosCronEnabled`, `isDurableCronEnabled`, `CRON_CREATE_TOOL_NAME`, `CRON_DELETE_TOOL_NAME`, `CRON_LIST_TOOL_NAME` | 提示词/提示模板定义；导出符号以 `DEFAULT_MAX_AGE_DAYS, isKairosCronEnabled, isDurableCronEnabled, CRON_CREATE_TOOL_NAME` 为主，结合所在目录可判断其服务于 `src/tools/ScheduleCronTool` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

