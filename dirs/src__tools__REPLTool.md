# 目录说明：`src/tools/REPLTool`

## 目录定位
该目录是 `src/tools` 下的子模块，围绕 `REPLTool` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/tools/REPLTool`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.ts` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/tools/AgentTool` (2)、`src/tools/BashTool` (2)、`src/tools/FileEditTool` (2)、`src/tools/FileReadTool` (2)、`src/tools/FileWriteTool` (2)、`src/tools/GlobTool` (2)、`src/tools/GrepTool` (2)、`src/tools/NotebookEditTool` (2)
- 最常引用该目录的仓库内目录：`src/utils` (3)、`src` (2)、`src/components/messages` (1)、`src/services/extractMemories` (1)、`src/constants` (1)、`src/utils/permissions` (1)、`src/memdir` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `constants.ts` | 46 | `REPL_TOOL_NAME`, `isReplModeEnabled`, `REPL_ONLY_TOOLS` | 常量定义；导出符号以 `REPL_TOOL_NAME, isReplModeEnabled, REPL_ONLY_TOOLS` 为主，顶部注释说明：REPL mode is default-on for ants in the interactive CLI (opt out with CLAUDE_CODE_REPL=0). The legacy CLAUDE_REPL_MOD... |
| `primitiveTools.ts` | 39 | `getReplPrimitiveTools` | 工具实现或工具适配层；导出符号以 `getReplPrimitiveTools` 为主，顶部注释说明：Primitive tools hidden from direct model use when REPL mode is on (REPL_ONLY_TOOLS) but still accessible inside the R... |

## 直接子目录说明
该目录没有直接子目录。

