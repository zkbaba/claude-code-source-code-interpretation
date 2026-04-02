# 目录说明：`src/commands/branch`

## 目录定位
该目录是 `src/commands` 下的子模块，围绕 `branch` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/commands/branch`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.ts` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (4)、`src` (2)、`src/types` (2)、`src/bootstrap` (1)、`src/services/analytics` (1)
- 最常引用该目录的仓库内目录：`src` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `branch.ts` | 296 | `deriveFirstPrompt`, `call` | 命令实现；导出符号以 `deriveFirstPrompt, call` 为主，顶部注释说明：Derive a single-line title base from the first user message. Collapses whitespace — multiline first messages (pasted ... |
| `index.ts` | 14 | 未显式导出或以默认导出为主 | 目录导出或注册入口；文件名指向 `index` 这一职责，顶部注释说明：'fork' alias only when /fork doesn't exist as its own command |

## 直接子目录说明
该目录没有直接子目录。

