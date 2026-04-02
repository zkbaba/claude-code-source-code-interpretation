# 目录说明：`src/utils/filePersistence`

## 目录定位
该目录是 `src/utils` 下的子模块，围绕 `filePersistence` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/utils/filePersistence`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.ts` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (5)、`src/services/analytics` (1)、`src/services/api` (1)、`src/utils/teleport` (1)
- 最常引用该目录的仓库内目录：`src/utils` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `filePersistence.ts` | 287 | `runFilePersistence`, `executeFilePersistence`, `isFilePersistenceEnabled` | 基础辅助逻辑；导出符号以 `runFilePersistence, executeFilePersistence, isFilePersistenceEnabled` 为主，顶部注释说明：File persistence orchestrator This module provides the main orchestration logic for persisting files at the end of ea... |
| `outputsScanner.ts` | 126 | `logDebug`, `getEnvironmentKind`, `findModifiedFiles` | 基础辅助逻辑；导出符号以 `logDebug, getEnvironmentKind, findModifiedFiles` 为主，顶部注释说明：Outputs directory scanner for file persistence This module provides utilities to: - Detect the session type from envi... |

## 直接子目录说明
该目录没有直接子目录。

