# 目录说明：`src/utils/deepLink`

## 目录定位
该目录是 `src/utils` 下的子模块，围绕 `deepLink` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/utils/deepLink`
- 直接文件数：6
- 直接子目录数：0
- 递归文件数：6
- 主要文件类型：`.ts` x 6

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (18)、`services/analytics` (2)、`src/utils/git` (1)、`src/utils/settings` (1)
- 最常引用该目录的仓库内目录：`src` (2)、`src/utils` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `banner.ts` | 123 | `DeepLinkBannerInfo`, `buildDeepLinkBanner`, `readLastFetchTime` | 基础辅助逻辑；导出符号以 `DeepLinkBannerInfo, buildDeepLinkBanner, readLastFetchTime` 为主，顶部注释说明：Deep Link Origin Banner Builds the warning text shown when a session was opened by an external claude-cli:// deep lin... |
| `parseDeepLink.ts` | 170 | `DEEP_LINK_PROTOCOL`, `DeepLinkAction`, `parseDeepLink`, `buildDeepLink` | 基础辅助逻辑；导出符号以 `DEEP_LINK_PROTOCOL, DeepLinkAction, parseDeepLink, buildDeepLink` 为主，顶部注释说明：Deep Link URI Parser Parses `claude-cli://open` URIs. All parameters are optional: q — pre-fill the prompt input (not... |
| `protocolHandler.ts` | 136 | `handleDeepLinkUri`, `handleUrlSchemeLaunch` | 基础辅助逻辑；导出符号以 `handleDeepLinkUri, handleUrlSchemeLaunch` 为主，顶部注释说明：Protocol Handler Entry point for `claude --handle-uri <url>`. When the OS invokes claude with a `claude-cli://` URL, ... |
| `registerProtocol.ts` | 348 | `MACOS_BUNDLE_ID`, `registerProtocolHandler`, `isProtocolHandlerCurrent`, `ensureDeepLinkProtocolRegistered` | 基础辅助逻辑；导出符号以 `MACOS_BUNDLE_ID, registerProtocolHandler, isProtocolHandlerCurrent, ensureDeepLinkProtocolRegistered` 为主，顶部注释说明：Protocol Handler Registration Registers the `claude-cli://` custom URI scheme with the OS, so that clicking a `claude... |
| `terminalLauncher.ts` | 557 | `TerminalInfo`, `detectTerminal`, `launchInTerminal` | 启动器或调度入口；导出符号以 `TerminalInfo, detectTerminal, launchInTerminal` 为主，顶部注释说明：Terminal Launcher Detects the user's preferred terminal emulator and launches Claude Code inside it. Used by the deep... |
| `terminalPreference.ts` | 54 | `updateDeepLinkTerminalPreference` | 基础辅助逻辑；导出符号以 `updateDeepLinkTerminalPreference` 为主，顶部注释说明：Terminal preference capture for deep link handling. Separate from terminalLauncher.ts so interactiveHelpers.tsx can i... |

## 直接子目录说明
该目录没有直接子目录。

