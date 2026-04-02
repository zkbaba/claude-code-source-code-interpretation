# 目录说明：`src/bootstrap`

## 目录定位
该目录是 `src` 下的子模块，围绕 `bootstrap` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/bootstrap`
- 直接文件数：1
- 直接子目录数：0
- 递归文件数：1
- 主要文件类型：`.ts` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`utils/settings` (3)、`types` (2)、`utils` (2)、`utils/model` (2)、`entrypoints` (1)、`tools/AgentTool` (1)
- 最常引用该目录的仓库内目录：`src/utils` (55)、`src/hooks/notifs` (12)、`src/utils/plugins` (9)、`src` (8)、`src/components` (8)、`src/tools/AgentTool` (8)、`src/hooks` (7)、`src/services/mcp` (6)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `state.ts` | 1758 | `ChannelEntry`, `AttributedCounter`, `getSessionId`, `regenerateSessionId`, `getParentSessionId`, `switchSession` | 状态存取与派生逻辑；导出符号以 `ChannelEntry, AttributedCounter, getSessionId, regenerateSessionId` 为主，结合所在目录可判断其服务于 `src/bootstrap` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

