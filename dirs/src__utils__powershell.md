# 目录说明：`src/utils/powershell`

## 目录定位
该目录是 `src/utils` 下的子模块，围绕 `powershell` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/utils/powershell`
- 直接文件数：3
- 直接子目录数：0
- 递归文件数：3
- 主要文件类型：`.ts` x 3

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (4)、`src/utils/shell` (2)、`src/utils/permissions` (1)、`src/utils/bash` (1)
- 最常引用该目录的仓库内目录：`src/tools/PowerShellTool` (11)、`src/components/permissions/PowerShellPermissionRequest` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `dangerousCmdlets.ts` | 185 | `FILEPATH_EXECUTION_CMDLETS`, `DANGEROUS_SCRIPT_BLOCK_CMDLETS`, `MODULE_LOADING_CMDLETS`, `NETWORK_CMDLETS`, `ALIAS_HIJACK_CMDLETS`, `WMI_CIM_CMDLETS` | 基础辅助逻辑；导出符号以 `FILEPATH_EXECUTION_CMDLETS, DANGEROUS_SCRIPT_BLOCK_CMDLETS, MODULE_LOADING_CMDLETS, NETWORK_CMDLETS` 为主，顶部注释说明：Shared constants for PowerShell cmdlets that execute arbitrary code. These lists are consumed by both the permission-... |
| `parser.ts` | 1804 | `CommandElementChild`, `ParsedCommandElement`, `ParsedPowerShellCommand`, `RawCommandElement`, `RawRedirection`, `RawPipelineElement` | 解析逻辑；导出符号以 `CommandElementChild, ParsedCommandElement, ParsedPowerShellCommand, RawCommandElement` 为主，顶部注释说明：--------------------------------------------------------------------------- |
| `staticPrefix.ts` | 316 | `getCommandPrefixStatic`, `getCompoundCommandPrefixesStatic` | 基础辅助逻辑；导出符号以 `getCommandPrefixStatic, getCompoundCommandPrefixesStatic` 为主，顶部注释说明：PowerShell static command prefix extraction. Mirrors bash's getCommandPrefixStatic / getCompoundCommandPrefixesStatic... |

## 直接子目录说明
该目录没有直接子目录。

