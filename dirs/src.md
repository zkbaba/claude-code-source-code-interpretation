# 目录说明：`src`

## 目录定位
主源码目录，包含 CLI 入口、会话引擎、命令系统、工具系统、服务层、UI 层与基础设施。

## 目录快照
- 相对路径：`src`
- 直接文件数：18
- 直接子目录数：35
- 递归文件数：1902
- 主要文件类型：`.ts` x 14、`.tsx` x 4

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (158)、`utils` (19)、`src/types` (16)、`src/commands` (16)、`src/migrations` (11)、`src/state` (10)、`src/services/api` (8)
- 最常引用该目录的仓库内目录：`src/components` (119)、`src/utils` (45)、`src/hooks` (38)、`src/components/messages` (30)、`src/components/mcp` (18)、`src/components/tasks` (18)、`src/screens` (18)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `QueryEngine.ts` | 1295 | `QueryEngineConfig`, `QueryEngine` | 功能实现文件；导出符号以 `QueryEngineConfig, QueryEngine` 为主，结合所在目录可判断其服务于 `src` 这条功能线。 |
| `Task.ts` | 125 | `TaskType`, `TaskStatus`, `isTerminalTaskStatus`, `TaskHandle`, `SetAppState`, `TaskContext` | 功能实现文件；导出符号以 `TaskType, TaskStatus, isTerminalTaskStatus, TaskHandle` 为主，顶部注释说明：True when a task is in a terminal state and will not transition further. Used to guard against injecting messages int... |
| `Tool.ts` | 792 | `ToolInputJSONSchema`, `QueryChainTracking`, `ValidationResult`, `SetToolJSXFn`, `ToolPermissionContext`, `getEmptyToolPermissionContext` | 工具实现或工具适配层；导出符号以 `ToolInputJSONSchema, QueryChainTracking, ValidationResult, SetToolJSXFn` 为主，结合所在目录可判断其服务于 `src` 这条功能线。 |
| `commands.ts` | 754 | `INTERNAL_ONLY_COMMANDS`, `builtInCommandNames`, `meetsAvailabilityRequirement`, `getCommands`, `clearCommandMemoizationCaches`, `clearCommandsCache` | 命令实现或命令适配层；导出符号以 `INTERNAL_ONLY_COMMANDS, builtInCommandNames, meetsAvailabilityRequirement, getCommands` 为主，顶部注释说明：biome-ignore-all assist/source/organizeImports: ANT-ONLY import markers must not be reordered |
| `context.ts` | 189 | `getSystemPromptInjection`, `setSystemPromptInjection`, `getGitStatus`, `getSystemContext`, `getUserContext` | 上下文状态定义；导出符号以 `getSystemPromptInjection, setSystemPromptInjection, getGitStatus, getSystemContext` 为主，结合所在目录可判断其服务于 `src` 这条功能线。 |
| `cost-tracker.ts` | 323 | `getStoredSessionCosts`, `restoreCostStateForSession`, `saveCurrentSessionCosts`, `formatTotalCost`, `addToTotalSessionCost`, `getTotalCostUSD` | 功能实现文件；导出符号以 `getStoredSessionCosts, restoreCostStateForSession, saveCurrentSessionCosts, formatTotalCost` 为主，结合所在目录可判断其服务于 `src` 这条功能线。 |
| `costHook.ts` | 22 | `useCostSummary` | hook 或 hook 执行逻辑；导出符号以 `useCostSummary` 为主，结合所在目录可判断其服务于 `src` 这条功能线。 |
| `dialogLaunchers.tsx` | 133 | `launchSnapshotUpdateDialog`, `launchInvalidSettingsDialog`, `launchAssistantSessionChooser`, `launchAssistantInstallWizard`, `launchTeleportResumeWrapper`, `launchTeleportRepoMismatchDialog` | 对话框或弹窗组件；导出符号以 `launchSnapshotUpdateDialog, launchInvalidSettingsDialog, launchAssistantSessionChooser, launchAssistantInstallWizard` 为主，顶部注释说明：Thin launchers for one-off dialog JSX sites in main.tsx. Each launcher dynamically imports its component and wires th... |
| `history.ts` | 464 | `getPastedTextRefNumLines`, `formatPastedTextRef`, `formatImageRef`, `parseReferences`, `expandPastedTextRefs`, `TimestampedHistoryEntry` | 功能实现文件；导出符号以 `getPastedTextRefNumLines, formatPastedTextRef, formatImageRef, parseReferences` 为主，顶部注释说明：Stored paste content - either inline content or a hash reference to paste store. |
| `ink.ts` | 85 | `render`, `createRoot`, `color`, `default`, `ThemeProvider`, `usePreviewTheme` | 功能实现文件；导出符号以 `render, createRoot, color, default` 为主，结合所在目录可判断其服务于 `src` 这条功能线。 |
| `interactiveHelpers.tsx` | 366 | `completeOnboarding`, `showDialog`, `exitWithError`, `exitWithMessage`, `showSetupDialog`, `renderAndRun` | 辅助函数集合；导出符号以 `completeOnboarding, showDialog, exitWithError, exitWithMessage` 为主，结合所在目录可判断其服务于 `src` 这条功能线。 |
| `main.tsx` | 4684 | `startDeferredPrefetches`, `main` | 主入口或启动流程；导出符号以 `startDeferredPrefetches, main` 为主，顶部注释说明：These side-effects must run before all other imports: |
| `projectOnboardingState.ts` | 83 | `Step`, `getSteps`, `isProjectOnboardingComplete`, `maybeMarkProjectOnboardingComplete`, `shouldShowProjectOnboarding`, `incrementProjectOnboardingSeenCount` | 状态存取与派生逻辑；导出符号以 `Step, getSteps, isProjectOnboardingComplete, maybeMarkProjectOnboardingComplete` 为主，结合所在目录可判断其服务于 `src` 这条功能线。 |
| `query.ts` | 1729 | `QueryParams` | 功能实现文件；导出符号以 `QueryParams` 为主，顶部注释说明：biome-ignore-all assist/source/organizeImports: ANT-ONLY import markers must not be reordered |
| `replLauncher.tsx` | 23 | `launchRepl` | 启动器或调度入口；导出符号以 `launchRepl` 为主，结合所在目录可判断其服务于 `src` 这条功能线。 |
| `setup.ts` | 477 | `setup` | 功能实现文件；导出符号以 `setup` 为主，结合所在目录可判断其服务于 `src` 这条功能线。 |
| `tasks.ts` | 39 | `getAllTasks`, `getTaskByType` | 功能实现文件；导出符号以 `getAllTasks, getTaskByType` 为主，顶部注释说明：Get all tasks. Mirrors the pattern from tools.ts Note: Returns array inline to avoid circular dependency issues with ... |
| `tools.ts` | 389 | `TOOL_PRESETS`, `ToolPreset`, `parseToolPreset`, `getToolsForDefaultPreset`, `getAllBaseTools`, `filterToolsByDenyRules` | 工具实现或工具适配层；导出符号以 `TOOL_PRESETS, ToolPreset, parseToolPreset, getToolsForDefaultPreset` 为主，顶部注释说明：biome-ignore-all assist/source/organizeImports: ANT-ONLY import markers must not be reordered |

