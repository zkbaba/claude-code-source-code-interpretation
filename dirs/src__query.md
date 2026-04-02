# 目录说明：`src/query`

## 目录定位
主查询流程辅助目录，封装 token 预算、依赖裁剪和查询配置。

## 目录快照
- 相对路径：`src/query`
- 直接文件数：4
- 直接子目录数：0
- 递归文件数：4
- 主要文件类型：`.ts` x 4

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (12)、`src/types` (3)、`src/services/analytics` (2)、`src/services/compact` (2)、`src/bootstrap` (1)、`src/services/api` (1)、`src/keybindings` (1)、`src/memdir` (1)
- 最常引用该目录的仓库内目录：`src` (5)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `config.ts` | 46 | `QueryConfig`, `buildQueryConfig` | 配置读取或配置定义；导出符号以 `QueryConfig, buildQueryConfig` 为主，顶部注释说明：-- config |
| `deps.ts` | 40 | `QueryDeps`, `productionDeps` | 功能实现文件；导出符号以 `QueryDeps, productionDeps` 为主，顶部注释说明：-- deps |
| `stopHooks.ts` | 473 | 未显式导出或以默认导出为主 | hook 或 hook 执行逻辑；文件名指向 `stop / Hooks` 这一职责，结合所在目录可判断其服务于 `src/query` 这条功能线。 |
| `tokenBudget.ts` | 93 | `BudgetTracker`, `createBudgetTracker`, `TokenBudgetDecision`, `checkTokenBudget` | 功能实现文件；导出符号以 `BudgetTracker, createBudgetTracker, TokenBudgetDecision, checkTokenBudget` 为主，结合所在目录可判断其服务于 `src/query` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

