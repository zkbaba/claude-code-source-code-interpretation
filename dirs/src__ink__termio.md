# 目录说明：`src/ink/termio`

## 目录定位
该目录是 `src/ink` 下的子模块，围绕 `termio` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/ink/termio`
- 直接文件数：9
- 直接子目录数：0
- 递归文件数：9
- 主要文件类型：`.ts` x 9

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (3)
- 最常引用该目录的仓库内目录：`src/ink` (17)、`src/components` (3)、`src/ink/components` (3)、`src/ink/hooks` (3)、`src/utils` (3)、`src/screens` (2)、`src` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `ansi.ts` | 75 | `C0`, `ESC`, `BEL`, `SEP`, `ESC_TYPE`, `isC0` | 功能实现文件；导出符号以 `C0, ESC, BEL, SEP` 为主，顶部注释说明：ANSI Control Characters and Escape Sequence Introducers Based on ECMA-48 / ANSI X3.64 standards. |
| `csi.ts` | 319 | `CSI_PREFIX`, `CSI_RANGE`, `isCSIParam`, `isCSIIntermediate`, `isCSIFinal`, `csi` | 功能实现文件；导出符号以 `CSI_PREFIX, CSI_RANGE, isCSIParam, isCSIIntermediate` 为主，顶部注释说明：CSI (Control Sequence Introducer) Types Enums and types for CSI command parameters. |
| `dec.ts` | 60 | `DEC`, `decset`, `decreset`, `BSU`, `ESU`, `EBP` | 功能实现文件；导出符号以 `DEC, decset, decreset, BSU` 为主，顶部注释说明：DEC (Digital Equipment Corporation) Private Mode Sequences DEC private modes use CSI ? N h (set) and CSI ? N l (reset... |
| `esc.ts` | 67 | `parseEsc` | 功能实现文件；导出符号以 `parseEsc` 为主，顶部注释说明：ESC Sequence Parser Handles simple escape sequences: ESC + one or two characters |
| `osc.ts` | 493 | `OSC_PREFIX`, `ST`, `osc`, `wrapForMultiplexer`, `ClipboardPath`, `getClipboardPath` | 功能实现文件；导出符号以 `OSC_PREFIX, ST, osc, wrapForMultiplexer` 为主，顶部注释说明：OSC (Operating System Command) Types and Parser |
| `parser.ts` | 394 | `Parser` | 解析逻辑；导出符号以 `Parser` 为主，顶部注释说明：ANSI Parser - Semantic Action Generator A streaming parser for ANSI escape sequences that produces semantic actions. ... |
| `sgr.ts` | 308 | `applySGR` | 功能实现文件；导出符号以 `applySGR` 为主，顶部注释说明：SGR (Select Graphic Rendition) Parser Parses SGR parameters and applies them to a TextStyle. Handles both semicolon (... |
| `tokenize.ts` | 319 | `Token`, `Tokenizer`, `createTokenizer` | 功能实现文件；导出符号以 `Token, Tokenizer, createTokenizer` 为主，顶部注释说明：Input Tokenizer - Escape sequence boundary detection Splits terminal input into tokens: text chunks and raw escape se... |
| `types.ts` | 236 | `NamedColor`, `Color`, `UnderlineStyle`, `TextStyle`, `defaultStyle`, `stylesEqual` | 类型定义；导出符号以 `NamedColor, Color, UnderlineStyle, TextStyle` 为主，顶部注释说明：============================================================================= |

## 直接子目录说明
该目录没有直接子目录。

