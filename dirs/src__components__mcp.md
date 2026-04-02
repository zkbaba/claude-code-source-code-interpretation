# 目录说明：`src/components/mcp`

## 目录定位
该目录是 `src/components` 下的子模块，围绕 `mcp` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/components/mcp`
- 直接文件数：12
- 直接子目录数：1
- 递归文件数：13
- 主要文件类型：`.tsx` x 11、`.ts` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src` (18)、`src/components/design-system` (18)、`src/services/mcp` (18)、`src/utils` (14)、`src/components` (13)、`src/hooks` (5)、`src/state` (5)
- 最常引用该目录的仓库内目录：`src/commands/plugin` (5)、`src/commands/mcp` (2)、`src/services/mcp` (1)、`src/screens` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `CapabilitiesSection.tsx` | 61 | `CapabilitiesSection` | 界面组件或交互视图；导出符号以 `CapabilitiesSection` 为主，结合所在目录可判断其服务于 `src/components/mcp` 这条功能线。 |
| `ElicitationDialog.tsx` | 1169 | `ElicitationDialog` | 对话框或弹窗组件；导出符号以 `ElicitationDialog` 为主，顶部注释说明：eslint-disable-next-line custom-rules/prefer-use-keybindings -- raw text input for elicitation form |
| `MCPAgentServerMenu.tsx` | 183 | `MCPAgentServerMenu` | 界面组件或交互视图；导出符号以 `MCPAgentServerMenu` 为主，顶部注释说明：Menu for agent-specific MCP servers. These servers are defined in agent frontmatter and only connect when the agent r... |
| `MCPListPanel.tsx` | 504 | `MCPListPanel` | 界面组件或交互视图；导出符号以 `MCPListPanel` 为主，结合所在目录可判断其服务于 `src/components/mcp` 这条功能线。 |
| `MCPReconnect.tsx` | 167 | `MCPReconnect` | 界面组件或交互视图；导出符号以 `MCPReconnect` 为主，结合所在目录可判断其服务于 `src/components/mcp` 这条功能线。 |
| `MCPRemoteServerMenu.tsx` | 649 | `MCPRemoteServerMenu` | 界面组件或交互视图；导出符号以 `MCPRemoteServerMenu` 为主，结合所在目录可判断其服务于 `src/components/mcp` 这条功能线。 |
| `MCPSettings.tsx` | 398 | `MCPSettings` | 界面组件或交互视图；导出符号以 `MCPSettings` 为主，结合所在目录可判断其服务于 `src/components/mcp` 这条功能线。 |
| `MCPStdioServerMenu.tsx` | 177 | `MCPStdioServerMenu` | 界面组件或交互视图；导出符号以 `MCPStdioServerMenu` 为主，结合所在目录可判断其服务于 `src/components/mcp` 这条功能线。 |
| `MCPToolDetailView.tsx` | 212 | `MCPToolDetailView` | 工具实现或工具适配层；导出符号以 `MCPToolDetailView` 为主，结合所在目录可判断其服务于 `src/components/mcp` 这条功能线。 |
| `MCPToolListView.tsx` | 141 | `MCPToolListView` | 工具实现或工具适配层；导出符号以 `MCPToolListView` 为主，结合所在目录可判断其服务于 `src/components/mcp` 这条功能线。 |
| `McpParsingWarnings.tsx` | 213 | `McpParsingWarnings` | 界面组件或交互视图；导出符号以 `McpParsingWarnings` 为主，结合所在目录可判断其服务于 `src/components/mcp` 这条功能线。 |
| `index.ts` | 9 | `MCPAgentServerMenu`, `MCPListPanel`, `MCPReconnect`, `MCPRemoteServerMenu`, `MCPSettings`, `MCPStdioServerMenu` | 目录导出或注册入口；导出符号以 `MCPAgentServerMenu, MCPListPanel, MCPReconnect, MCPRemoteServerMenu` 为主，结合所在目录可判断其服务于 `src/components/mcp` 这条功能线。 |

## 直接子目录说明
| 子目录 | 直接文件数 | 直接子目录数 | 说明 |
|---|---:|---:|---|
| [src/components/mcp/utils](./src__components__mcp__utils.md) | 1 | 0 | 该目录提供跨模块复用的底层辅助方法和运行时基础设施。 |
