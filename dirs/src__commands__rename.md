# 目录说明：`src/commands/rename`

## 目录定位
该目录是 `src/commands` 下的子模块，围绕 `rename` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/commands/rename`
- 直接文件数：3
- 直接子目录数：0
- 递归文件数：3
- 主要文件类型：`.ts` x 3

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (9)、`src/types` (2)、`src` (2)、`src/services/api` (1)、`src/bootstrap` (1)、`src/bridge` (1)
- 最常引用该目录的仓库内目录：`src` (1)、`src/components/permissions/ExitPlanModePermissionRequest` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `generateSessionName.ts` | 67 | `generateSessionName` | 命令实现；导出符号以 `generateSessionName` 为主，结合所在目录可判断其服务于 `src/commands/rename` 这条功能线。 |
| `index.ts` | 12 | 未显式导出或以默认导出为主 | 目录导出或注册入口；文件名指向 `index` 这一职责，结合所在目录可判断其服务于 `src/commands/rename` 这条功能线。 |
| `rename.ts` | 87 | `call` | 命令实现；导出符号以 `call` 为主，结合所在目录可判断其服务于 `src/commands/rename` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

