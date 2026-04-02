# 目录说明：`src/skills/bundled`

## 目录定位
该目录是 `src/skills` 下的子模块，围绕 `bundled` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/skills/bundled`
- 直接文件数：17
- 直接子目录数：0
- 递归文件数：17
- 主要文件类型：`.ts` x 17

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (14)、`src/skills` (14)、`src/skills/bundled/claude-api/python/claude-api` (5)、`src/skills/bundled/claude-api/shared` (5)、`src/skills/bundled/claude-api/typescript/claude-api` (5)、`src/keybindings` (5)、`src/tools/AgentTool` (2)
- 最常引用该目录的仓库内目录：`src` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `batch.ts` | 124 | `registerBatchSkill` | 功能实现文件；导出符号以 `registerBatchSkill` 为主，结合所在目录可判断其服务于 `src/skills/bundled` 这条功能线。 |
| `claudeApi.ts` | 196 | `registerClaudeApiSkill` | 远程 API 调用封装；导出符号以 `registerClaudeApiSkill` 为主，顶部注释说明：claudeApiContent.js bundles 247KB of .md strings. Lazy-load inside |
| `claudeApiContent.ts` | 75 | `SKILL_MODEL_VARS`, `SKILL_PROMPT`, `SKILL_FILES` | 远程 API 调用封装；导出符号以 `SKILL_MODEL_VARS, SKILL_PROMPT, SKILL_FILES` 为主，顶部注释说明：Content for the claude-api bundled skill. |
| `claudeInChrome.ts` | 34 | `registerClaudeInChromeSkill` | 功能实现文件；导出符号以 `registerClaudeInChromeSkill` 为主，结合所在目录可判断其服务于 `src/skills/bundled` 这条功能线。 |
| `debug.ts` | 103 | `registerDebugSkill` | 功能实现文件；导出符号以 `registerDebugSkill` 为主，结合所在目录可判断其服务于 `src/skills/bundled` 这条功能线。 |
| `index.ts` | 79 | `initBundledSkills` | 目录导出或注册入口；导出符号以 `initBundledSkills` 为主，顶部注释说明：Initialize all bundled skills. Called at startup to register skills that ship with the CLI. To add a new bundled skil... |
| `keybindings.ts` | 339 | `registerKeybindingsSkill` | 功能实现文件；导出符号以 `registerKeybindingsSkill` 为主，顶部注释说明：Build a markdown table of all contexts. |
| `loop.ts` | 92 | `registerLoopSkill` | 功能实现文件；导出符号以 `registerLoopSkill` 为主，结合所在目录可判断其服务于 `src/skills/bundled` 这条功能线。 |
| `loremIpsum.ts` | 282 | `registerLoremIpsumSkill` | 功能实现文件；导出符号以 `registerLoremIpsumSkill` 为主，顶部注释说明：Verified 1-token words (tested via API token counting) |
| `remember.ts` | 82 | `registerRememberSkill` | 功能实现文件；导出符号以 `registerRememberSkill` 为主，结合所在目录可判断其服务于 `src/skills/bundled` 这条功能线。 |
| `scheduleRemoteAgents.ts` | 447 | `registerScheduleRemoteAgentsSkill` | 功能实现文件；导出符号以 `registerScheduleRemoteAgentsSkill` 为主，结合所在目录可判断其服务于 `src/skills/bundled` 这条功能线。 |
| `simplify.ts` | 69 | `registerSimplifySkill` | 功能实现文件；导出符号以 `registerSimplifySkill` 为主，结合所在目录可判断其服务于 `src/skills/bundled` 这条功能线。 |
| `skillify.ts` | 197 | `registerSkillifySkill` | 功能实现文件；导出符号以 `registerSkillifySkill` 为主，结合所在目录可判断其服务于 `src/skills/bundled` 这条功能线。 |
| `stuck.ts` | 79 | `registerStuckSkill` | 功能实现文件；导出符号以 `registerStuckSkill` 为主，顶部注释说明：Prompt text contains `ps` commands as instructions for Claude to run, |
| `updateConfig.ts` | 475 | `registerUpdateConfigSkill` | 配置读取或配置定义；导出符号以 `registerUpdateConfigSkill` 为主，顶部注释说明：Generate JSON Schema from the settings Zod schema. This keeps the skill prompt in sync with the actual types. |
| `verify.ts` | 30 | `registerVerifySkill` | 功能实现文件；导出符号以 `registerVerifySkill` 为主，结合所在目录可判断其服务于 `src/skills/bundled` 这条功能线。 |
| `verifyContent.ts` | 13 | `SKILL_MD`, `SKILL_FILES` | 功能实现文件；导出符号以 `SKILL_MD, SKILL_FILES` 为主，顶部注释说明：Content for the verify bundled skill. |

## 直接子目录说明
该目录没有直接子目录。

