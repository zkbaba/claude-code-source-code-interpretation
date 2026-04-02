# 目录说明：`src/utils/github`

## 目录定位
该目录是 `src/utils` 下的子模块，围绕 `github` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/utils/github`
- 直接文件数：1
- 直接子目录数：0
- 递归文件数：1
- 主要文件类型：`.ts` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (1)
- 最常引用该目录的仓库内目录：`src` (1)、`src/commands/remote-setup` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `ghAuthStatus.ts` | 29 | `GhAuthStatus`, `getGhAuthStatus` | 基础辅助逻辑；导出符号以 `GhAuthStatus, getGhAuthStatus` 为主，顶部注释说明：Returns gh CLI install + auth status for telemetry. Uses which() first (Bun.which — no subprocess) to detect install,... |

## 直接子目录说明
该目录没有直接子目录。

