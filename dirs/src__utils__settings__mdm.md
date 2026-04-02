# 目录说明：`src/utils/settings/mdm`

## 目录定位
该目录是 `src/utils/settings` 下的子模块，围绕 `mdm` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/utils/settings/mdm`
- 直接文件数：3
- 直接子目录数：0
- 递归文件数：3
- 主要文件类型：`.ts` x 3

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (6)、`src/utils/settings` (3)
- 最常引用该目录的仓库内目录：`src` (2)、`src/utils/settings` (2)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `constants.ts` | 81 | `MACOS_PREFERENCE_DOMAIN`, `WINDOWS_REGISTRY_KEY_PATH_HKLM`, `WINDOWS_REGISTRY_KEY_PATH_HKCU`, `WINDOWS_REGISTRY_VALUE_NAME`, `PLUTIL_PATH`, `PLUTIL_ARGS_PREFIX` | 常量定义；导出符号以 `MACOS_PREFERENCE_DOMAIN, WINDOWS_REGISTRY_KEY_PATH_HKLM, WINDOWS_REGISTRY_KEY_PATH_HKCU, WINDOWS_REGISTRY_VALUE_NAME` 为主，顶部注释说明：Shared constants and path builders for MDM settings modules. This module has ZERO heavy imports (only `os`) — safe to... |
| `rawRead.ts` | 130 | `RawReadResult`, `fireRawRead`, `startMdmRawRead`, `getMdmRawReadPromise` | 基础辅助逻辑；导出符号以 `RawReadResult, fireRawRead, startMdmRawRead, getMdmRawReadPromise` 为主，顶部注释说明：Minimal module for firing MDM subprocess reads without blocking the event loop. Has minimal imports — only child_proc... |
| `settings.ts` | 316 | `startMdmSettingsLoad`, `ensureMdmSettingsLoaded`, `getMdmSettings`, `getHkcuSettings`, `clearMdmSettingsCache`, `setMdmSettingsCache` | 基础辅助逻辑；导出符号以 `startMdmSettingsLoad, ensureMdmSettingsLoaded, getMdmSettings, getHkcuSettings` 为主，顶部注释说明：MDM (Mobile Device Management) profile enforcement for Claude Code managed settings. Reads enterprise settings from O... |

## 直接子目录说明
该目录没有直接子目录。

