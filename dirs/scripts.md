# 目录说明：`scripts`

## 目录定位
构建与源码整理脚本目录，用于准备反编译源码、替换桩模块和执行打包。

## 目录快照
- 相对路径：`scripts`
- 直接文件数：4
- 直接子目录数：0
- 递归文件数：4
- 主要文件类型：`.mjs` x 4

## 依赖关系观察
- 该目录最常引用的仓库内目录：`scripts/src/entrypoints` (2)、`.` (1)、`stubs` (1)
- 最常引用该目录的仓库内目录：未发现明显的反向引用，可能是入口目录、纯文档目录或特性裁剪目录。

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `build.mjs` | 245 | 未显式导出或以默认导出为主 | 功能实现文件；文件名指向 `build` 这一职责，顶部注释说明：build.mjs — Best-effort build of Claude Code v2.1.88 from source ⚠️ IMPORTANT: A complete rebuild requires the Bun ru... |
| `prepare-src.mjs` | 115 | `ffi`, `dlopen` | 功能实现文件；导出符号以 `ffi, dlopen` 为主，顶部注释说明：prepare-src.mjs — Pre-build source transformation This script patches the source tree to make it compilable without B... |
| `stub-modules.mjs` | 158 | 未显式导出或以默认导出为主 | 功能实现文件；文件名指向 `stub / modules` 这一职责，顶部注释说明：stub-modules.mjs — Create stub files for all missing feature-gated modules Run: node scripts/stub-modules.mjs Then: n... |
| `transform.mjs` | 143 | 未显式导出或以默认导出为主 | 功能实现文件；文件名指向 `transform` 这一职责，顶部注释说明：build.mjs — Build Claude Code from source using esbuild Strategy: 1. Copy src/ → build-src/ (working copy) 2. Transfo... |

## 直接子目录说明
该目录没有直接子目录。

