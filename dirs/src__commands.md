# 目录说明：`src/commands`

## 目录定位
Slash 命令与 CLI 子命令目录，负责把用户输入路由到不同命令实现。

## 目录快照
- 相对路径：`src/commands`
- 直接文件数：15
- 直接子目录数：86
- 递归文件数：207
- 主要文件类型：`.ts` x 12、`.tsx` x 3

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (31)、`src` (15)、`src/types` (6)、`src/utils/model` (4)、`src/services/analytics` (4)、`src/utils/settings` (2)、`src/bridge` (2)、`src/tools/BriefTool` (2)
- 最常引用该目录的仓库内目录：`src` (16)、`src/components/tasks` (1)、`src/components/permissions/ExitPlanModePermissionRequest` (1)、`src/entrypoints` (1)、`src/commands/pr_comments` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `advisor.ts` | 109 | 未显式导出或以默认导出为主 | 命令实现；文件名指向 `advisor` 这一职责，结合所在目录可判断其服务于 `src/commands` 这条功能线。 |
| `bridge-kick.ts` | 200 | 未显式导出或以默认导出为主 | 命令实现；文件名指向 `bridge / kick` 这一职责，结合所在目录可判断其服务于 `src/commands` 这条功能线。 |
| `brief.ts` | 130 | 未显式导出或以默认导出为主 | 命令实现；文件名指向 `brief` 这一职责，结合所在目录可判断其服务于 `src/commands` 这条功能线。 |
| `commit-push-pr.ts` | 158 | 未显式导出或以默认导出为主 | 命令实现；文件名指向 `commit / push / pr` 这一职责，结合所在目录可判断其服务于 `src/commands` 这条功能线。 |
| `commit.ts` | 92 | 未显式导出或以默认导出为主 | 命令实现；文件名指向 `commit` 这一职责，结合所在目录可判断其服务于 `src/commands` 这条功能线。 |
| `createMovedToPluginCommand.ts` | 65 | `createMovedToPluginCommand` | 命令实现或命令适配层；导出符号以 `createMovedToPluginCommand` 为主，顶部注释说明：The prompt to use while the marketplace is private. External users will get this prompt. Once the marketplace is publ... |
| `init-verifiers.ts` | 262 | 未显式导出或以默认导出为主 | 命令实现；文件名指向 `init / verifiers` 这一职责，结合所在目录可判断其服务于 `src/commands` 这条功能线。 |
| `init.ts` | 256 | 未显式导出或以默认导出为主 | 命令实现；文件名指向 `init` 这一职责，结合所在目录可判断其服务于 `src/commands` 这条功能线。 |
| `insights.ts` | 3200 | `deduplicateSessionBranches`, `detectMultiClauding`, `InsightsExport`, `buildExportData`, `generateUsageReport` | 命令实现；导出符号以 `deduplicateSessionBranches, detectMultiClauding, InsightsExport, buildExportData` 为主，结合所在目录可判断其服务于 `src/commands` 这条功能线。 |
| `install.tsx` | 300 | `install` | 界面组件或交互视图；导出符号以 `install` 为主，结合所在目录可判断其服务于 `src/commands` 这条功能线。 |
| `review.ts` | 57 | `ultrareview` | 命令实现；导出符号以 `ultrareview` 为主，顶部注释说明：Legal wants the explicit surface name plus a docs link visible before the |
| `security-review.ts` | 243 | 未显式导出或以默认导出为主 | 命令实现；文件名指向 `security / review` 这一职责，结合所在目录可判断其服务于 `src/commands` 这条功能线。 |
| `statusline.tsx` | 24 | 未显式导出或以默认导出为主 | 界面组件或交互视图；文件名指向 `statusline` 这一职责，顶部注释说明：Dynamic content |
| `ultraplan.tsx` | 471 | `CCR_TERMS_URL`, `buildUltraplanPrompt`, `stopUltraplan`, `launchUltraplan` | 界面组件或交互视图；导出符号以 `CCR_TERMS_URL, buildUltraplanPrompt, stopUltraplan, launchUltraplan` 为主，结合所在目录可判断其服务于 `src/commands` 这条功能线。 |
| `version.ts` | 22 | 未显式导出或以默认导出为主 | 命令实现；文件名指向 `version` 这一职责，结合所在目录可判断其服务于 `src/commands` 这条功能线。 |

