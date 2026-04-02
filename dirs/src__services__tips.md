# 目录说明：`src/services/tips`

## 目录定位
该目录是 `src/services` 下的子模块，围绕 `tips` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/services/tips`
- 直接文件数：3
- 直接子目录数：0
- 递归文件数：3
- 主要文件类型：`.ts` x 3

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (11)、`src/utils/plugins` (3)、`utils` (2)、`src/services/analytics` (2)、`src/services/api` (2)、`utils/settings` (1)、`src/commands/terminalSetup` (1)
- 最常引用该目录的仓库内目录：未发现明显的反向引用，可能是入口目录、纯文档目录或特性裁剪目录。

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `tipHistory.ts` | 17 | `recordTipShown`, `getSessionsSinceLastShown` | 服务逻辑；导出符号以 `recordTipShown, getSessionsSinceLastShown` 为主，结合所在目录可判断其服务于 `src/services/tips` 这条功能线。 |
| `tipRegistry.ts` | 686 | `getRelevantTips` | 服务逻辑；导出符号以 `getRelevantTips` 为主，结合所在目录可判断其服务于 `src/services/tips` 这条功能线。 |
| `tipScheduler.ts` | 58 | `selectTipWithLongestTimeSinceShown`, `getTipToShowOnSpinner`, `recordShownTip` | 服务逻辑；导出符号以 `selectTipWithLongestTimeSinceShown, getTipToShowOnSpinner, recordShownTip` 为主，结合所在目录可判断其服务于 `src/services/tips` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

