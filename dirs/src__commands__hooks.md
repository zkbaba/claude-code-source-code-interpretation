# 目录说明：`src/commands/hooks`

## 目录定位
该目录主要放置 hooks，用于封装状态派生、副作用和复用交互逻辑。

## 目录快照
- 相对路径：`src/commands/hooks`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.tsx` x 1、`.ts` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src` (2)、`src/components/hooks` (1)、`src/services/analytics` (1)、`src/types` (1)
- 最常引用该目录的仓库内目录：`src` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `hooks.tsx` | 13 | `call` | hook 或 hook 执行逻辑；导出符号以 `call` 为主，结合所在目录可判断其服务于 `src/commands/hooks` 这条功能线。 |
| `index.ts` | 11 | 未显式导出或以默认导出为主 | 目录导出或注册入口；文件名指向 `index` 这一职责，结合所在目录可判断其服务于 `src/commands/hooks` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

