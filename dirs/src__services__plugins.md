# 目录说明：`src/services/plugins`

## 目录定位
该目录是 `src/services` 下的子模块，围绕 `plugins` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/services/plugins`
- 直接文件数：3
- 直接子目录数：0
- 递归文件数：3
- 主要文件类型：`.ts` x 3

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils/plugins` (20)、`src/utils` (11)、`src/services/analytics` (2)、`src/state` (1)、`src/utils/telemetry` (1)、`src/bootstrap` (1)、`src/plugins` (1)
- 最常引用该目录的仓库内目录：`src/utils/plugins` (3)、`src` (1)、`src/cli/handlers` (1)、`src/commands/plugin` (1)、`src/commands/thinkback` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `PluginInstallationManager.ts` | 184 | `performBackgroundPluginInstallations` | 资源或生命周期管理器；导出符号以 `performBackgroundPluginInstallations` 为主，顶部注释说明：Background plugin and marketplace installation manager This module handles automatic installation of plugins and mark... |
| `pluginCliCommands.ts` | 344 | `installPlugin`, `uninstallPlugin`, `enablePlugin`, `disablePlugin`, `disableAllPlugins`, `updatePluginCli` | 命令实现或命令适配层；导出符号以 `installPlugin, uninstallPlugin, enablePlugin, disablePlugin` 为主，顶部注释说明：CLI command wrappers for plugin operations This module provides thin wrappers around the core plugin operations that ... |
| `pluginOperations.ts` | 1088 | `VALID_INSTALLABLE_SCOPES`, `InstallableScope`, `VALID_UPDATE_SCOPES`, `assertInstallableScope`, `isInstallableScope`, `getProjectPathForScope` | 服务逻辑；导出符号以 `VALID_INSTALLABLE_SCOPES, InstallableScope, VALID_UPDATE_SCOPES, assertInstallableScope` 为主，顶部注释说明：Core plugin operations (install, uninstall, enable, disable, update) This module provides pure library functions that... |

## 直接子目录说明
该目录没有直接子目录。

