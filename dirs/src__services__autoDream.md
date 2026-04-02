# 目录说明：`src/services/autoDream`

## 目录定位
该目录是 `src/services` 下的子模块，围绕 `autoDream` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/services/autoDream`
- 直接文件数：4
- 直接子目录数：0
- 递归文件数：4
- 主要文件类型：`.ts` x 4

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (8)、`src/services/analytics` (3)、`src/memdir` (3)、`src/bootstrap` (2)、`src/utils/hooks` (1)、`src/types` (1)、`src` (1)
- 最常引用该目录的仓库内目录：`src/components/memory` (2)、`src/tasks/DreamTask` (1)、`src/utils` (1)、`src/query` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `autoDream.ts` | 324 | `initAutoDream`, `executeAutoDream` | 服务逻辑；导出符号以 `initAutoDream, executeAutoDream` 为主，顶部注释说明：biome-ignore-all assist/source/organizeImports: ANT-ONLY import markers must not be reordered |
| `config.ts` | 21 | `isAutoDreamEnabled` | 配置读取或配置定义；导出符号以 `isAutoDreamEnabled` 为主，顶部注释说明：Leaf config module — intentionally minimal imports so UI components |
| `consolidationLock.ts` | 140 | `readLastConsolidatedAt`, `tryAcquireConsolidationLock`, `rollbackConsolidationLock`, `listSessionsTouchedSince`, `recordConsolidation` | 服务逻辑；导出符号以 `readLastConsolidatedAt, tryAcquireConsolidationLock, rollbackConsolidationLock, listSessionsTouchedSince` 为主，顶部注释说明：Lock file whose mtime IS lastConsolidatedAt. Body is the holder's PID. |
| `consolidationPrompt.ts` | 65 | `buildConsolidationPrompt` | 提示词/提示模板定义；导出符号以 `buildConsolidationPrompt` 为主，顶部注释说明：Extracted from dream.ts so auto-dream ships independently of KAIROS |

## 直接子目录说明
该目录没有直接子目录。