## 直接子目录说明
| 子目录 | 直接文件数 | 直接子目录数 | 说明 |
|---|---:|---:|---|
| [src/assistant](./src__assistant.md) | 1 | 0 | 该目录是 `src` 下的子模块，围绕 `assistant` 这一主题组织实现文件。 |
| [src/bootstrap](./src__bootstrap.md) | 1 | 0 | 该目录是 `src` 下的子模块，围绕 `bootstrap` 这一主题组织实现文件。 |
| [src/bridge](./src__bridge.md) | 31 | 0 | 远程控制/桥接模式目录，负责将本机暴露为可连接环境与桥接服务端。 |
| [src/buddy](./src__buddy.md) | 6 | 0 | 该目录是 `src` 下的子模块，围绕 `buddy` 这一主题组织实现文件。 |
| [src/cli](./src__cli.md) | 6 | 2 | 轻量 CLI 快路径与 headless 处理目录，服务 daemon、后台会话和模板类入口。 |
| [src/commands](./src__commands.md) | 15 | 86 | Slash 命令与 CLI 子命令目录，负责把用户输入路由到不同命令实现。 |
| [src/components](./src__components.md) | 113 | 31 | 基于 React/Ink 的终端 UI 组件层，承担消息渲染、对话框、设置页、权限弹窗和复杂交互。 |
| [src/constants](./src__constants.md) | 21 | 0 | 该目录是 `src` 下的子模块，围绕 `constants` 这一主题组织实现文件。 |
| [src/context](./src__context.md) | 9 | 0 | React Context 容器目录，为通知、模态框、语音、统计与输入队列提供跨层共享状态。 |
| [src/coordinator](./src__coordinator.md) | 1 | 0 | 该目录是 `src` 下的子模块，围绕 `coordinator` 这一主题组织实现文件。 |
| [src/entrypoints](./src__entrypoints.md) | 5 | 1 | 不同入口点目录，负责 CLI、MCP、SDK 与初始化链路的启动装配。 |
| [src/hooks](./src__hooks.md) | 83 | 2 | React/Ink hooks 目录，封装状态派生、通知、权限与界面行为逻辑。 |
| [src/ink](./src__ink.md) | 43 | 5 | 自定义 Ink 适配与终端渲染基础设施目录，提供渲染树、布局、事件与终端 I/O。 |
| [src/keybindings](./src__keybindings.md) | 14 | 0 | 快捷键定义与解析目录，包含 schema、解析器、保留键位和用户自定义加载。 |
| [src/memdir](./src__memdir.md) | 8 | 0 | 记忆目录能力实现，负责自动记忆扫描、路径规则与相关 prompt 组装。 |
| [src/migrations](./src__migrations.md) | 11 | 0 | 版本迁移脚本目录，用于升级配置、模型名和设置字段。 |
| [src/moreright](./src__moreright.md) | 1 | 0 | 该目录是 `src` 下的子模块，围绕 `moreright` 这一主题组织实现文件。 |
| [src/native-ts](./src__native-ts.md) | 0 | 3 | 原生能力 TypeScript 包装目录，对接 yoga-layout、文件索引和颜色 diff 等原生模块。 |
| [src/outputStyles](./src__outputStyles.md) | 1 | 0 | 该目录是 `src` 下的子模块，围绕 `outputStyles` 这一主题组织实现文件。 |
| [src/plugins](./src__plugins.md) | 1 | 1 | 插件注册与内建插件入口目录，负责 bunded plugin 初始化。 |
| [src/query](./src__query.md) | 4 | 0 | 主查询流程辅助目录，封装 token 预算、依赖裁剪和查询配置。 |
| [src/remote](./src__remote.md) | 4 | 0 | 该目录是 `src` 下的子模块，围绕 `remote` 这一主题组织实现文件。 |
| [src/schemas](./src__schemas.md) | 1 | 0 | 该目录是 `src` 下的子模块，围绕 `schemas` 这一主题组织实现文件。 |
| [src/screens](./src__screens.md) | 3 | 0 | 高层屏幕组件目录，对整页视图进行组合。 |
| [src/server](./src__server.md) | 3 | 0 | 本地直连会话与服务器端配套目录，负责 direct connect 等会话建立。 |
| [src/services](./src__services.md) | 16 | 20 | 服务层目录，封装远程 API、MCP、分析埋点、设置同步、记忆处理和插件管理。 |
| [src/skills](./src__skills.md) | 3 | 1 | 技能系统目录，包含内建 skills 的加载与注册逻辑。 |
| [src/state](./src__state.md) | 6 | 0 | 应用状态与状态仓库目录，负责 AppState 默认值、store 和变更副作用。 |
| [src/tasks](./src__tasks.md) | 4 | 5 | 后台或异步任务抽象目录，封装本地 shell、子代理、远端代理和 DreamTask 等执行体。 |
| [src/tools](./src__tools.md) | 1 | 42 | 模型可调用工具目录，覆盖文件、Shell、搜索、MCP、任务、团队、计划等能力。 |
| [src/types](./src__types.md) | 7 | 1 | 主类型定义目录，包含消息、事件、生成代码和跨模块共享类型。 |
| [src/upstreamproxy](./src__upstreamproxy.md) | 2 | 0 | 该目录是 `src` 下的子模块，围绕 `upstreamproxy` 这一主题组织实现文件。 |
| [src/utils](./src__utils.md) | 298 | 31 | 通用基础设施目录，涵盖权限、设置、shell、插件、telemetry、文件系统、模型和运行时辅助。 |
| [src/vim](./src__vim.md) | 5 | 0 | 该目录是 `src` 下的子模块，围绕 `vim` 这一主题组织实现文件。 |
| [src/voice](./src__voice.md) | 1 | 0 | 该目录是 `src` 下的子模块，围绕 `voice` 这一主题组织实现文件。 |
