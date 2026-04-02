# 目录说明：`src/services/MagicDocs`

## 目录定位
该目录是 `src/services` 下的子模块，围绕 `MagicDocs` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/services/MagicDocs`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.ts` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (6)、`src/tools/AgentTool` (2)、`src` (1)、`src/tools/FileEditTool` (1)、`src/tools/FileReadTool` (1)、`src/utils/hooks` (1)
- 最常引用该目录的仓库内目录：`src/utils` (1)、`src/commands/clear` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `magicDocs.ts` | 254 | `clearTrackedMagicDocs`, `detectMagicDocHeader`, `registerMagicDoc`, `initMagicDocs` | 服务逻辑；导出符号以 `clearTrackedMagicDocs, detectMagicDocHeader, registerMagicDoc, initMagicDocs` 为主，顶部注释说明：Magic Docs automatically maintains markdown documentation files marked with special headers. When a file with "# MAGI... |
| `prompts.ts` | 127 | `buildMagicDocsUpdatePrompt` | 提示词/提示模板定义；导出符号以 `buildMagicDocsUpdatePrompt` 为主，顶部注释说明：Get the Magic Docs update prompt template |

## 直接子目录说明
该目录没有直接子目录。

