# 目录说明：`src/commands/extra-usage`

## 目录定位
该目录是 `src/commands` 下的子模块，围绕 `extra-usage` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/commands/extra-usage`
- 直接文件数：4
- 直接子目录数：0
- 递归文件数：4
- 主要文件类型：`.ts` x 3、`.tsx` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (7)、`src/services/api` (3)、`src` (2)、`src/types` (1)、`src/commands/login` (1)、`src/bootstrap` (1)
- 最常引用该目录的仓库内目录：`src/commands/rate-limit-options` (2)、`src` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `extra-usage-core.ts` | 118 | `runExtraUsage` | 命令实现；导出符号以 `runExtraUsage` 为主，结合所在目录可判断其服务于 `src/commands/extra-usage` 这条功能线。 |
| `extra-usage-noninteractive.ts` | 16 | `call` | 命令实现；导出符号以 `call` 为主，结合所在目录可判断其服务于 `src/commands/extra-usage` 这条功能线。 |
| `extra-usage.tsx` | 17 | `call` | 界面组件或交互视图；导出符号以 `call` 为主，结合所在目录可判断其服务于 `src/commands/extra-usage` 这条功能线。 |
| `index.ts` | 31 | `extraUsage`, `extraUsageNonInteractive` | 目录导出或注册入口；导出符号以 `extraUsage, extraUsageNonInteractive` 为主，结合所在目录可判断其服务于 `src/commands/extra-usage` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

