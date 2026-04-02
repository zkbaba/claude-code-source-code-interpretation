# 目录说明：`src/vim`

## 目录定位
该目录是 `src` 下的子模块，围绕 `vim` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/vim`
- 直接文件数：5
- 直接子目录数：0
- 递归文件数：5
- 主要文件类型：`.ts` x 5

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (6)
- 最常引用该目录的仓库内目录：`src/hooks` (3)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `motions.ts` | 82 | `resolveMotion`, `isInclusiveMotion`, `isLinewiseMotion` | 功能实现文件；导出符号以 `resolveMotion, isInclusiveMotion, isLinewiseMotion` 为主，顶部注释说明：Vim Motion Functions Pure functions for resolving vim motions to cursor positions. |
| `operators.ts` | 556 | `OperatorContext`, `executeOperatorMotion`, `executeOperatorFind`, `executeOperatorTextObj`, `executeLineOp`, `executeX` | 功能实现文件；导出符号以 `OperatorContext, executeOperatorMotion, executeOperatorFind, executeOperatorTextObj` 为主，顶部注释说明：Vim Operator Functions Pure functions for executing vim operators (delete, change, yank, etc.) |
| `textObjects.ts` | 186 | `TextObjectRange`, `findTextObject` | 功能实现文件；导出符号以 `TextObjectRange, findTextObject` 为主，顶部注释说明：Vim Text Object Finding Functions for finding text object boundaries (iw, aw, i", a(, etc.) |
| `transitions.ts` | 490 | `TransitionContext`, `TransitionResult`, `transition` | 功能实现文件；导出符号以 `TransitionContext, TransitionResult, transition` 为主，顶部注释说明：Vim State Transition Table This is the scannable source of truth for state transitions. To understand what happens in... |
| `types.ts` | 199 | `Operator`, `FindType`, `TextObjScope`, `VimState`, `CommandState`, `PersistentState` | 类型定义；导出符号以 `Operator, FindType, TextObjScope, VimState` 为主，结合所在目录可判断其服务于 `src/vim` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

