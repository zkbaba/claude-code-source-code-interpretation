# 目录说明：`src/commands/logout`

## 目录定位
该目录是 `src/commands` 下的子模块，围绕 `logout` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/commands/logout`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.ts` x 1、`.tsx` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (7)、`src` (2)、`src/bridge` (1)、`src/services/analytics` (1)、`src/services/api` (1)、`src/services/policyLimits` (1)、`src/services/remoteManagedSettings` (1)、`src/utils/secureStorage` (1)
- 最常引用该目录的仓库内目录：`src` (1)、`src/cli/handlers` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `index.ts` | 10 | 未显式导出或以默认导出为主 | 目录导出或注册入口；文件名指向 `index` 这一职责，结合所在目录可判断其服务于 `src/commands/logout` 这条功能线。 |
| `logout.tsx` | 82 | `performLogout`, `clearAuthRelatedCaches`, `call` | 界面组件或交互视图；导出符号以 `performLogout, clearAuthRelatedCaches, call` 为主，顶部注释说明：flushTelemetry is loaded lazily to avoid pulling in ~1.1MB of OpenTelemetry at startup |

## 直接子目录说明
该目录没有直接子目录。

