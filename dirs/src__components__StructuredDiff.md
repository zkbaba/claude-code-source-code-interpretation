# 目录说明：`src/components/StructuredDiff`

## 目录定位
该目录是 `src/components` 下的子模块，围绕 `StructuredDiff` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/components/StructuredDiff`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.tsx` x 1、`.ts` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`utils` (1)、`src/ink` (1)、`src` (1)、`src/utils` (1)
- 最常引用该目录的仓库内目录：`src/components` (4)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `Fallback.tsx` | 487 | `LineObject`, `StructuredDiffFallback`, `transformLinesToObjects`, `processAdjacentLines`, `calculateWordDiffs`, `numberDiffLines` | 界面组件或交互视图；导出符号以 `LineObject, StructuredDiffFallback, transformLinesToObjects, processAdjacentLines` 为主，结合所在目录可判断其服务于 `src/components/StructuredDiff` 这条功能线。 |
| `colorDiff.ts` | 37 | `ColorModuleUnavailableReason`, `getColorModuleUnavailableReason`, `expectColorDiff`, `expectColorFile`, `getSyntaxTheme` | 界面组件或交互视图；导出符号以 `ColorModuleUnavailableReason, getColorModuleUnavailableReason, expectColorDiff, expectColorFile` 为主，顶部注释说明：Returns a static reason why the color-diff module is unavailable, or null if available. 'env' = disabled via CLAUDE_C... |

## 直接子目录说明
该目录没有直接子目录。

