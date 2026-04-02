# 目录说明：`src/utils/suggestions`

## 目录定位
该目录是 `src/utils` 下的子模块，围绕 `suggestions` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/utils/suggestions`
- 直接文件数：5
- 直接子目录数：0
- 递归文件数：5
- 主要文件类型：`.ts` x 5

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (6)、`utils` (4)、`src` (2)、`src/components/PromptInput` (2)、`components/PromptInput` (1)、`src/services/mcp` (1)
- 最常引用该目录的仓库内目录：`src/hooks` (4)、`src/components/PromptInput` (2)、`src/components/permissions/rules` (1)、`src/screens` (1)、`src/tools/SkillTool` (1)、`src/utils/processUserInput` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `commandSuggestions.ts` | 567 | `MidInputSlashCommand`, `findMidInputSlashCommand`, `getBestCommandMatch`, `isCommandInput`, `hasCommandArgs`, `formatCommand` | 命令实现或命令适配层；导出符号以 `MidInputSlashCommand, findMidInputSlashCommand, getBestCommandMatch, isCommandInput` 为主，结合所在目录可判断其服务于 `src/utils/suggestions` 这条功能线。 |
| `directoryCompletion.ts` | 263 | `DirectoryEntry`, `PathEntry`, `CompletionOptions`, `PathCompletionOptions`, `parsePartialPath`, `scanDirectory` | 基础辅助逻辑；导出符号以 `DirectoryEntry, PathEntry, CompletionOptions, PathCompletionOptions` 为主，顶部注释说明：Types |
| `shellHistoryCompletion.ts` | 119 | `ShellHistoryMatch`, `clearShellHistoryCache`, `prependToShellHistoryCache`, `getShellHistoryCompletion` | 基础辅助逻辑；导出符号以 `ShellHistoryMatch, clearShellHistoryCache, prependToShellHistoryCache, getShellHistoryCompletion` 为主，顶部注释说明：Result of shell history completion lookup |
| `skillUsageTracking.ts` | 55 | `recordSkillUsage`, `getSkillUsageScore` | 基础辅助逻辑；导出符号以 `recordSkillUsage, getSkillUsageScore` 为主，顶部注释说明：Process-lifetime debounce cache — avoids lock + read + parse on debounced |
| `slackChannelSuggestions.ts` | 209 | `subscribeKnownChannels`, `hasSlackMcpServer`, `getKnownChannelsVersion`, `findSlackChannelPositions`, `getSlackChannelSuggestions`, `clearSlackChannelCache` | 基础辅助逻辑；导出符号以 `subscribeKnownChannels, hasSlackMcpServer, getKnownChannelsVersion, findSlackChannelPositions` 为主，结合所在目录可判断其服务于 `src/utils/suggestions` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

