# 目录说明：`src/services/tools`

## 目录定位
该目录实现模型可调用的工具能力，是代理执行动作的直接承载层。

## 目录快照
- 相对路径：`src/services/tools`
- 直接文件数：4
- 直接子目录数：0
- 递归文件数：4
- 主要文件类型：`.ts` x 4

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (20)、`src/types` (7)、`src/services/mcp` (6)、`src` (5)、`src/hooks` (4)、`src/tools/BashTool` (4)、`services/analytics` (4)
- 最常引用该目录的仓库内目录：`src` (2)、`src/utils` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `StreamingToolExecutor.ts` | 530 | `StreamingToolExecutor` | 工具实现或工具适配层；导出符号以 `StreamingToolExecutor` 为主，顶部注释说明：Executes tools as they stream in with concurrency control. - Concurrent-safe tools can execute in parallel with other... |
| `toolExecution.ts` | 1745 | `HOOK_TIMING_DISPLAY_THRESHOLD_MS`, `classifyToolError`, `MessageUpdateLazy`, `McpServerType`, `buildSchemaNotSentHint` | 工具实现或工具适配层；导出符号以 `HOOK_TIMING_DISPLAY_THRESHOLD_MS, classifyToolError, MessageUpdateLazy, McpServerType` 为主，结合所在目录可判断其服务于 `src/services/tools` 这条功能线。 |
| `toolHooks.ts` | 650 | `PostToolUseHooksResult`, `resolveHookPermissionDecision` | 工具实现或工具适配层；导出符号以 `PostToolUseHooksResult, resolveHookPermissionDecision` 为主，结合所在目录可判断其服务于 `src/services/tools` 这条功能线。 |
| `toolOrchestration.ts` | 188 | `MessageUpdate` | 工具实现或工具适配层；导出符号以 `MessageUpdate` 为主，结合所在目录可判断其服务于 `src/services/tools` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

