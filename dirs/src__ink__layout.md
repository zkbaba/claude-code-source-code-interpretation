# 目录说明：`src/ink/layout`

## 目录定位
该目录是 `src/ink` 下的子模块，围绕 `layout` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/ink/layout`
- 直接文件数：4
- 直接子目录数：0
- 递归文件数：4
- 主要文件类型：`.ts` x 4

## 依赖关系观察
- 该目录最常引用的仓库内目录：`native-ts/yoga-layout` (1)
- 最常引用该目录的仓库内目录：`src/ink` (14)、`src/components/design-system` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `engine.ts` | 6 | `createLayoutNode` | 功能实现文件；导出符号以 `createLayoutNode` 为主，结合所在目录可判断其服务于 `src/ink/layout` 这条功能线。 |
| `geometry.ts` | 97 | `Point`, `Size`, `Rectangle`, `Edges`, `edges`, `addEdges` | 功能实现文件；导出符号以 `Point, Size, Rectangle, Edges` 为主，顶部注释说明：Edge insets (padding, margin, border) |
| `node.ts` | 152 | `LayoutEdge`, `LayoutGutter`, `LayoutDisplay`, `LayoutFlexDirection`, `LayoutAlign`, `LayoutJustify` | 功能实现文件；导出符号以 `LayoutEdge, LayoutGutter, LayoutDisplay, LayoutFlexDirection` 为主，顶部注释说明：-- |
| `yoga.ts` | 308 | `YogaLayoutNode`, `createYogaLayoutNode` | 功能实现文件；导出符号以 `YogaLayoutNode, createYogaLayoutNode` 为主，结合所在目录可判断其服务于 `src/ink/layout` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

