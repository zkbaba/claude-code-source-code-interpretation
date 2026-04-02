# 目录说明：`src/utils/claudeInChrome`

## 目录定位
该目录是 `src/utils` 下的子模块，围绕 `claudeInChrome` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/utils/claudeInChrome`
- 直接文件数：7
- 直接子目录数：0
- 递归文件数：7
- 主要文件类型：`.ts` x 6、`.tsx` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (22)、`src/services/analytics` (6)、`src/services/mcp` (2)、`src/bootstrap` (1)、`src/components` (1)、`src/ink` (1)、`src` (1)
- 最常引用该目录的仓库内目录：`src/services/mcp` (3)、`src` (2)、`src/skills/bundled` (2)、`src/utils` (2)、`src/hooks` (2)、`src/commands/chrome` (2)、`src/components` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `chromeNativeHost.ts` | 527 | `sendChromeMessage`, `runChromeNativeHost` | 基础辅助逻辑；导出符号以 `sendChromeMessage, runChromeNativeHost` 为主，顶部注释说明：biome-ignore-all lint/suspicious/noConsole: file uses console intentionally |
| `common.ts` | 540 | `CLAUDE_IN_CHROME_MCP_SERVER_NAME`, `CHROMIUM_BROWSERS`, `BROWSER_DETECTION_ORDER`, `getAllBrowserDataPaths`, `getAllNativeMessagingHostsDirs`, `getAllWindowsRegistryKeys` | 基础辅助逻辑；导出符号以 `CLAUDE_IN_CHROME_MCP_SERVER_NAME, CHROMIUM_BROWSERS, BROWSER_DETECTION_ORDER, getAllBrowserDataPaths` 为主，结合所在目录可判断其服务于 `src/utils/claudeInChrome` 这条功能线。 |
| `mcpServer.ts` | 293 | `createChromeContext`, `runClaudeInChromeMcpServer` | 基础辅助逻辑；导出符号以 `createChromeContext, runClaudeInChromeMcpServer` 为主，结合所在目录可判断其服务于 `src/utils/claudeInChrome` 这条功能线。 |
| `prompt.ts` | 83 | `BASE_CHROME_PROMPT`, `CHROME_TOOL_SEARCH_INSTRUCTIONS`, `getChromeSystemPrompt`, `CLAUDE_IN_CHROME_SKILL_HINT`, `CLAUDE_IN_CHROME_SKILL_HINT_WITH_WEBBROWSER` | 提示词/提示模板定义；导出符号以 `BASE_CHROME_PROMPT, CHROME_TOOL_SEARCH_INSTRUCTIONS, getChromeSystemPrompt, CLAUDE_IN_CHROME_SKILL_HINT` 为主，结合所在目录可判断其服务于 `src/utils/claudeInChrome` 这条功能线。 |
| `setup.ts` | 400 | `shouldEnableClaudeInChrome`, `shouldAutoEnableClaudeInChrome`, `setupClaudeInChrome`, `installChromeNativeHostManifest`, `isChromeExtensionInstalled` | 基础辅助逻辑；导出符号以 `shouldEnableClaudeInChrome, shouldAutoEnableClaudeInChrome, setupClaudeInChrome, installChromeNativeHostManifest` 为主，结合所在目录可判断其服务于 `src/utils/claudeInChrome` 这条功能线。 |
| `setupPortable.ts` | 233 | `CHROME_EXTENSION_URL`, `ChromiumBrowser`, `BrowserPath`, `getAllBrowserDataPathsPortable`, `detectExtensionInstallationPortable`, `isChromeExtensionInstalledPortable` | 基础辅助逻辑；导出符号以 `CHROME_EXTENSION_URL, ChromiumBrowser, BrowserPath, getAllBrowserDataPathsPortable` 为主，顶部注释说明：Production extension ID |
| `toolRendering.tsx` | 262 | `ChromeToolName`, `renderChromeToolResultMessage`, `getClaudeInChromeMCPToolOverrides` | 工具实现或工具适配层；导出符号以 `ChromeToolName, renderChromeToolResultMessage, getClaudeInChromeMCPToolOverrides` 为主，顶部注释说明：All tool names from BROWSER_TOOLS in @ant/claude-for-chrome-mcp. Keep in sync with the package's BROWSER_TOOLS array. |

## 直接子目录说明
该目录没有直接子目录。

