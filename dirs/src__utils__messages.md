# 目录说明：`src/utils/messages`

## 目录定位
该目录是 `src/utils` 下的子模块，围绕 `messages` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/utils/messages`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.ts` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (6)、`bootstrap` (2)、`constants` (2)、`entrypoints` (2)、`types` (2)、`services` (1)、`tools/ExitPlanModeTool` (1)、`tools/AgentTool` (1)
- 最常引用该目录的仓库内目录：`src` (2)、`src/components/tasks` (1)、`src/remote` (1)、`src/bridge` (1)、`src/hooks` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `mappers.ts` | 290 | `toInternalMessages`, `toSDKCompactMetadata`, `fromSDKCompactMetadata`, `toSDKMessages`, `localCommandOutputToSDKAssistantMessage`, `toSDKRateLimitInfo` | 基础辅助逻辑；导出符号以 `toInternalMessages, toSDKCompactMetadata, fromSDKCompactMetadata, toSDKMessages` 为主，结合所在目录可判断其服务于 `src/utils/messages` 这条功能线。 |
| `systemInit.ts` | 96 | `sdkCompatToolName`, `SystemInitInputs`, `buildSystemInitMessage` | 基础辅助逻辑；导出符号以 `sdkCompatToolName, SystemInitInputs, buildSystemInitMessage` 为主，结合所在目录可判断其服务于 `src/utils/messages` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

