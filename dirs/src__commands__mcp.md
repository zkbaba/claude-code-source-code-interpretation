# 目录说明：`src/commands/mcp`

## 目录定位
该目录是 `src/commands` 下的子模块，围绕 `mcp` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/commands/mcp`
- 直接文件数：4
- 直接子目录数：0
- 递归文件数：4
- 主要文件类型：`.ts` x 3、`.tsx` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/services/mcp` (6)、`src/utils` (3)、`src/cli` (2)、`src/components/mcp` (2)、`src/services/analytics` (1)、`src` (1)、`src/state` (1)、`src/types` (1)
- 最常引用该目录的仓库内目录：`src` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `addCommand.ts` | 280 | `registerMcpAddCommand` | 命令实现或命令适配层；导出符号以 `registerMcpAddCommand` 为主，顶部注释说明：MCP add CLI subcommand Extracted from main.tsx to enable direct testing. |
| `index.ts` | 12 | 未显式导出或以默认导出为主 | 目录导出或注册入口；文件名指向 `index` 这一职责，结合所在目录可判断其服务于 `src/commands/mcp` 这条功能线。 |
| `mcp.tsx` | 85 | `call` | 界面组件或交互视图；导出符号以 `call` 为主，结合所在目录可判断其服务于 `src/commands/mcp` 这条功能线。 |
| `xaaIdpCommand.ts` | 266 | `registerMcpXaaIdpCommand` | 命令实现或命令适配层；导出符号以 `registerMcpXaaIdpCommand` 为主，顶部注释说明：`claude mcp xaa` — manage the XAA (SEP-990) IdP connection. The IdP connection is user-level: configure once, all XAA... |

## 直接子目录说明
该目录没有直接子目录。

