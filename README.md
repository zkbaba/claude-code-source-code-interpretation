# 仓库目录导读

本目录包含针对 `claude-code-source-code-main` 的分目录说明文档。生成时覆盖仓库中除 `docs/folder-guides/` 自身之外的全部现有目录，每个目录单独一份 Markdown，内容基于实际文件、导入关系、导出符号、文件规模和目录结构汇总而成。

## 深度文档

- [源码深度介绍（中文）](./ARCHITECTURE_DEEP_DIVE_CN.md)

## 仓库整体判断
- 这是一个以 `src/main.tsx` 为核心启动点、以 `src/entrypoints/cli.tsx` 为 CLI 快路径入口的终端代理应用。
- `src/commands.ts` 负责 slash/子命令注册，`src/tools.ts` 负责模型工具注册，`src/QueryEngine.ts` 负责消息循环与工具调用编排。
- `src/components`、`src/screens`、`src/ink` 构成终端 UI；`src/services`、`src/utils`、`src/tasks` 构成执行与基础设施；`src/services/mcp`、`src/server`、`src/bridge` 承担外部集成。

## 分层视图
| 层级 | 代表目录 | 作用 |
|---|---|---|
| 入口层 | `src/entrypoints`、`src/main.tsx`、`src/cli` | 解析启动参数、处理快路径、初始化运行环境和入口上下文 |
| 编排层 | `src/QueryEngine.ts`、`src/query`、`src/commands.ts`、`src/tools.ts` | 维护消息循环、命令注册、工具注册、token/预算与主流程控制 |
| 能力层 | `src/tools`、`src/services`、`src/utils`、`src/tasks` | 执行文件/Shell/Web/MCP/代理/后台任务等实际能力 |
| 交互层 | `src/components`、`src/screens`、`src/ink`、`src/hooks`、`src/context` | 构建终端 UI、对话框、消息渲染、快捷键和全局状态共享 |
| 扩展层 | `src/plugins`、`src/skills`、`src/outputStyles`、`src/memdir` | 接入插件、技能、输出风格和记忆能力 |
| 集成层 | `src/server`、`src/bridge`、`src/remote`、`src/services/mcp`、`vendor` | 与远程环境、本地直连、MCP 服务和外部原生能力对接 |
| 文档与构建层 | `docs`、`scripts`、`stubs`、顶层 `README*` | 提供分析报告、多语言说明、构建脚本与编译期桩模块 |

## 整体框图
```mermaid
flowchart TD
    A[CLI Entrypoint\nsrc/entrypoints/cli.tsx] --> B[src/main.tsx\n启动初始化]
    B --> C[Bootstrap / Config / State\nsrc/bootstrap + src/state + src/constants]
    B --> D[Command Registry\nsrc/commands.ts + src/commands]
    B --> E[Tool Registry\nsrc/tools.ts + src/tools]
    B --> F[Query Engine\nsrc/QueryEngine.ts + src/query]
    C --> F
    D --> F
    E --> F
    F --> G[Services\nsrc/services]
    F --> H[Utilities\nsrc/utils]
    F --> I[Tasks / Agents / Swarm\nsrc/tasks + src/tools/AgentTool + src/utils/swarm]
    F --> J[Memory / Skills / Plugins\nsrc/memdir + src/skills + src/plugins]
    F --> K[UI Layer\nsrc/components + src/screens + src/ink + src/hooks + src/context]
    G --> L[MCP / Remote / Server\nsrc/services/mcp + src/server + src/bridge + src/remote]
    H --> L
    L --> M[External Systems\nClaude API / MCP Servers / Shell / Filesystem / Vendor Bindings]
```

