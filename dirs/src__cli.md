# 目录说明：`src/cli`

## 目录定位
轻量 CLI 快路径与 headless 处理目录，服务 daemon、后台会话和模板类入口。

## 目录快照
- 相对路径：`src/cli`
- 直接文件数：6
- 直接子目录数：2
- 递归文件数：19
- 主要文件类型：`.ts` x 6

## 依赖关系观察
- 该目录最常引用的仓库内目录：`utils` (62)、`src/utils` (30)、`services/mcp` (11)、`.` (6)、`types` (6)、`utils/permissions` (6)、`entrypoints/sdk` (4)、`bridge` (4)
- 最常引用该目录的仓库内目录：`src/cli/handlers` (2)、`src/commands/mcp` (2)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `exit.ts` | 31 | `cliError`, `cliOk` | 功能实现文件；导出符号以 `cliError, cliOk` 为主，顶部注释说明：CLI exit helpers for subcommand handlers. Consolidates the 4-5 line "print + lint-suppress + exit" block that was cop... |
| `ndjsonSafeStringify.ts` | 32 | `ndjsonSafeStringify` | 功能实现文件；导出符号以 `ndjsonSafeStringify` 为主，顶部注释说明：JSON.stringify emits U+2028/U+2029 raw (valid per ECMA-404). When the |
| `print.ts` | 5594 | `joinPromptValues`, `canBatchWith`, `runHeadless`, `createCanUseToolWithPermissionPrompt`, `getCanUseToolFn`, `removeInterruptedMessage` | 功能实现文件；导出符号以 `joinPromptValues, canBatchWith, runHeadless, createCanUseToolWithPermissionPrompt` 为主，顶部注释说明：biome-ignore-all assist/source/organizeImports: ANT-ONLY import markers must not be reordered |
| `remoteIO.ts` | 255 | `RemoteIO` | 功能实现文件；导出符号以 `RemoteIO` 为主，结合所在目录可判断其服务于 `src/cli` 这条功能线。 |
| `structuredIO.ts` | 859 | `SANDBOX_NETWORK_ACCESS_TOOL_NAME`, `StructuredIO` | 功能实现文件；导出符号以 `SANDBOX_NETWORK_ACCESS_TOOL_NAME, StructuredIO` 为主，结合所在目录可判断其服务于 `src/cli` 这条功能线。 |
| `update.ts` | 422 | `update` | 功能实现文件；导出符号以 `update` 为主，结合所在目录可判断其服务于 `src/cli` 这条功能线。 |

## 直接子目录说明
| 子目录 | 直接文件数 | 直接子目录数 | 说明 |
|---|---:|---:|---|
| [src/cli/handlers](./src__cli__handlers.md) | 6 | 0 | 该目录是 `src/cli` 下的子模块，围绕 `handlers` 这一主题组织实现文件。 |
| [src/cli/transports](./src__cli__transports.md) | 7 | 0 | 该目录是 `src/cli` 下的子模块，围绕 `transports` 这一主题组织实现文件。 |
