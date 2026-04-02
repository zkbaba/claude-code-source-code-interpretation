# 目录说明：`src/tools/BriefTool`

## 目录定位
该目录是 `src/tools` 下的子模块，围绕 `BriefTool` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/tools/BriefTool`
- 直接文件数：5
- 直接子目录数：0
- 递归文件数：5
- 主要文件类型：`.ts` x 4、`.tsx` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (14)、`src` (4)、`src/services/analytics` (2)、`src/constants` (2)、`src/bootstrap` (1)、`src/components` (1)、`src/types` (1)
- 最常引用该目录的仓库内目录：`src` (6)、`src/utils` (3)、`src/constants` (2)、`src/hooks` (2)、`src/commands` (2)、`src/components` (1)、`src/components/Settings` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `BriefTool.ts` | 204 | `Output`, `isBriefEntitled`, `isBriefEnabled`, `BriefTool` | 工具实现或工具适配层；导出符号以 `Output, isBriefEntitled, isBriefEnabled, BriefTool` 为主，结合所在目录可判断其服务于 `src/tools/BriefTool` 这条功能线。 |
| `UI.tsx` | 101 | `renderToolUseMessage`, `renderToolResultMessage`, `AttachmentList` | 界面组件或交互视图；导出符号以 `renderToolUseMessage, renderToolResultMessage, AttachmentList` 为主，结合所在目录可判断其服务于 `src/tools/BriefTool` 这条功能线。 |
| `attachments.ts` | 110 | `ResolvedAttachment`, `validateAttachmentPaths`, `resolveAttachments` | 工具实现；导出符号以 `ResolvedAttachment, validateAttachmentPaths, resolveAttachments` 为主，顶部注释说明：Shared attachment validation + resolution for SendUserMessage and SendUserFile. Lives in BriefTool/ so the dynamic `.... |
| `prompt.ts` | 22 | `BRIEF_TOOL_NAME`, `LEGACY_BRIEF_TOOL_NAME`, `DESCRIPTION`, `BRIEF_TOOL_PROMPT`, `BRIEF_PROACTIVE_SECTION` | 提示词/提示模板定义；导出符号以 `BRIEF_TOOL_NAME, LEGACY_BRIEF_TOOL_NAME, DESCRIPTION, BRIEF_TOOL_PROMPT` 为主，结合所在目录可判断其服务于 `src/tools/BriefTool` 这条功能线。 |
| `upload.ts` | 174 | `BriefUploadContext`, `uploadBriefAttachment` | 工具实现；导出符号以 `BriefUploadContext, uploadBriefAttachment` 为主，顶部注释说明：Upload BriefTool attachments to private_api so web viewers can preview them. When the repl bridge is active, attachme... |

## 直接子目录说明
该目录没有直接子目录。

