# 目录说明：`src/components/shell`

## 目录定位
该目录是 `src/components` 下的子模块，围绕 `shell` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/components/shell`
- 直接文件数：4
- 直接子目录数：0
- 递归文件数：4
- 主要文件类型：`.tsx` x 4

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (5)、`src/components` (4)、`src` (3)、`src/hooks` (1)
- 最常引用该目录的仓库内目录：`src/tools/BashTool` (3)、`src/tools/PowerShellTool` (3)、`src/components` (2)、`src/tools/ReadMcpResourceTool` (1)、`src/tools/MCPTool` (1)、`src/tools/ListMcpResourcesTool` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `ExpandShellOutputContext.tsx` | 36 | `ExpandShellOutputProvider`, `useExpandShellOutput` | 上下文状态定义；导出符号以 `ExpandShellOutputProvider, useExpandShellOutput` 为主，顶部注释说明：Context to indicate that shell output should be shown in full (not truncated). Used to auto-expand the most recent us... |
| `OutputLine.tsx` | 118 | `tryFormatJson`, `tryJsonFormatContent`, `linkifyUrlsInText`, `OutputLine`, `stripUnderlineAnsi` | 界面组件或交互视图；导出符号以 `tryFormatJson, tryJsonFormatContent, linkifyUrlsInText, OutputLine` 为主，结合所在目录可判断其服务于 `src/components/shell` 这条功能线。 |
| `ShellProgressMessage.tsx` | 150 | `ShellProgressMessage` | 界面组件或交互视图；导出符号以 `ShellProgressMessage` 为主，结合所在目录可判断其服务于 `src/components/shell` 这条功能线。 |
| `ShellTimeDisplay.tsx` | 74 | `ShellTimeDisplay` | 界面组件或交互视图；导出符号以 `ShellTimeDisplay` 为主，结合所在目录可判断其服务于 `src/components/shell` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

