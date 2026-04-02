# 目录说明：`src/utils/shell`

## 目录定位
该目录是 `src/utils` 下的子模块，围绕 `shell` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/utils/shell`
- 直接文件数：10
- 直接子目录数：0
- 递归文件数：10
- 主要文件类型：`.ts` x 10

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (16)、`src/utils/bash` (6)、`src/services/analytics` (2)、`src/services/api` (2)、`src/constants` (1)、`src/utils/settings` (1)、`src/tools/BashTool` (1)
- 最常引用该目录的仓库内目录：`src/utils` (9)、`src/tools/PowerShellTool` (6)、`src/tools/BashTool` (2)、`src/utils/powershell` (2)、`src/utils/bash` (2)、`src/utils/permissions` (2)、`src/utils/processUserInput` (2)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `bashProvider.ts` | 255 | `createBashShellProvider` | Provider/上下文注入层；导出符号以 `createBashShellProvider` 为主，结合所在目录可判断其服务于 `src/utils/shell` 这条功能线。 |
| `outputLimits.ts` | 14 | `BASH_MAX_OUTPUT_UPPER_LIMIT`, `BASH_MAX_OUTPUT_DEFAULT`, `getMaxOutputLength` | 基础辅助逻辑；导出符号以 `BASH_MAX_OUTPUT_UPPER_LIMIT, BASH_MAX_OUTPUT_DEFAULT, getMaxOutputLength` 为主，结合所在目录可判断其服务于 `src/utils/shell` 这条功能线。 |
| `powershellDetection.ts` | 107 | `findPowerShell`, `getCachedPowerShellPath`, `PowerShellEdition`, `getPowerShellEdition`, `resetPowerShellCache` | 基础辅助逻辑；导出符号以 `findPowerShell, getCachedPowerShellPath, PowerShellEdition, getPowerShellEdition` 为主，顶部注释说明：Attempts to find PowerShell on the system via PATH. Prefers pwsh (PowerShell Core 7+), falls back to powershell (5.1)... |
| `powershellProvider.ts` | 123 | `buildPowerShellArgs`, `createPowerShellProvider` | Provider/上下文注入层；导出符号以 `buildPowerShellArgs, createPowerShellProvider` 为主，顶部注释说明：PowerShell invocation flags + command. Shared by the provider's getSpawnArgs and the hook spawn path in hooks.ts so t... |
| `prefix.ts` | 367 | `CommandPrefixResult`, `CommandSubcommandPrefixResult`, `PrefixExtractorConfig`, `createCommandPrefixExtractor`, `createSubcommandPrefixExtractor` | 基础辅助逻辑；导出符号以 `CommandPrefixResult, CommandSubcommandPrefixResult, PrefixExtractorConfig, createCommandPrefixExtractor` 为主，顶部注释说明：Shared command prefix extraction using Haiku LLM This module provides a factory for creating command prefix extractor... |
| `readOnlyCommandValidation.ts` | 1893 | `FlagArgType`, `ExternalCommandConfig`, `GIT_READ_ONLY_COMMANDS`, `GH_READ_ONLY_COMMANDS`, `DOCKER_READ_ONLY_COMMANDS`, `RIPGREP_READ_ONLY_COMMANDS` | 命令实现或命令适配层；导出符号以 `FlagArgType, ExternalCommandConfig, GIT_READ_ONLY_COMMANDS, GH_READ_ONLY_COMMANDS` 为主，顶部注释说明：Shared command validation maps for shell tools (BashTool, PowerShellTool, etc.). Exports complete command configurati... |
| `resolveDefaultShell.ts` | 14 | `resolveDefaultShell` | 基础辅助逻辑；导出符号以 `resolveDefaultShell` 为主，顶部注释说明：Resolve the default shell for input-box `!` commands. Resolution order (docs/design/ps-shell-selection.md §4.2): sett... |
| `shellProvider.ts` | 33 | `SHELL_TYPES`, `ShellType`, `DEFAULT_HOOK_SHELL`, `ShellProvider` | Provider/上下文注入层；导出符号以 `SHELL_TYPES, ShellType, DEFAULT_HOOK_SHELL, ShellProvider` 为主，顶部注释说明：Build the full command string including all shell-specific setup. For bash: source snapshot, session env, disable ext... |
| `shellToolUtils.ts` | 22 | `SHELL_TOOL_NAMES`, `isPowerShellToolEnabled` | 通用辅助逻辑；导出符号以 `SHELL_TOOL_NAMES, isPowerShellToolEnabled` 为主，顶部注释说明：Runtime gate for PowerShellTool. Windows-only (the permission engine uses Win32-specific path normalizations). Ant de... |
| `specPrefix.ts` | 241 | `DEPTH_RULES`, `buildPrefix` | 基础辅助逻辑；导出符号以 `DEPTH_RULES, buildPrefix` 为主，顶部注释说明：Fig-spec-driven command prefix extraction. Given a command name + args array + its @withfig/autocomplete spec, walks ... |

## 直接子目录说明
该目录没有直接子目录。