## 直接子目录说明
| 子目录 | 直接文件数 | 直接子目录数 | 说明 |
|---|---:|---:|---|
| [src/commands/add-dir](./src__commands__add-dir.md) | 3 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `add-dir` 这一主题组织实现文件。 |
| [src/commands/agents](./src__commands__agents.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `agents` 这一主题组织实现文件。 |
| [src/commands/ant-trace](./src__commands__ant-trace.md) | 1 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `ant-trace` 这一主题组织实现文件。 |
| [src/commands/autofix-pr](./src__commands__autofix-pr.md) | 1 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `autofix-pr` 这一主题组织实现文件。 |
| [src/commands/backfill-sessions](./src__commands__backfill-sessions.md) | 1 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `backfill-sessions` 这一主题组织实现文件。 |
| [src/commands/branch](./src__commands__branch.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `branch` 这一主题组织实现文件。 |
| [src/commands/break-cache](./src__commands__break-cache.md) | 1 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `break-cache` 这一主题组织实现文件。 |
| [src/commands/bridge](./src__commands__bridge.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `bridge` 这一主题组织实现文件。 |
| [src/commands/btw](./src__commands__btw.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `btw` 这一主题组织实现文件。 |
| [src/commands/bughunter](./src__commands__bughunter.md) | 1 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `bughunter` 这一主题组织实现文件。 |
| [src/commands/chrome](./src__commands__chrome.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `chrome` 这一主题组织实现文件。 |
| [src/commands/clear](./src__commands__clear.md) | 4 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `clear` 这一主题组织实现文件。 |
| [src/commands/color](./src__commands__color.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `color` 这一主题组织实现文件。 |
| [src/commands/compact](./src__commands__compact.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `compact` 这一主题组织实现文件。 |
| [src/commands/config](./src__commands__config.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `config` 这一主题组织实现文件。 |
| [src/commands/context](./src__commands__context.md) | 3 | 0 | 该目录主要放置跨组件共享状态容器。 |
| [src/commands/copy](./src__commands__copy.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `copy` 这一主题组织实现文件。 |
| [src/commands/cost](./src__commands__cost.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `cost` 这一主题组织实现文件。 |
| [src/commands/ctx_viz](./src__commands__ctx_viz.md) | 1 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `ctx_viz` 这一主题组织实现文件。 |
| [src/commands/debug-tool-call](./src__commands__debug-tool-call.md) | 1 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `debug-tool-call` 这一主题组织实现文件。 |
| [src/commands/desktop](./src__commands__desktop.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `desktop` 这一主题组织实现文件。 |
| [src/commands/diff](./src__commands__diff.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `diff` 这一主题组织实现文件。 |
| [src/commands/doctor](./src__commands__doctor.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `doctor` 这一主题组织实现文件。 |
| [src/commands/effort](./src__commands__effort.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `effort` 这一主题组织实现文件。 |
| [src/commands/env](./src__commands__env.md) | 1 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `env` 这一主题组织实现文件。 |
| [src/commands/exit](./src__commands__exit.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `exit` 这一主题组织实现文件。 |
| [src/commands/export](./src__commands__export.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `export` 这一主题组织实现文件。 |
| [src/commands/extra-usage](./src__commands__extra-usage.md) | 4 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `extra-usage` 这一主题组织实现文件。 |
| [src/commands/fast](./src__commands__fast.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `fast` 这一主题组织实现文件。 |
| [src/commands/feedback](./src__commands__feedback.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `feedback` 这一主题组织实现文件。 |
| [src/commands/files](./src__commands__files.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `files` 这一主题组织实现文件。 |
| [src/commands/good-claude](./src__commands__good-claude.md) | 1 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `good-claude` 这一主题组织实现文件。 |
| [src/commands/heapdump](./src__commands__heapdump.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `heapdump` 这一主题组织实现文件。 |
| [src/commands/help](./src__commands__help.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `help` 这一主题组织实现文件。 |
| [src/commands/hooks](./src__commands__hooks.md) | 2 | 0 | 该目录主要放置 hooks，用于封装状态派生、副作用和复用交互逻辑。 |
| [src/commands/ide](./src__commands__ide.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `ide` 这一主题组织实现文件。 |
| [src/commands/install-github-app](./src__commands__install-github-app.md) | 14 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `install-github-app` 这一主题组织实现文件。 |
| [src/commands/install-slack-app](./src__commands__install-slack-app.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `install-slack-app` 这一主题组织实现文件。 |
| [src/commands/issue](./src__commands__issue.md) | 1 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `issue` 这一主题组织实现文件。 |
| [src/commands/keybindings](./src__commands__keybindings.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `keybindings` 这一主题组织实现文件。 |
| [src/commands/login](./src__commands__login.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `login` 这一主题组织实现文件。 |
| [src/commands/logout](./src__commands__logout.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `logout` 这一主题组织实现文件。 |
| [src/commands/mcp](./src__commands__mcp.md) | 4 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `mcp` 这一主题组织实现文件。 |
| [src/commands/memory](./src__commands__memory.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `memory` 这一主题组织实现文件。 |
| [src/commands/mobile](./src__commands__mobile.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `mobile` 这一主题组织实现文件。 |
| [src/commands/mock-limits](./src__commands__mock-limits.md) | 1 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `mock-limits` 这一主题组织实现文件。 |
| [src/commands/model](./src__commands__model.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `model` 这一主题组织实现文件。 |
| [src/commands/oauth-refresh](./src__commands__oauth-refresh.md) | 1 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `oauth-refresh` 这一主题组织实现文件。 |
| [src/commands/onboarding](./src__commands__onboarding.md) | 1 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `onboarding` 这一主题组织实现文件。 |
| [src/commands/output-style](./src__commands__output-style.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `output-style` 这一主题组织实现文件。 |
| [src/commands/passes](./src__commands__passes.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `passes` 这一主题组织实现文件。 |
| [src/commands/perf-issue](./src__commands__perf-issue.md) | 1 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `perf-issue` 这一主题组织实现文件。 |
| [src/commands/permissions](./src__commands__permissions.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `permissions` 这一主题组织实现文件。 |
| [src/commands/plan](./src__commands__plan.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `plan` 这一主题组织实现文件。 |
| [src/commands/plugin](./src__commands__plugin.md) | 17 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `plugin` 这一主题组织实现文件。 |
| [src/commands/pr_comments](./src__commands__pr_comments.md) | 1 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `pr_comments` 这一主题组织实现文件。 |
| [src/commands/privacy-settings](./src__commands__privacy-settings.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `privacy-settings` 这一主题组织实现文件。 |
| [src/commands/rate-limit-options](./src__commands__rate-limit-options.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `rate-limit-options` 这一主题组织实现文件。 |
| [src/commands/release-notes](./src__commands__release-notes.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `release-notes` 这一主题组织实现文件。 |
| [src/commands/reload-plugins](./src__commands__reload-plugins.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `reload-plugins` 这一主题组织实现文件。 |
| [src/commands/remote-env](./src__commands__remote-env.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `remote-env` 这一主题组织实现文件。 |
| [src/commands/remote-setup](./src__commands__remote-setup.md) | 3 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `remote-setup` 这一主题组织实现文件。 |
| [src/commands/rename](./src__commands__rename.md) | 3 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `rename` 这一主题组织实现文件。 |
| [src/commands/reset-limits](./src__commands__reset-limits.md) | 1 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `reset-limits` 这一主题组织实现文件。 |
| [src/commands/resume](./src__commands__resume.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `resume` 这一主题组织实现文件。 |
| [src/commands/review](./src__commands__review.md) | 4 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `review` 这一主题组织实现文件。 |
| [src/commands/rewind](./src__commands__rewind.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `rewind` 这一主题组织实现文件。 |
| [src/commands/sandbox-toggle](./src__commands__sandbox-toggle.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `sandbox-toggle` 这一主题组织实现文件。 |
| [src/commands/session](./src__commands__session.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `session` 这一主题组织实现文件。 |
| [src/commands/share](./src__commands__share.md) | 1 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `share` 这一主题组织实现文件。 |
| [src/commands/skills](./src__commands__skills.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `skills` 这一主题组织实现文件。 |
| [src/commands/stats](./src__commands__stats.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `stats` 这一主题组织实现文件。 |
| [src/commands/status](./src__commands__status.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `status` 这一主题组织实现文件。 |
| [src/commands/stickers](./src__commands__stickers.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `stickers` 这一主题组织实现文件。 |
| [src/commands/summary](./src__commands__summary.md) | 1 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `summary` 这一主题组织实现文件。 |
| [src/commands/tag](./src__commands__tag.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `tag` 这一主题组织实现文件。 |
| [src/commands/tasks](./src__commands__tasks.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `tasks` 这一主题组织实现文件。 |
| [src/commands/teleport](./src__commands__teleport.md) | 1 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `teleport` 这一主题组织实现文件。 |
| [src/commands/terminalSetup](./src__commands__terminalSetup.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `terminalSetup` 这一主题组织实现文件。 |
| [src/commands/theme](./src__commands__theme.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `theme` 这一主题组织实现文件。 |
| [src/commands/thinkback](./src__commands__thinkback.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `thinkback` 这一主题组织实现文件。 |
| [src/commands/thinkback-play](./src__commands__thinkback-play.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `thinkback-play` 这一主题组织实现文件。 |
| [src/commands/upgrade](./src__commands__upgrade.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `upgrade` 这一主题组织实现文件。 |
| [src/commands/usage](./src__commands__usage.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `usage` 这一主题组织实现文件。 |
| [src/commands/vim](./src__commands__vim.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `vim` 这一主题组织实现文件。 |
| [src/commands/voice](./src__commands__voice.md) | 2 | 0 | 该目录是 `src/commands` 下的子模块，围绕 `voice` 这一主题组织实现文件。 |
