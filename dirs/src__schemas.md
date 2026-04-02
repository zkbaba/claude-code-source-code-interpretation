# 目录说明：`src/schemas`

## 目录定位
该目录是 `src` 下的子模块，围绕 `schemas` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/schemas`
- 直接文件数：1
- 直接子目录数：0
- 递归文件数：1
- 主要文件类型：`.ts` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`entrypoints` (1)、`src/utils` (1)、`src/utils/shell` (1)
- 最常引用该目录的仓库内目录：`src/utils/settings` (1)、`src/utils/plugins` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `hooks.ts` | 222 | `HookCommandSchema`, `HookMatcherSchema`, `HooksSchema`, `HookCommand`, `BashCommandHook`, `PromptHook` | hook 或 hook 执行逻辑；导出符号以 `HookCommandSchema, HookMatcherSchema, HooksSchema, HookCommand` 为主，顶部注释说明：Hook Zod schemas extracted to break import cycles. This file contains hook-related schema definitions that were origi... |

## 直接子目录说明
该目录没有直接子目录。