## 目录索引
| 目录 | 直接文件 | 直接子目录 | 文档 |
|---|---:|---:|---|
| `.` | 9 | 8 | [查看](./dirs/_root.md) |
| `docs` | 0 | 4 | [查看](./dirs/docs.md) |
| `scripts` | 4 | 0 | [查看](./dirs/scripts.md) |
| `src` | 18 | 35 | [查看](./dirs/src.md) |
| `stubs` | 4 | 0 | [查看](./dirs/stubs.md) |
| `tools` | 0 | 5 | [查看](./dirs/tools.md) |
| `types` | 1 | 0 | [查看](./dirs/types.md) |
| `utils` | 3 | 0 | [查看](./dirs/utils.md) |
| `vendor` | 0 | 4 | [查看](./dirs/vendor.md) |
| `docs/en` | 5 | 0 | [查看](./dirs/docs__en.md) |
| `docs/ja` | 5 | 0 | [查看](./dirs/docs__ja.md) |
| `docs/ko` | 5 | 0 | [查看](./dirs/docs__ko.md) |
| `docs/zh` | 5 | 0 | [查看](./dirs/docs__zh.md) |
| `src/assistant` | 1 | 0 | [查看](./dirs/src__assistant.md) |
| `src/bootstrap` | 1 | 0 | [查看](./dirs/src__bootstrap.md) |
| `src/bridge` | 31 | 0 | [查看](./dirs/src__bridge.md) |
| `src/buddy` | 6 | 0 | [查看](./dirs/src__buddy.md) |
| `src/cli` | 6 | 2 | [查看](./dirs/src__cli.md) |
| `src/commands` | 15 | 86 | [查看](./dirs/src__commands.md) |
| `src/components` | 113 | 31 | [查看](./dirs/src__components.md) |
| `src/constants` | 21 | 0 | [查看](./dirs/src__constants.md) |
| `src/context` | 9 | 0 | [查看](./dirs/src__context.md) |
| `src/coordinator` | 1 | 0 | [查看](./dirs/src__coordinator.md) |
| `src/entrypoints` | 5 | 1 | [查看](./dirs/src__entrypoints.md) |
| `src/hooks` | 83 | 2 | [查看](./dirs/src__hooks.md) |
| `src/ink` | 43 | 5 | [查看](./dirs/src__ink.md) |
| `src/keybindings` | 14 | 0 | [查看](./dirs/src__keybindings.md) |
| `src/memdir` | 8 | 0 | [查看](./dirs/src__memdir.md) |
| `src/migrations` | 11 | 0 | [查看](./dirs/src__migrations.md) |
| `src/moreright` | 1 | 0 | [查看](./dirs/src__moreright.md) |
| `src/native-ts` | 0 | 3 | [查看](./dirs/src__native-ts.md) |
| `src/outputStyles` | 1 | 0 | [查看](./dirs/src__outputStyles.md) |
| `src/plugins` | 1 | 1 | [查看](./dirs/src__plugins.md) |
| `src/query` | 4 | 0 | [查看](./dirs/src__query.md) |
| `src/remote` | 4 | 0 | [查看](./dirs/src__remote.md) |
| `src/schemas` | 1 | 0 | [查看](./dirs/src__schemas.md) |
| `src/screens` | 3 | 0 | [查看](./dirs/src__screens.md) |
| `src/server` | 3 | 0 | [查看](./dirs/src__server.md) |
| `src/services` | 16 | 20 | [查看](./dirs/src__services.md) |
| `src/skills` | 3 | 1 | [查看](./dirs/src__skills.md) |
| `src/state` | 6 | 0 | [查看](./dirs/src__state.md) |
| `src/tasks` | 4 | 5 | [查看](./dirs/src__tasks.md) |
| `src/tools` | 1 | 42 | [查看](./dirs/src__tools.md) |
| `src/types` | 7 | 1 | [查看](./dirs/src__types.md) |
| `src/upstreamproxy` | 2 | 0 | [查看](./dirs/src__upstreamproxy.md) |
| `src/utils` | 298 | 31 | [查看](./dirs/src__utils.md) |
| `src/vim` | 5 | 0 | [查看](./dirs/src__vim.md) |
| `src/voice` | 1 | 0 | [查看](./dirs/src__voice.md) |
| `tools/OverflowTestTool` | 1 | 0 | [查看](./dirs/tools__OverflowTestTool.md) |
| `tools/TerminalCaptureTool` | 1 | 0 | [查看](./dirs/tools__TerminalCaptureTool.md) |
| `tools/TungstenTool` | 1 | 0 | [查看](./dirs/tools__TungstenTool.md) |
| `tools/VerifyPlanExecutionTool` | 1 | 0 | [查看](./dirs/tools__VerifyPlanExecutionTool.md) |
| `tools/WorkflowTool` | 1 | 0 | [查看](./dirs/tools__WorkflowTool.md) |
| `vendor/audio-capture-src` | 1 | 0 | [查看](./dirs/vendor__audio-capture-src.md) |
| `vendor/image-processor-src` | 1 | 0 | [查看](./dirs/vendor__image-processor-src.md) |
| `vendor/modifiers-napi-src` | 1 | 0 | [查看](./dirs/vendor__modifiers-napi-src.md) |
| `vendor/url-handler-src` | 1 | 0 | [查看](./dirs/vendor__url-handler-src.md) |
| `src/cli/handlers` | 6 | 0 | [查看](./dirs/src__cli__handlers.md) |
| `src/cli/transports` | 7 | 0 | [查看](./dirs/src__cli__transports.md) |
| `src/commands/add-dir` | 3 | 0 | [查看](./dirs/src__commands__add-dir.md) |
| `src/commands/agents` | 2 | 0 | [查看](./dirs/src__commands__agents.md) |
| `src/commands/ant-trace` | 1 | 0 | [查看](./dirs/src__commands__ant-trace.md) |
| `src/commands/autofix-pr` | 1 | 0 | [查看](./dirs/src__commands__autofix-pr.md) |
| `src/commands/backfill-sessions` | 1 | 0 | [查看](./dirs/src__commands__backfill-sessions.md) |
| `src/commands/branch` | 2 | 0 | [查看](./dirs/src__commands__branch.md) |
| `src/commands/break-cache` | 1 | 0 | [查看](./dirs/src__commands__break-cache.md) |
| `src/commands/bridge` | 2 | 0 | [查看](./dirs/src__commands__bridge.md) |
| `src/commands/btw` | 2 | 0 | [查看](./dirs/src__commands__btw.md) |
| `src/commands/bughunter` | 1 | 0 | [查看](./dirs/src__commands__bughunter.md) |
| `src/commands/chrome` | 2 | 0 | [查看](./dirs/src__commands__chrome.md) |
| `src/commands/clear` | 4 | 0 | [查看](./dirs/src__commands__clear.md) |
| `src/commands/color` | 2 | 0 | [查看](./dirs/src__commands__color.md) |
| `src/commands/compact` | 2 | 0 | [查看](./dirs/src__commands__compact.md) |
| `src/commands/config` | 2 | 0 | [查看](./dirs/src__commands__config.md) |
| `src/commands/context` | 3 | 0 | [查看](./dirs/src__commands__context.md) |
| `src/commands/copy` | 2 | 0 | [查看](./dirs/src__commands__copy.md) |
| `src/commands/cost` | 2 | 0 | [查看](./dirs/src__commands__cost.md) |
| `src/commands/ctx_viz` | 1 | 0 | [查看](./dirs/src__commands__ctx_viz.md) |
| `src/commands/debug-tool-call` | 1 | 0 | [查看](./dirs/src__commands__debug-tool-call.md) |
| `src/commands/desktop` | 2 | 0 | [查看](./dirs/src__commands__desktop.md) |
| `src/commands/diff` | 2 | 0 | [查看](./dirs/src__commands__diff.md) |
| `src/commands/doctor` | 2 | 0 | [查看](./dirs/src__commands__doctor.md) |
| `src/commands/effort` | 2 | 0 | [查看](./dirs/src__commands__effort.md) |
| `src/commands/env` | 1 | 0 | [查看](./dirs/src__commands__env.md) |
| `src/commands/exit` | 2 | 0 | [查看](./dirs/src__commands__exit.md) |
| `src/commands/export` | 2 | 0 | [查看](./dirs/src__commands__export.md) |
| `src/commands/extra-usage` | 4 | 0 | [查看](./dirs/src__commands__extra-usage.md) |
| `src/commands/fast` | 2 | 0 | [查看](./dirs/src__commands__fast.md) |
| `src/commands/feedback` | 2 | 0 | [查看](./dirs/src__commands__feedback.md) |
| `src/commands/files` | 2 | 0 | [查看](./dirs/src__commands__files.md) |
| `src/commands/good-claude` | 1 | 0 | [查看](./dirs/src__commands__good-claude.md) |
| `src/commands/heapdump` | 2 | 0 | [查看](./dirs/src__commands__heapdump.md) |
| `src/commands/help` | 2 | 0 | [查看](./dirs/src__commands__help.md) |
| `src/commands/hooks` | 2 | 0 | [查看](./dirs/src__commands__hooks.md) |
| `src/commands/ide` | 2 | 0 | [查看](./dirs/src__commands__ide.md) |
| `src/commands/install-github-app` | 14 | 0 | [查看](./dirs/src__commands__install-github-app.md) |
| `src/commands/install-slack-app` | 2 | 0 | [查看](./dirs/src__commands__install-slack-app.md) |
| `src/commands/issue` | 1 | 0 | [查看](./dirs/src__commands__issue.md) |
| `src/commands/keybindings` | 2 | 0 | [查看](./dirs/src__commands__keybindings.md) |
| `src/commands/login` | 2 | 0 | [查看](./dirs/src__commands__login.md) |
| `src/commands/logout` | 2 | 0 | [查看](./dirs/src__commands__logout.md) |
| `src/commands/mcp` | 4 | 0 | [查看](./dirs/src__commands__mcp.md) |
| `src/commands/memory` | 2 | 0 | [查看](./dirs/src__commands__memory.md) |
| `src/commands/mobile` | 2 | 0 | [查看](./dirs/src__commands__mobile.md) |
| `src/commands/mock-limits` | 1 | 0 | [查看](./dirs/src__commands__mock-limits.md) |
| `src/commands/model` | 2 | 0 | [查看](./dirs/src__commands__model.md) |
| `src/commands/oauth-refresh` | 1 | 0 | [查看](./dirs/src__commands__oauth-refresh.md) |
| `src/commands/onboarding` | 1 | 0 | [查看](./dirs/src__commands__onboarding.md) |
| `src/commands/output-style` | 2 | 0 | [查看](./dirs/src__commands__output-style.md) |
| `src/commands/passes` | 2 | 0 | [查看](./dirs/src__commands__passes.md) |
| `src/commands/perf-issue` | 1 | 0 | [查看](./dirs/src__commands__perf-issue.md) |
| `src/commands/permissions` | 2 | 0 | [查看](./dirs/src__commands__permissions.md) |
| `src/commands/plan` | 2 | 0 | [查看](./dirs/src__commands__plan.md) |
| `src/commands/plugin` | 17 | 0 | [查看](./dirs/src__commands__plugin.md) |
| `src/commands/pr_comments` | 1 | 0 | [查看](./dirs/src__commands__pr_comments.md) |
| `src/commands/privacy-settings` | 2 | 0 | [查看](./dirs/src__commands__privacy-settings.md) |
| `src/commands/rate-limit-options` | 2 | 0 | [查看](./dirs/src__commands__rate-limit-options.md) |
| `src/commands/release-notes` | 2 | 0 | [查看](./dirs/src__commands__release-notes.md) |
| `src/commands/reload-plugins` | 2 | 0 | [查看](./dirs/src__commands__reload-plugins.md) |
| `src/commands/remote-env` | 2 | 0 | [查看](./dirs/src__commands__remote-env.md) |
| `src/commands/remote-setup` | 3 | 0 | [查看](./dirs/src__commands__remote-setup.md) |
| `src/commands/rename` | 3 | 0 | [查看](./dirs/src__commands__rename.md) |
| `src/commands/reset-limits` | 1 | 0 | [查看](./dirs/src__commands__reset-limits.md) |
| `src/commands/resume` | 2 | 0 | [查看](./dirs/src__commands__resume.md) |
| `src/commands/review` | 4 | 0 | [查看](./dirs/src__commands__review.md) |
| `src/commands/rewind` | 2 | 0 | [查看](./dirs/src__commands__rewind.md) |
| `src/commands/sandbox-toggle` | 2 | 0 | [查看](./dirs/src__commands__sandbox-toggle.md) |
| `src/commands/session` | 2 | 0 | [查看](./dirs/src__commands__session.md) |
| `src/commands/share` | 1 | 0 | [查看](./dirs/src__commands__share.md) |
| `src/commands/skills` | 2 | 0 | [查看](./dirs/src__commands__skills.md) |
| `src/commands/stats` | 2 | 0 | [查看](./dirs/src__commands__stats.md) |
| `src/commands/status` | 2 | 0 | [查看](./dirs/src__commands__status.md) |
| `src/commands/stickers` | 2 | 0 | [查看](./dirs/src__commands__stickers.md) |
| `src/commands/summary` | 1 | 0 | [查看](./dirs/src__commands__summary.md) |
| `src/commands/tag` | 2 | 0 | [查看](./dirs/src__commands__tag.md) |
| `src/commands/tasks` | 2 | 0 | [查看](./dirs/src__commands__tasks.md) |
| `src/commands/teleport` | 1 | 0 | [查看](./dirs/src__commands__teleport.md) |
| `src/commands/terminalSetup` | 2 | 0 | [查看](./dirs/src__commands__terminalSetup.md) |
| `src/commands/theme` | 2 | 0 | [查看](./dirs/src__commands__theme.md) |
| `src/commands/thinkback` | 2 | 0 | [查看](./dirs/src__commands__thinkback.md) |
| `src/commands/thinkback-play` | 2 | 0 | [查看](./dirs/src__commands__thinkback-play.md) |
| `src/commands/upgrade` | 2 | 0 | [查看](./dirs/src__commands__upgrade.md) |
| `src/commands/usage` | 2 | 0 | [查看](./dirs/src__commands__usage.md) |
| `src/commands/vim` | 2 | 0 | [查看](./dirs/src__commands__vim.md) |
| `src/commands/voice` | 2 | 0 | [查看](./dirs/src__commands__voice.md) |
| `src/components/ClaudeCodeHint` | 1 | 0 | [查看](./dirs/src__components__ClaudeCodeHint.md) |
| `src/components/CustomSelect` | 10 | 0 | [查看](./dirs/src__components__CustomSelect.md) |
| `src/components/DesktopUpsell` | 1 | 0 | [查看](./dirs/src__components__DesktopUpsell.md) |
| `src/components/FeedbackSurvey` | 9 | 0 | [查看](./dirs/src__components__FeedbackSurvey.md) |
| `src/components/HelpV2` | 3 | 0 | [查看](./dirs/src__components__HelpV2.md) |
| `src/components/HighlightedCode` | 1 | 0 | [查看](./dirs/src__components__HighlightedCode.md) |
| `src/components/LogoV2` | 15 | 0 | [查看](./dirs/src__components__LogoV2.md) |
| `src/components/LspRecommendation` | 1 | 0 | [查看](./dirs/src__components__LspRecommendation.md) |
| `src/components/ManagedSettingsSecurityDialog` | 2 | 0 | [查看](./dirs/src__components__ManagedSettingsSecurityDialog.md) |
| `src/components/Passes` | 1 | 0 | [查看](./dirs/src__components__Passes.md) |
| `src/components/PromptInput` | 21 | 0 | [查看](./dirs/src__components__PromptInput.md) |
| `src/components/Settings` | 4 | 0 | [查看](./dirs/src__components__Settings.md) |
| `src/components/Spinner` | 12 | 0 | [查看](./dirs/src__components__Spinner.md) |
| `src/components/StructuredDiff` | 2 | 0 | [查看](./dirs/src__components__StructuredDiff.md) |
| `src/components/TrustDialog` | 2 | 0 | [查看](./dirs/src__components__TrustDialog.md) |
| `src/components/agents` | 13 | 1 | [查看](./dirs/src__components__agents.md) |
| `src/components/design-system` | 16 | 0 | [查看](./dirs/src__components__design-system.md) |
| `src/components/diff` | 3 | 0 | [查看](./dirs/src__components__diff.md) |
| `src/components/grove` | 1 | 0 | [查看](./dirs/src__components__grove.md) |
| `src/components/hooks` | 6 | 0 | [查看](./dirs/src__components__hooks.md) |
| `src/components/mcp` | 12 | 1 | [查看](./dirs/src__components__mcp.md) |
| `src/components/memory` | 2 | 0 | [查看](./dirs/src__components__memory.md) |
| `src/components/messages` | 33 | 1 | [查看](./dirs/src__components__messages.md) |
| `src/components/permissions` | 15 | 15 | [查看](./dirs/src__components__permissions.md) |
| `src/components/sandbox` | 5 | 0 | [查看](./dirs/src__components__sandbox.md) |
| `src/components/shell` | 4 | 0 | [查看](./dirs/src__components__shell.md) |
| `src/components/skills` | 1 | 0 | [查看](./dirs/src__components__skills.md) |
| `src/components/tasks` | 12 | 0 | [查看](./dirs/src__components__tasks.md) |
| `src/components/teams` | 2 | 0 | [查看](./dirs/src__components__teams.md) |
| `src/components/ui` | 3 | 0 | [查看](./dirs/src__components__ui.md) |
| `src/components/wizard` | 5 | 0 | [查看](./dirs/src__components__wizard.md) |
| `src/entrypoints/sdk` | 3 | 0 | [查看](./dirs/src__entrypoints__sdk.md) |
| `src/hooks/notifs` | 16 | 0 | [查看](./dirs/src__hooks__notifs.md) |
| `src/hooks/toolPermission` | 2 | 1 | [查看](./dirs/src__hooks__toolPermission.md) |
| `src/ink/components` | 18 | 0 | [查看](./dirs/src__ink__components.md) |
| `src/ink/events` | 10 | 0 | [查看](./dirs/src__ink__events.md) |
| `src/ink/hooks` | 12 | 0 | [查看](./dirs/src__ink__hooks.md) |
| `src/ink/layout` | 4 | 0 | [查看](./dirs/src__ink__layout.md) |
| `src/ink/termio` | 9 | 0 | [查看](./dirs/src__ink__termio.md) |
| `src/native-ts/color-diff` | 1 | 0 | [查看](./dirs/src__native-ts__color-diff.md) |
| `src/native-ts/file-index` | 1 | 0 | [查看](./dirs/src__native-ts__file-index.md) |
| `src/native-ts/yoga-layout` | 2 | 0 | [查看](./dirs/src__native-ts__yoga-layout.md) |
| `src/plugins/bundled` | 1 | 0 | [查看](./dirs/src__plugins__bundled.md) |
| `src/services/AgentSummary` | 1 | 0 | [查看](./dirs/src__services__AgentSummary.md) |
| `src/services/MagicDocs` | 2 | 0 | [查看](./dirs/src__services__MagicDocs.md) |
| `src/services/PromptSuggestion` | 2 | 0 | [查看](./dirs/src__services__PromptSuggestion.md) |
| `src/services/SessionMemory` | 3 | 0 | [查看](./dirs/src__services__SessionMemory.md) |
| `src/services/analytics` | 9 | 0 | [查看](./dirs/src__services__analytics.md) |
| `src/services/api` | 20 | 0 | [查看](./dirs/src__services__api.md) |
| `src/services/autoDream` | 4 | 0 | [查看](./dirs/src__services__autoDream.md) |
| `src/services/compact` | 11 | 0 | [查看](./dirs/src__services__compact.md) |
| `src/services/extractMemories` | 2 | 0 | [查看](./dirs/src__services__extractMemories.md) |
| `src/services/lsp` | 7 | 0 | [查看](./dirs/src__services__lsp.md) |
| `src/services/mcp` | 23 | 0 | [查看](./dirs/src__services__mcp.md) |
| `src/services/oauth` | 5 | 0 | [查看](./dirs/src__services__oauth.md) |
| `src/services/plugins` | 3 | 0 | [查看](./dirs/src__services__plugins.md) |
| `src/services/policyLimits` | 2 | 0 | [查看](./dirs/src__services__policyLimits.md) |
| `src/services/remoteManagedSettings` | 5 | 0 | [查看](./dirs/src__services__remoteManagedSettings.md) |
| `src/services/settingsSync` | 2 | 0 | [查看](./dirs/src__services__settingsSync.md) |
| `src/services/teamMemorySync` | 5 | 0 | [查看](./dirs/src__services__teamMemorySync.md) |
| `src/services/tips` | 3 | 0 | [查看](./dirs/src__services__tips.md) |
| `src/services/toolUseSummary` | 1 | 0 | [查看](./dirs/src__services__toolUseSummary.md) |
| `src/services/tools` | 4 | 0 | [查看](./dirs/src__services__tools.md) |
| `src/skills/bundled` | 17 | 0 | [查看](./dirs/src__skills__bundled.md) |
| `src/tasks/DreamTask` | 1 | 0 | [查看](./dirs/src__tasks__DreamTask.md) |
| `src/tasks/InProcessTeammateTask` | 2 | 0 | [查看](./dirs/src__tasks__InProcessTeammateTask.md) |
| `src/tasks/LocalAgentTask` | 1 | 0 | [查看](./dirs/src__tasks__LocalAgentTask.md) |
| `src/tasks/LocalShellTask` | 3 | 0 | [查看](./dirs/src__tasks__LocalShellTask.md) |
| `src/tasks/RemoteAgentTask` | 1 | 0 | [查看](./dirs/src__tasks__RemoteAgentTask.md) |
| `src/tools/AgentTool` | 14 | 1 | [查看](./dirs/src__tools__AgentTool.md) |
| `src/tools/AskUserQuestionTool` | 2 | 0 | [查看](./dirs/src__tools__AskUserQuestionTool.md) |
| `src/tools/BashTool` | 18 | 0 | [查看](./dirs/src__tools__BashTool.md) |
| `src/tools/BriefTool` | 5 | 0 | [查看](./dirs/src__tools__BriefTool.md) |
| `src/tools/ConfigTool` | 5 | 0 | [查看](./dirs/src__tools__ConfigTool.md) |
| `src/tools/EnterPlanModeTool` | 4 | 0 | [查看](./dirs/src__tools__EnterPlanModeTool.md) |
| `src/tools/EnterWorktreeTool` | 4 | 0 | [查看](./dirs/src__tools__EnterWorktreeTool.md) |
| `src/tools/ExitPlanModeTool` | 4 | 0 | [查看](./dirs/src__tools__ExitPlanModeTool.md) |
| `src/tools/ExitWorktreeTool` | 4 | 0 | [查看](./dirs/src__tools__ExitWorktreeTool.md) |
| `src/tools/FileEditTool` | 6 | 0 | [查看](./dirs/src__tools__FileEditTool.md) |
| `src/tools/FileReadTool` | 5 | 0 | [查看](./dirs/src__tools__FileReadTool.md) |
| `src/tools/FileWriteTool` | 3 | 0 | [查看](./dirs/src__tools__FileWriteTool.md) |
| `src/tools/GlobTool` | 3 | 0 | [查看](./dirs/src__tools__GlobTool.md) |
| `src/tools/GrepTool` | 3 | 0 | [查看](./dirs/src__tools__GrepTool.md) |
| `src/tools/LSPTool` | 6 | 0 | [查看](./dirs/src__tools__LSPTool.md) |
| `src/tools/ListMcpResourcesTool` | 3 | 0 | [查看](./dirs/src__tools__ListMcpResourcesTool.md) |
| `src/tools/MCPTool` | 4 | 0 | [查看](./dirs/src__tools__MCPTool.md) |
| `src/tools/McpAuthTool` | 1 | 0 | [查看](./dirs/src__tools__McpAuthTool.md) |
| `src/tools/NotebookEditTool` | 4 | 0 | [查看](./dirs/src__tools__NotebookEditTool.md) |
| `src/tools/PowerShellTool` | 14 | 0 | [查看](./dirs/src__tools__PowerShellTool.md) |
| `src/tools/REPLTool` | 2 | 0 | [查看](./dirs/src__tools__REPLTool.md) |
| `src/tools/ReadMcpResourceTool` | 3 | 0 | [查看](./dirs/src__tools__ReadMcpResourceTool.md) |
| `src/tools/RemoteTriggerTool` | 3 | 0 | [查看](./dirs/src__tools__RemoteTriggerTool.md) |
| `src/tools/ScheduleCronTool` | 5 | 0 | [查看](./dirs/src__tools__ScheduleCronTool.md) |
| `src/tools/SendMessageTool` | 4 | 0 | [查看](./dirs/src__tools__SendMessageTool.md) |
| `src/tools/SkillTool` | 4 | 0 | [查看](./dirs/src__tools__SkillTool.md) |
| `src/tools/SleepTool` | 1 | 0 | [查看](./dirs/src__tools__SleepTool.md) |
| `src/tools/SyntheticOutputTool` | 1 | 0 | [查看](./dirs/src__tools__SyntheticOutputTool.md) |
| `src/tools/TaskCreateTool` | 3 | 0 | [查看](./dirs/src__tools__TaskCreateTool.md) |
| `src/tools/TaskGetTool` | 3 | 0 | [查看](./dirs/src__tools__TaskGetTool.md) |
| `src/tools/TaskListTool` | 3 | 0 | [查看](./dirs/src__tools__TaskListTool.md) |
| `src/tools/TaskOutputTool` | 2 | 0 | [查看](./dirs/src__tools__TaskOutputTool.md) |
| `src/tools/TaskStopTool` | 3 | 0 | [查看](./dirs/src__tools__TaskStopTool.md) |
| `src/tools/TaskUpdateTool` | 3 | 0 | [查看](./dirs/src__tools__TaskUpdateTool.md) |
| `src/tools/TeamCreateTool` | 4 | 0 | [查看](./dirs/src__tools__TeamCreateTool.md) |
| `src/tools/TeamDeleteTool` | 4 | 0 | [查看](./dirs/src__tools__TeamDeleteTool.md) |
| `src/tools/TodoWriteTool` | 3 | 0 | [查看](./dirs/src__tools__TodoWriteTool.md) |
| `src/tools/ToolSearchTool` | 3 | 0 | [查看](./dirs/src__tools__ToolSearchTool.md) |
| `src/tools/WebFetchTool` | 5 | 0 | [查看](./dirs/src__tools__WebFetchTool.md) |
| `src/tools/WebSearchTool` | 3 | 0 | [查看](./dirs/src__tools__WebSearchTool.md) |
| `src/tools/shared` | 2 | 0 | [查看](./dirs/src__tools__shared.md) |
| `src/tools/testing` | 1 | 0 | [查看](./dirs/src__tools__testing.md) |
| `src/types/generated` | 0 | 2 | [查看](./dirs/src__types__generated.md) |
| `src/utils/background` | 0 | 1 | [查看](./dirs/src__utils__background.md) |
| `src/utils/bash` | 15 | 1 | [查看](./dirs/src__utils__bash.md) |
| `src/utils/claudeInChrome` | 7 | 0 | [查看](./dirs/src__utils__claudeInChrome.md) |
| `src/utils/computerUse` | 15 | 0 | [查看](./dirs/src__utils__computerUse.md) |
| `src/utils/deepLink` | 6 | 0 | [查看](./dirs/src__utils__deepLink.md) |
| `src/utils/dxt` | 2 | 0 | [查看](./dirs/src__utils__dxt.md) |
| `src/utils/filePersistence` | 2 | 0 | [查看](./dirs/src__utils__filePersistence.md) |
| `src/utils/git` | 3 | 0 | [查看](./dirs/src__utils__git.md) |
| `src/utils/github` | 1 | 0 | [查看](./dirs/src__utils__github.md) |
| `src/utils/hooks` | 17 | 0 | [查看](./dirs/src__utils__hooks.md) |
| `src/utils/mcp` | 2 | 0 | [查看](./dirs/src__utils__mcp.md) |
| `src/utils/memory` | 2 | 0 | [查看](./dirs/src__utils__memory.md) |
| `src/utils/messages` | 2 | 0 | [查看](./dirs/src__utils__messages.md) |
| `src/utils/model` | 16 | 0 | [查看](./dirs/src__utils__model.md) |
| `src/utils/nativeInstaller` | 5 | 0 | [查看](./dirs/src__utils__nativeInstaller.md) |
| `src/utils/permissions` | 24 | 0 | [查看](./dirs/src__utils__permissions.md) |
| `src/utils/plugins` | 44 | 0 | [查看](./dirs/src__utils__plugins.md) |
| `src/utils/powershell` | 3 | 0 | [查看](./dirs/src__utils__powershell.md) |
| `src/utils/processUserInput` | 4 | 0 | [查看](./dirs/src__utils__processUserInput.md) |
| `src/utils/sandbox` | 2 | 0 | [查看](./dirs/src__utils__sandbox.md) |
| `src/utils/secureStorage` | 6 | 0 | [查看](./dirs/src__utils__secureStorage.md) |
| `src/utils/settings` | 16 | 1 | [查看](./dirs/src__utils__settings.md) |
| `src/utils/shell` | 10 | 0 | [查看](./dirs/src__utils__shell.md) |
| `src/utils/skills` | 1 | 0 | [查看](./dirs/src__utils__skills.md) |
| `src/utils/suggestions` | 5 | 0 | [查看](./dirs/src__utils__suggestions.md) |
| `src/utils/swarm` | 13 | 1 | [查看](./dirs/src__utils__swarm.md) |
| `src/utils/task` | 5 | 0 | [查看](./dirs/src__utils__task.md) |
| `src/utils/telemetry` | 9 | 0 | [查看](./dirs/src__utils__telemetry.md) |
| `src/utils/teleport` | 4 | 0 | [查看](./dirs/src__utils__teleport.md) |
| `src/utils/todo` | 1 | 0 | [查看](./dirs/src__utils__todo.md) |
| `src/utils/ultraplan` | 2 | 0 | [查看](./dirs/src__utils__ultraplan.md) |
| `src/components/agents/new-agent-creation` | 1 | 1 | [查看](./dirs/src__components__agents__new-agent-creation.md) |
| `src/components/mcp/utils` | 1 | 0 | [查看](./dirs/src__components__mcp__utils.md) |
| `src/components/messages/UserToolResultMessage` | 8 | 0 | [查看](./dirs/src__components__messages__UserToolResultMessage.md) |
| `src/components/permissions/AskUserQuestionPermissionRequest` | 7 | 0 | [查看](./dirs/src__components__permissions__AskUserQuestionPermissionRequest.md) |
| `src/components/permissions/BashPermissionRequest` | 2 | 0 | [查看](./dirs/src__components__permissions__BashPermissionRequest.md) |
| `src/components/permissions/ComputerUseApproval` | 1 | 0 | [查看](./dirs/src__components__permissions__ComputerUseApproval.md) |
| `src/components/permissions/EnterPlanModePermissionRequest` | 1 | 0 | [查看](./dirs/src__components__permissions__EnterPlanModePermissionRequest.md) |
| `src/components/permissions/ExitPlanModePermissionRequest` | 1 | 0 | [查看](./dirs/src__components__permissions__ExitPlanModePermissionRequest.md) |
| `src/components/permissions/FileEditPermissionRequest` | 1 | 0 | [查看](./dirs/src__components__permissions__FileEditPermissionRequest.md) |
| `src/components/permissions/FilePermissionDialog` | 5 | 0 | [查看](./dirs/src__components__permissions__FilePermissionDialog.md) |
| `src/components/permissions/FileWritePermissionRequest` | 2 | 0 | [查看](./dirs/src__components__permissions__FileWritePermissionRequest.md) |
| `src/components/permissions/FilesystemPermissionRequest` | 1 | 0 | [查看](./dirs/src__components__permissions__FilesystemPermissionRequest.md) |
| `src/components/permissions/NotebookEditPermissionRequest` | 2 | 0 | [查看](./dirs/src__components__permissions__NotebookEditPermissionRequest.md) |
| `src/components/permissions/PowerShellPermissionRequest` | 2 | 0 | [查看](./dirs/src__components__permissions__PowerShellPermissionRequest.md) |
| `src/components/permissions/SedEditPermissionRequest` | 1 | 0 | [查看](./dirs/src__components__permissions__SedEditPermissionRequest.md) |
| `src/components/permissions/SkillPermissionRequest` | 1 | 0 | [查看](./dirs/src__components__permissions__SkillPermissionRequest.md) |
| `src/components/permissions/WebFetchPermissionRequest` | 1 | 0 | [查看](./dirs/src__components__permissions__WebFetchPermissionRequest.md) |
| `src/components/permissions/rules` | 8 | 0 | [查看](./dirs/src__components__permissions__rules.md) |
| `src/hooks/toolPermission/handlers` | 3 | 0 | [查看](./dirs/src__hooks__toolPermission__handlers.md) |
| `src/tools/AgentTool/built-in` | 6 | 0 | [查看](./dirs/src__tools__AgentTool__built-in.md) |
| `src/types/generated/events_mono` | 0 | 3 | [查看](./dirs/src__types__generated__events_mono.md) |
| `src/types/generated/google` | 0 | 1 | [查看](./dirs/src__types__generated__google.md) |
| `src/utils/background/remote` | 2 | 0 | [查看](./dirs/src__utils__background__remote.md) |
| `src/utils/bash/specs` | 8 | 0 | [查看](./dirs/src__utils__bash__specs.md) |
| `src/utils/settings/mdm` | 3 | 0 | [查看](./dirs/src__utils__settings__mdm.md) |
| `src/utils/swarm/backends` | 9 | 0 | [查看](./dirs/src__utils__swarm__backends.md) |
| `src/components/agents/new-agent-creation/wizard-steps` | 12 | 0 | [查看](./dirs/src__components__agents__new-agent-creation__wizard-steps.md) |
| `src/types/generated/events_mono/claude_code` | 0 | 1 | [查看](./dirs/src__types__generated__events_mono__claude_code.md) |
| `src/types/generated/events_mono/common` | 0 | 1 | [查看](./dirs/src__types__generated__events_mono__common.md) |
| `src/types/generated/events_mono/growthbook` | 0 | 1 | [查看](./dirs/src__types__generated__events_mono__growthbook.md) |
| `src/types/generated/google/protobuf` | 1 | 0 | [查看](./dirs/src__types__generated__google__protobuf.md) |
| `src/types/generated/events_mono/claude_code/v1` | 1 | 0 | [查看](./dirs/src__types__generated__events_mono__claude_code__v1.md) |
| `src/types/generated/events_mono/common/v1` | 1 | 0 | [查看](./dirs/src__types__generated__events_mono__common__v1.md) |
| `src/types/generated/events_mono/growthbook/v1` | 1 | 0 | [查看](./dirs/src__types__generated__events_mono__growthbook__v1.md) |
