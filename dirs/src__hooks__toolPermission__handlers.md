# 目录说明：`src/hooks/toolPermission/handlers`

## 目录定位
该目录围绕 `handlers` 组织实现文件，通常承担同名功能域或同一类资源的聚合职责。

## 目录快照
- 相对路径：`src/hooks/toolPermission/handlers`
- 直接文件数：3
- 直接子目录数：0
- 递归文件数：3
- 主要文件类型：`.ts` x 3

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils/permissions` (7)、`src/utils` (6)、`src/hooks/toolPermission` (5)、`src/services/mcp` (3)、`src/types` (2)、`src/tools/BashTool` (2)、`utils` (1)、`src/bootstrap` (1)
- 最常引用该目录的仓库内目录：`src/hooks` (3)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `coordinatorHandler.ts` | 65 | `handleCoordinatorPermission` | 功能实现文件；导出符号以 `handleCoordinatorPermission` 为主，顶部注释说明：Handles the coordinator worker permission flow. For coordinator workers, automated checks (hooks and classifier) are ... |
| `interactiveHandler.ts` | 536 | `handleInteractivePermission` | 功能实现文件；导出符号以 `handleInteractivePermission` 为主，结合所在目录可判断其服务于 `src/hooks/toolPermission/handlers` 这条功能线。 |
| `swarmWorkerHandler.ts` | 159 | `handleSwarmWorkerPermission` | 功能实现文件；导出符号以 `handleSwarmWorkerPermission` 为主，结合所在目录可判断其服务于 `src/hooks/toolPermission/handlers` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

