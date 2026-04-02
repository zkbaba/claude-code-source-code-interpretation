# 目录说明：`src/components/permissions/FilePermissionDialog`

## 目录定位
该目录是 `src/components/permissions` 下的子模块，围绕 `FilePermissionDialog` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/components/permissions/FilePermissionDialog`
- 直接文件数：5
- 直接子目录数：0
- 递归文件数：5
- 主要文件类型：`.ts` x 3、`.tsx` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (9)、`src/components/permissions` (6)、`src` (5)、`src/utils/permissions` (4)、`src/services/analytics` (4)、`src/components/CustomSelect` (2)、`src/keybindings` (2)
- 最常引用该目录的仓库内目录：`src/components/permissions/FilesystemPermissionRequest` (2)、`src/components/permissions/FileEditPermissionRequest` (2)、`src/components/permissions/FileWritePermissionRequest` (2)、`src/components` (1)、`src/components/permissions/NotebookEditPermissionRequest` (1)、`src/components/permissions/SedEditPermissionRequest` (1)、`src/hooks` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `FilePermissionDialog.tsx` | 204 | `FilePermissionDialogProps`, `FilePermissionDialog` | 对话框或弹窗组件；导出符号以 `FilePermissionDialogProps, FilePermissionDialog` 为主，结合所在目录可判断其服务于 `src/components/permissions/FilePermissionDialog` 这条功能线。 |
| `ideDiffConfig.ts` | 42 | `FileEdit`, `IDEDiffConfig`, `IDEDiffChangeInput`, `IDEDiffSupport`, `createSingleEditDiffConfig` | 配置读取或配置定义；导出符号以 `FileEdit, IDEDiffConfig, IDEDiffChangeInput, IDEDiffSupport` 为主，结合所在目录可判断其服务于 `src/components/permissions/FilePermissionDialog` 这条功能线。 |
| `permissionOptions.tsx` | 177 | `isInClaudeFolder`, `isInGlobalClaudeFolder`, `PermissionOption`, `PermissionOptionWithLabel`, `FileOperationType`, `getFilePermissionOptions` | 权限相关逻辑；导出符号以 `isInClaudeFolder, isInGlobalClaudeFolder, PermissionOption, PermissionOptionWithLabel` 为主，顶部注释说明：Check if a path is within the project's .claude/ folder. This is used to determine whether to show the special ".clau... |
| `useFilePermissionDialog.ts` | 212 | `ToolInput`, `UseFilePermissionDialogProps`, `UseFilePermissionDialogResult`, `useFilePermissionDialog` | 对话框或弹窗组件；导出符号以 `ToolInput, UseFilePermissionDialogProps, UseFilePermissionDialogResult, useFilePermissionDialog` 为主，结合所在目录可判断其服务于 `src/components/permissions/FilePermissionDialog` 这条功能线。 |
| `usePermissionHandler.ts` | 185 | `PermissionHandlerParams`, `PermissionHandlerOptions`, `PERMISSION_HANDLERS` | 权限相关逻辑；导出符号以 `PermissionHandlerParams, PermissionHandlerOptions, PERMISSION_HANDLERS` 为主，结合所在目录可判断其服务于 `src/components/permissions/FilePermissionDialog` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

