# 目录说明：`src/plugins`

## 目录定位
插件注册与内建插件入口目录，负责 bunded plugin 初始化。

## 目录快照
- 相对路径：`src/plugins`
- 直接文件数：1
- 直接子目录数：1
- 递归文件数：2
- 主要文件类型：`.ts` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src` (1)、`src/skills` (1)、`src/types` (1)、`src/utils/settings` (1)
- 最常引用该目录的仓库内目录：`src` (1)、`src/services/plugins` (1)、`src/utils/plugins` (1)、`src/commands/plugin` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `builtinPlugins.ts` | 159 | `BUILTIN_MARKETPLACE_NAME`, `registerBuiltinPlugin`, `isBuiltinPluginId`, `getBuiltinPluginDefinition`, `getBuiltinPlugins`, `getBuiltinPluginSkillCommands` | 功能实现文件；导出符号以 `BUILTIN_MARKETPLACE_NAME, registerBuiltinPlugin, isBuiltinPluginId, getBuiltinPluginDefinition` 为主，顶部注释说明：Built-in Plugin Registry Manages built-in plugins that ship with the CLI and can be enabled/disabled by users via the... |

## 直接子目录说明
| 子目录 | 直接文件数 | 直接子目录数 | 说明 |
|---|---:|---:|---|
| [src/plugins/bundled](./src__plugins__bundled.md) | 1 | 0 | 该目录是 `src/plugins` 下的子模块，围绕 `bundled` 这一主题组织实现文件。 |
