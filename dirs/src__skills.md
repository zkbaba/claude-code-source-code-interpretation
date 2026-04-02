# 目录说明：`src/skills`

## 目录定位
技能系统目录，包含内建 skills 的加载与注册逻辑。

## 目录快照
- 相对路径：`src/skills`
- 直接文件数：3
- 直接子目录数：1
- 递归文件数：20
- 主要文件类型：`.ts` x 3

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (12)、`src/utils/settings` (6)、`src/types` (2)、`src` (1)、`src/utils/permissions` (1)、`src/bootstrap` (1)、`src/services/analytics` (1)
- 最常引用该目录的仓库内目录：`src/skills/bundled` (14)、`src` (2)、`src/services/mcp` (2)、`src/components/skills` (1)、`src/tools/FileReadTool` (1)、`src/tools/FileWriteTool` (1)、`src/tools/FileEditTool` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `bundledSkills.ts` | 220 | `BundledSkillDefinition`, `registerBundledSkill`, `getBundledSkills`, `clearBundledSkills`, `getBundledSkillExtractDir` | 功能实现文件；导出符号以 `BundledSkillDefinition, registerBundledSkill, getBundledSkills, clearBundledSkills` 为主，顶部注释说明：Definition for a bundled skill that ships with the CLI. These are registered programmatically at startup. |
| `loadSkillsDir.ts` | 1086 | `LoadedFrom`, `getSkillsPath`, `estimateSkillFrontmatterTokens`, `parseSkillFrontmatterFields`, `createSkillCommand`, `getSkillDirCommands` | 功能实现文件；导出符号以 `LoadedFrom, getSkillsPath, estimateSkillFrontmatterTokens, parseSkillFrontmatterFields` 为主，结合所在目录可判断其服务于 `src/skills` 这条功能线。 |
| `mcpSkillBuilders.ts` | 44 | `MCPSkillBuilders`, `registerMCPSkillBuilders`, `getMCPSkillBuilders` | 功能实现文件；导出符号以 `MCPSkillBuilders, registerMCPSkillBuilders, getMCPSkillBuilders` 为主，顶部注释说明：Write-once registry for the two loadSkillsDir functions that MCP skill discovery needs. This module is a dependency-g... |

## 直接子目录说明
| 子目录 | 直接文件数 | 直接子目录数 | 说明 |
|---|---:|---:|---|
| [src/skills/bundled](./src__skills__bundled.md) | 17 | 0 | 该目录是 `src/skills` 下的子模块，围绕 `bundled` 这一主题组织实现文件。 |
