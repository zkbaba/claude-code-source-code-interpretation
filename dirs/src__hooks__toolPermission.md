# 目录说明：`src/hooks/toolPermission`

## 目录定位
该目录是 `src/hooks` 下的子模块，围绕 `toolPermission` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/hooks/toolPermission`
- 直接文件数：2
- 直接子目录数：1
- 递归文件数：5
- 主要文件类型：`.ts` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (5)、`services/analytics` (4)、`src/utils/permissions` (3)、`src` (2)、`src/tools/BashTool` (2)、`src/types` (2)、`src/components/permissions` (1)
- 最常引用该目录的仓库内目录：`src/hooks/toolPermission/handlers` (5)、`src/hooks` (2)、`src/services/tools` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `PermissionContext.ts` | 388 | `createPermissionContext`, `createPermissionQueueOps`, `createResolveOnce` | 上下文状态定义；导出符号以 `createPermissionContext, createPermissionQueueOps, createResolveOnce` 为主，结合所在目录可判断其服务于 `src/hooks/toolPermission` 这条功能线。 |
| `permissionLogging.ts` | 238 | `isCodeEditingTool`, `buildCodeEditToolAttributes`, `logPermissionDecision` | 权限相关逻辑；导出符号以 `isCodeEditingTool, buildCodeEditToolAttributes, logPermissionDecision` 为主，顶部注释说明：Centralized analytics/telemetry logging for tool permission decisions. |

## 直接子目录说明
| 子目录 | 直接文件数 | 直接子目录数 | 说明 |
|---|---:|---:|---|
| [src/hooks/toolPermission/handlers](./src__hooks__toolPermission__handlers.md) | 3 | 0 | 该目录围绕 `handlers` 组织实现文件，通常承担同名功能域或同一类资源的聚合职责。 |
