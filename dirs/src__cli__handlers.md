# 目录说明：`src/cli/handlers`

## 目录定位
该目录是 `src/cli` 下的子模块，围绕 `handlers` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/cli/handlers`
- 直接文件数：6
- 直接子目录数：0
- 递归文件数：6
- 主要文件类型：`.ts` x 4、`.tsx` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (22)、`src/utils/plugins` (11)、`src/services/mcp` (6)、`src/services/analytics` (4)、`src/services/oauth` (4)、`src` (3)、`src/state` (3)、`src/tools/AgentTool` (2)
- 最常引用该目录的仓库内目录：`src/components` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `agents.ts` | 70 | `agentsHandler` | 功能实现文件；导出符号以 `agentsHandler` 为主，顶部注释说明：Agents subcommand handler — prints the list of configured agents. Dynamically imported only when `claude agents` runs. |
| `auth.ts` | 330 | `installOAuthTokens`, `authLogin`, `authStatus`, `authLogout` | 功能实现文件；导出符号以 `installOAuthTokens, authLogin, authStatus, authLogout` 为主，结合所在目录可判断其服务于 `src/cli/handlers` 这条功能线。 |
| `autoMode.ts` | 170 | `autoModeDefaultsHandler`, `autoModeConfigHandler`, `autoModeCritiqueHandler` | 功能实现文件；导出符号以 `autoModeDefaultsHandler, autoModeConfigHandler, autoModeCritiqueHandler` 为主，顶部注释说明：Auto mode subcommand handlers — dump default/merged classifier rules and critique user-written rules. Dynamically imp... |
| `mcp.tsx` | 362 | `mcpServeHandler`, `mcpRemoveHandler`, `mcpListHandler`, `mcpGetHandler`, `mcpAddJsonHandler`, `mcpAddFromDesktopHandler` | 界面组件或交互视图；导出符号以 `mcpServeHandler, mcpRemoveHandler, mcpListHandler, mcpGetHandler` 为主，顶部注释说明：MCP subcommand handlers — extracted from main.tsx for lazy loading. These are dynamically imported only when the corr... |
| `plugins.ts` | 878 | `handleMarketplaceError`, `pluginValidateHandler`, `pluginListHandler`, `marketplaceAddHandler`, `marketplaceListHandler`, `marketplaceRemoveHandler` | 功能实现文件；导出符号以 `handleMarketplaceError, pluginValidateHandler, pluginListHandler, marketplaceAddHandler` 为主，顶部注释说明：Plugin and marketplace subcommand handlers — extracted from main.tsx for lazy loading. These are dynamically imported... |
| `util.tsx` | 110 | `setupTokenHandler`, `doctorHandler`, `installHandler` | 界面组件或交互视图；导出符号以 `setupTokenHandler, doctorHandler, installHandler` 为主，顶部注释说明：Miscellaneous subcommand handlers — extracted from main.tsx for lazy loading. setup-token, doctor, install |

## 直接子目录说明
该目录没有直接子目录。

