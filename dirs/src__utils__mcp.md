# 目录说明：`src/utils/mcp`

## 目录定位
该目录是 `src/utils` 下的子模块，围绕 `mcp` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/utils/mcp`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.ts` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (5)、`src/services/api` (1)
- 最常引用该目录的仓库内目录：`src/components/mcp` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `dateTimeParser.ts` | 121 | `DateTimeParseResult`, `parseNaturalLanguageDateTime`, `looksLikeISO8601` | 解析逻辑；导出符号以 `DateTimeParseResult, parseNaturalLanguageDateTime, looksLikeISO8601` 为主，顶部注释说明：Parse natural language date/time input into ISO 8601 format using Haiku. Examples: - "tomorrow at 3pm" → "2025-10-15T... |
| `elicitationValidation.ts` | 336 | `ValidationResult`, `isEnumSchema`, `isMultiSelectEnumSchema`, `getMultiSelectValues`, `getMultiSelectLabels`, `getMultiSelectLabel` | 校验逻辑；导出符号以 `ValidationResult, isEnumSchema, isMultiSelectEnumSchema, getMultiSelectValues` 为主，顶部注释说明：Check if schema is a single-select enum (either legacy `enum` format or new `oneOf` format) |

## 直接子目录说明
该目录没有直接子目录。

