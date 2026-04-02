# 目录说明：`src/commands/clear`

## 目录定位
该目录是 `src/commands` 下的子模块，围绕 `clear` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/commands/clear`
- 直接文件数：4
- 直接子目录数：0
- 递归文件数：4
- 主要文件类型：`.ts` x 4

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (15)、`src` (3)、`src/services/api` (3)、`src/types` (3)、`src/bootstrap` (2)、`src/hooks` (2)、`src/constants` (1)
- 最常引用该目录的仓库内目录：`src` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `caches.ts` | 144 | `clearSessionCaches` | 命令实现；导出符号以 `clearSessionCaches` 为主，顶部注释说明：Session cache clearing utilities. This module is imported at startup by main.tsx, so keep imports minimal. |
| `clear.ts` | 7 | `call` | 命令实现；导出符号以 `call` 为主，结合所在目录可判断其服务于 `src/commands/clear` 这条功能线。 |
| `conversation.ts` | 251 | `clearConversation` | 命令实现；导出符号以 `clearConversation` 为主，顶部注释说明：Conversation clearing utility. This module has heavier dependencies and should be lazy-loaded when possible. |
| `index.ts` | 19 | 未显式导出或以默认导出为主 | 目录导出或注册入口；文件名指向 `index` 这一职责，顶部注释说明：Clear command - minimal metadata only. Implementation is lazy-loaded from clear.ts to reduce startup time. Utility fu... |

## 直接子目录说明
该目录没有直接子目录。

