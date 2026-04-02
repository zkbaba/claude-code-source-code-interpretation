# 目录说明：`src/utils/sandbox`

## 目录定位
该目录是 `src/utils` 下的子模块，围绕 `sandbox` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/utils/sandbox`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.ts` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (5)、`src/utils/settings` (5)、`src/utils/permissions` (2)、`src/bootstrap` (1)、`tools/BashTool` (1)、`tools/FileEditTool` (1)、`tools/FileReadTool` (1)、`tools/WebFetchTool` (1)
- 最常引用该目录的仓库内目录：`src/components/sandbox` (6)、`src/tools/BashTool` (5)、`src/utils` (4)、`src/components` (2)、`src/utils/permissions` (2)、`src/commands/sandbox-toggle` (2)、`src` (1)、`src/components/PromptInput` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `sandbox-adapter.ts` | 985 | `resolvePathPatternForSandbox`, `resolveSandboxFilesystemPath`, `shouldAllowManagedSandboxDomainsOnly`, `convertToSandboxRuntimeConfig`, `addToExcludedCommands`, `ISandboxManager` | 基础辅助逻辑；导出符号以 `resolvePathPatternForSandbox, resolveSandboxFilesystemPath, shouldAllowManagedSandboxDomainsOnly, convertToSandboxRuntimeConfig` 为主，顶部注释说明：Adapter layer that wraps @anthropic-ai/sandbox-runtime with Claude CLI-specific integrations. This file provides the ... |
| `sandbox-ui-utils.ts` | 12 | `removeSandboxViolationTags` | 通用辅助逻辑；导出符号以 `removeSandboxViolationTags` 为主，顶部注释说明：UI utilities for sandbox violations These utilities are used for displaying sandbox-related information in the UI |

## 直接子目录说明
该目录没有直接子目录。

