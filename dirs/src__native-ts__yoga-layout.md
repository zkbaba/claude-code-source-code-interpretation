# 目录说明：`src/native-ts/yoga-layout`

## 目录定位
该目录是 `src/native-ts` 下的子模块，围绕 `yoga-layout` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/native-ts/yoga-layout`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.ts` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：未发现明显的仓库内导入，或以被动资源/纯文档为主。
- 最常引用该目录的仓库内目录：未发现明显的反向引用，可能是入口目录、纯文档目录或特性裁剪目录。

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `enums.ts` | 134 | `Align`, `BoxSizing`, `Dimension`, `Direction`, `Display`, `Edge` | 功能实现文件；导出符号以 `Align, BoxSizing, Dimension, Direction` 为主，顶部注释说明：Yoga enums — ported from yoga-layout/src/generated/YGEnums.ts Kept as `const` objects (not TS enums) per repo convent... |
| `index.ts` | 2578 | `Value`, `MeasureFunction`, `Size`, `Config`, `Node`, `getYogaCounters` | 目录导出或注册入口；导出符号以 `Value, MeasureFunction, Size, Config` 为主，结合所在目录可判断其服务于 `src/native-ts/yoga-layout` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

