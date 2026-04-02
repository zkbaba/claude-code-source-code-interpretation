# 目录说明：`src/utils/memory`

## 目录定位
该目录是 `src/utils` 下的子模块，围绕 `memory` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/utils/memory`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.ts` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (1)
- 最常引用该目录的仓库内目录：`src/utils` (2)、`src/components/memory` (1)、`src/services/compact` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `types.ts` | 12 | `MEMORY_TYPE_VALUES`, `MemoryType` | 类型定义；导出符号以 `MEMORY_TYPE_VALUES, MemoryType` 为主，结合所在目录可判断其服务于 `src/utils/memory` 这条功能线。 |
| `versions.ts` | 8 | `projectIsInGitRepo` | 基础辅助逻辑；导出符号以 `projectIsInGitRepo` 为主，顶部注释说明：Note: This is used to check git repo status synchronously |

## 直接子目录说明
该目录没有直接子目录。

