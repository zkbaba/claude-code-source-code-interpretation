# 目录说明：`src/entrypoints/sdk`

## 目录定位
该目录是 `src/entrypoints` 下的子模块，围绕 `sdk` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/entrypoints/sdk`
- 直接文件数：3
- 直接子目录数：0
- 递归文件数：3
- 主要文件类型：`.ts` x 3

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (2)
- 最常引用该目录的仓库内目录：`src/bridge` (5)、`src/remote` (3)、`src/entrypoints` (2)、`src/services/api` (2)、`src/server` (1)、`src/utils` (1)、`src/hooks` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `controlSchemas.ts` | 663 | `JSONRPCMessagePlaceholder`, `SDKHookCallbackMatcherSchema`, `SDKControlInitializeRequestSchema`, `SDKControlInitializeResponseSchema`, `SDKControlInterruptRequestSchema`, `SDKControlPermissionRequestSchema` | schema 或约束定义；导出符号以 `JSONRPCMessagePlaceholder, SDKHookCallbackMatcherSchema, SDKControlInitializeRequestSchema, SDKControlInitializeResponseSchema` 为主，顶部注释说明：SDK Control Schemas - Zod schemas for the control protocol. These schemas define the control protocol between SDK imp... |
| `coreSchemas.ts` | 1889 | `ModelUsageSchema`, `OutputFormatTypeSchema`, `BaseOutputFormatSchema`, `JsonSchemaOutputFormatSchema`, `OutputFormatSchema`, `ApiKeySourceSchema` | schema 或约束定义；导出符号以 `ModelUsageSchema, OutputFormatTypeSchema, BaseOutputFormatSchema, JsonSchemaOutputFormatSchema` 为主，顶部注释说明：SDK Core Schemas - Zod schemas for serializable SDK data types. These schemas are the single source of truth for SDK ... |
| `coreTypes.ts` | 62 | `HOOK_EVENTS`, `EXIT_REASONS` | 类型定义；导出符号以 `HOOK_EVENTS, EXIT_REASONS` 为主，顶部注释说明：SDK Core Types - Common serializable types used by both SDK consumers and SDK builders. |

## 直接子目录说明
该目录没有直接子目录。

