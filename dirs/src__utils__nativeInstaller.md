# 目录说明：`src/utils/nativeInstaller`

## 目录定位
该目录是 `src/utils` 下的子模块，围绕 `nativeInstaller` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/utils/nativeInstaller`
- 直接文件数：5
- 直接子目录数：0
- 递归文件数：5
- 主要文件类型：`.ts` x 5

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (35)、`services/analytics` (2)、`src/services/analytics` (1)
- 最常引用该目录的仓库内目录：`src/utils` (4)、`src/components` (3)、`src` (1)、`src/screens` (1)、`src/commands` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `download.ts` | 523 | `ARTIFACTORY_REGISTRY_URL`, `getLatestVersionFromArtifactory`, `getLatestVersionFromBinaryRepo`, `getLatestVersion`, `downloadVersionFromArtifactory`, `downloadVersionFromBinaryRepo` | 基础辅助逻辑；导出符号以 `ARTIFACTORY_REGISTRY_URL, getLatestVersionFromArtifactory, getLatestVersionFromBinaryRepo, getLatestVersion` 为主，顶部注释说明：Download functionality for native installer Handles downloading Claude binaries from various sources: - Artifactory N... |
| `index.ts` | 18 | `checkInstall`, `cleanupNpmInstallations`, `cleanupOldVersions`, `cleanupShellAliases`, `installLatest`, `lockCurrentVersion` | 目录导出或注册入口；导出符号以 `checkInstall, cleanupNpmInstallations, cleanupOldVersions, cleanupShellAliases` 为主，顶部注释说明：Re-export only the functions that are actually used |
| `installer.ts` | 1708 | `VERSION_RETENTION_COUNT`, `SetupMessage`, `getPlatform`, `getBinaryName`, `removeDirectoryIfEmpty`, `checkInstall` | 基础辅助逻辑；导出符号以 `VERSION_RETENTION_COUNT, SetupMessage, getPlatform, getBinaryName` 为主，顶部注释说明：Native Installer Implementation This module implements the file-based native installer system described in docs/nativ... |
| `packageManagers.ts` | 336 | `PackageManager`, `getOsRelease`, `detectMise`, `detectAsdf`, `detectHomebrew`, `detectWinget` | 资源或生命周期管理器；导出符号以 `PackageManager, getOsRelease, detectMise, detectAsdf` 为主，顶部注释说明：Package manager detection for Claude CLI |
| `pidLock.ts` | 433 | `isPidBasedLockingEnabled`, `VersionLockContent`, `LockInfo`, `isProcessRunning`, `readLockContent`, `isLockActive` | 基础辅助逻辑；导出符号以 `isPidBasedLockingEnabled, VersionLockContent, LockInfo, isProcessRunning` 为主，顶部注释说明：PID-Based Version Locking This module provides PID-based locking for running Claude Code versions. Unlike mtime-based... |

## 直接子目录说明
该目录没有直接子目录。

