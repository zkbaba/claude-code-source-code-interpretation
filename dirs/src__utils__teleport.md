# 目录说明：`src/utils/teleport`

## 目录定位
该目录是 `src/utils` 下的子模块，围绕 `teleport` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/utils/teleport`
- 直接文件数：4
- 直接子目录数：0
- 递归文件数：4
- 主要文件类型：`.ts` x 4

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (16)、`constants` (2)、`services/oauth` (2)、`src/utils/settings` (2)、`services/analytics` (1)、`src/services/analytics` (1)、`src/services/api` (1)
- 最常引用该目录的仓库内目录：`src/services/api` (5)、`src/hooks` (4)、`src/utils` (3)、`src/components` (2)、`src/utils/background/remote` (2)、`src/commands/remote-setup` (2)、`src` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `api.ts` | 466 | `CCR_BYOC_BETA`, `isTransientNetworkError`, `axiosGetWithRetry`, `SessionStatus`, `GitSource`, `KnowledgeBaseSource` | 远程 API 调用封装；导出符号以 `CCR_BYOC_BETA, isTransientNetworkError, axiosGetWithRetry, SessionStatus` 为主，顶部注释说明：Checks if an axios error is a transient network error that should be retried |
| `environmentSelection.ts` | 77 | `EnvironmentSelectionInfo`, `getEnvironmentSelectionInfo` | 基础辅助逻辑；导出符号以 `EnvironmentSelectionInfo, getEnvironmentSelectionInfo` 为主，顶部注释说明：Gets information about available environments and the currently selected one. @returns Promise<EnvironmentSelectionIn... |
| `environments.ts` | 120 | `EnvironmentKind`, `EnvironmentState`, `EnvironmentResource`, `EnvironmentListResponse`, `fetchEnvironments`, `createDefaultCloudEnvironment` | 基础辅助逻辑；导出符号以 `EnvironmentKind, EnvironmentState, EnvironmentResource, EnvironmentListResponse` 为主，顶部注释说明：Fetches the list of available environments from the Environment API @returns Promise<EnvironmentResource[]> Array of ... |
| `gitBundle.ts` | 292 | `BundleUploadResult`, `createAndUploadGitBundle` | 基础辅助逻辑；导出符号以 `BundleUploadResult, createAndUploadGitBundle` 为主，顶部注释说明：Git bundle creation + upload for CCR seed-bundle seeding. Flow: 1. git stash create → update-ref refs/seed/stash (mak... |

## 直接子目录说明
该目录没有直接子目录。

