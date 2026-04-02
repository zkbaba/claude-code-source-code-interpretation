# 目录说明：`src/commands/copy`

## 目录定位
该目录是 `src/commands` 下的子模块，围绕 `copy` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/commands/copy`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.tsx` x 1、`.ts` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src` (3)、`src/components/design-system` (3)、`src/utils` (3)、`src/components/CustomSelect` (2)、`src/types` (2)、`src/ink/events` (1)、`src/ink` (1)、`src/ink/termio` (1)
- 最常引用该目录的仓库内目录：`src` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `copy.tsx` | 371 | `collectRecentAssistantTexts`, `fileExtension`, `call` | 界面组件或交互视图；导出符号以 `collectRecentAssistantTexts, fileExtension, call` 为主，结合所在目录可判断其服务于 `src/commands/copy` 这条功能线。 |
| `index.ts` | 15 | 未显式导出或以默认导出为主 | 目录导出或注册入口；文件名指向 `index` 这一职责，顶部注释说明：Copy command - minimal metadata only. Implementation is lazy-loaded from copy.tsx to reduce startup time. |

## 直接子目录说明
该目录没有直接子目录。

