# 目录说明：`src/tools/ConfigTool`

## 目录定位
该目录是 `src/tools` 下的子模块，围绕 `ConfigTool` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/tools/ConfigTool`
- 直接文件数：5
- 直接子目录数：0
- 递归文件数：5
- 主要文件类型：`.ts` x 4、`.tsx` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (9)、`src/utils/model` (3)、`src` (2)、`src/services/analytics` (1)、`src/utils/settings` (1)、`src/components` (1)、`src/voice` (1)
- 最常引用该目录的仓库内目录：`src` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `ConfigTool.ts` | 467 | `Input`, `Output`, `ConfigTool` | 配置读取或配置定义；导出符号以 `Input, Output, ConfigTool` 为主，结合所在目录可判断其服务于 `src/tools/ConfigTool` 这条功能线。 |
| `UI.tsx` | 38 | `renderToolUseMessage`, `renderToolResultMessage`, `renderToolUseRejectedMessage` | 界面组件或交互视图；导出符号以 `renderToolUseMessage, renderToolResultMessage, renderToolUseRejectedMessage` 为主，结合所在目录可判断其服务于 `src/tools/ConfigTool` 这条功能线。 |
| `constants.ts` | 1 | `CONFIG_TOOL_NAME` | 常量定义；导出符号以 `CONFIG_TOOL_NAME` 为主，结合所在目录可判断其服务于 `src/tools/ConfigTool` 这条功能线。 |
| `prompt.ts` | 93 | `DESCRIPTION`, `generatePrompt` | 提示词/提示模板定义；导出符号以 `DESCRIPTION, generatePrompt` 为主，顶部注释说明：Generate the prompt documentation from the registry |
| `supportedSettings.ts` | 211 | `SUPPORTED_SETTINGS`, `isSupported`, `getConfig`, `getAllKeys`, `getOptionsForSetting`, `getPath` | 工具实现；导出符号以 `SUPPORTED_SETTINGS, isSupported, getConfig, getAllKeys` 为主，顶部注释说明：AppState keys that can be synced for immediate UI effect |

## 直接子目录说明
该目录没有直接子目录。

