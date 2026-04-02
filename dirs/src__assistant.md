# 目录说明：`src/assistant`

## 目录定位
该目录是 `src` 下的子模块，围绕 `assistant` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/assistant`
- 直接文件数：1
- 直接子目录数：0
- 递归文件数：1
- 主要文件类型：`.ts` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/constants` (1)、`src/entrypoints` (1)、`src/utils` (1)、`src/utils/teleport` (1)
- 最常引用该目录的仓库内目录：`src` (3)、`src/bridge` (1)、`src/hooks` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `sessionHistory.ts` | 87 | `HISTORY_PAGE_SIZE`, `HistoryPage`, `HistoryAuthCtx`, `createHistoryAuthCtx`, `fetchLatestEvents`, `fetchOlderEvents` | 功能实现文件；导出符号以 `HISTORY_PAGE_SIZE, HistoryPage, HistoryAuthCtx, createHistoryAuthCtx` 为主，顶部注释说明：Chronological order within the page. |

## 直接子目录说明
该目录没有直接子目录。

