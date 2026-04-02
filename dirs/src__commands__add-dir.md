# 目录说明：`src/commands/add-dir`

## 目录定位
该目录是 `src/commands` 下的子模块，围绕 `add-dir` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/commands/add-dir`
- 直接文件数：3
- 直接子目录数：0
- 递归文件数：3
- 主要文件类型：`.ts` x 2、`.tsx` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src` (4)、`src/utils/permissions` (3)、`src/utils` (2)、`src/bootstrap` (1)、`src/components` (1)、`src/components/permissions/rules` (1)、`src/types` (1)、`src/utils/sandbox` (1)
- 最常引用该目录的仓库内目录：`src` (1)、`src/components/permissions/rules` (1)、`src/utils/permissions` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `add-dir.tsx` | 126 | `call` | 界面组件或交互视图；导出符号以 `call` 为主，结合所在目录可判断其服务于 `src/commands/add-dir` 这条功能线。 |
| `index.ts` | 11 | 未显式导出或以默认导出为主 | 目录导出或注册入口；文件名指向 `index` 这一职责，结合所在目录可判断其服务于 `src/commands/add-dir` 这条功能线。 |
| `validation.ts` | 110 | `AddDirectoryResult`, `validateDirectoryForWorkspace`, `addDirHelpMessage` | 校验逻辑；导出符号以 `AddDirectoryResult, validateDirectoryForWorkspace, addDirHelpMessage` 为主，结合所在目录可判断其服务于 `src/commands/add-dir` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

