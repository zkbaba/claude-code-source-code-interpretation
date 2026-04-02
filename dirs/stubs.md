# 目录说明：`stubs`

## 目录定位
构建期占位和宏声明目录，用于补齐 bundle 宏、全局类型与桩实现。

## 目录快照
- 相对路径：`stubs`
- 直接文件数：4
- 直接子目录数：0
- 递归文件数：4
- 主要文件类型：`.ts` x 4

## 依赖关系观察
- 该目录最常引用的仓库内目录：未发现明显的仓库内导入，或以被动资源/纯文档为主。
- 最常引用该目录的仓库内目录：`scripts` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `bun-bundle.ts` | 4 | `feature` | 功能实现文件；导出符号以 `feature` 为主，顶部注释说明：Stub for bun:bundle — feature() is compile-time in Bun; replaced by build script |
| `global.d.ts` | 11 | 未显式导出或以默认导出为主 | 类型声明；文件名指向 `global.d` 这一职责，顶部注释说明：Global type for MACRO compile-time constants |
| `macros.d.ts` | 15 | 未显式导出或以默认导出为主 | 类型声明；文件名指向 `macros.d` 这一职责，顶部注释说明：Compile-time macros injected by Bun's bundler. These are replaced with string literals during bundling. For our sourc... |
| `macros.ts` | 20 | 未显式导出或以默认导出为主 | 功能实现文件；文件名指向 `macros` 这一职责，顶部注释说明：Global compile-time MACRO constants |

## 直接子目录说明
该目录没有直接子目录。

