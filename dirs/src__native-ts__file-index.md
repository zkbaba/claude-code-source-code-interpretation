# 目录说明：`src/native-ts/file-index`

## 目录定位
该目录是 `src/native-ts` 下的子模块，围绕 `file-index` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/native-ts/file-index`
- 直接文件数：1
- 直接子目录数：0
- 递归文件数：1
- 主要文件类型：`.ts` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：未发现明显的仓库内导入，或以被动资源/纯文档为主。
- 最常引用该目录的仓库内目录：`src/hooks` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `index.ts` | 370 | `SearchResult`, `FileIndex`, `yieldToEventLoop`, `CHUNK_MS` | 目录导出或注册入口；导出符号以 `SearchResult, FileIndex, yieldToEventLoop, CHUNK_MS` 为主，顶部注释说明：Pure-TypeScript port of vendor/file-index-src (Rust NAPI module). The native module wraps nucleo (https://github.com/... |

## 直接子目录说明
该目录没有直接子目录。

