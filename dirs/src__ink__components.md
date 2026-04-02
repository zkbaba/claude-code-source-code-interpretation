# 目录说明：`src/ink/components`

## 目录定位
该目录以 UI 组件为主，用于组织终端界面中的局部视图与交互单元。

## 目录快照
- 相对路径：`src/ink/components`
- 直接文件数：18
- 直接子目录数：0
- 递归文件数：18
- 主要文件类型：`.tsx` x 15、`.ts` x 3

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/ink` (25)、`src/ink/events` (10)、`src/utils` (5)、`src/ink/termio` (3)、`src/bootstrap` (2)、`src/ink/hooks` (1)
- 最常引用该目录的仓库内目录：`src/ink/hooks` (9)、`src/components` (6)、`src/components/design-system` (4)、`src/ink` (4)、`src/components/messages` (2)、`src/screens` (2)、`src/hooks` (2)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `AlternateScreen.tsx` | 80 | `AlternateScreen` | 界面组件或交互视图；导出符号以 `AlternateScreen` 为主，顶部注释说明：Enable SGR mouse tracking (wheel + click/drag). Default true. |
| `App.tsx` | 658 | `handleMouseEvent` | 界面组件或交互视图；导出符号以 `handleMouseEvent` 为主，结合所在目录可判断其服务于 `src/ink/components` 这条功能线。 |
| `AppContext.ts` | 21 | `Props` | 上下文状态定义；导出符号以 `Props` 为主，顶部注释说明：Exit (unmount) the whole Ink app. |
| `Box.tsx` | 214 | `Props` | 界面组件或交互视图；导出符号以 `Props` 为主，顶部注释说明：Tab order index. Nodes with `tabIndex >= 0` participate in Tab/Shift+Tab cycling; `-1` means programmatically focusab... |
| `Button.tsx` | 192 | `Props` | 界面组件或交互视图；导出符号以 `Props` 为主，顶部注释说明：Called when the button is activated via Enter, Space, or click. |
| `ClockContext.tsx` | 112 | `Clock`, `createClock`, `ClockContext`, `ClockProvider` | 上下文状态定义；导出符号以 `Clock, createClock, ClockContext, ClockProvider` 为主，结合所在目录可判断其服务于 `src/ink/components` 这条功能线。 |
| `CursorDeclarationContext.ts` | 32 | `CursorDeclaration`, `CursorDeclarationSetter` | 上下文状态定义；导出符号以 `CursorDeclaration, CursorDeclarationSetter` 为主，顶部注释说明：Display column (terminal cell width) within the declared node |
| `ErrorOverview.tsx` | 109 | 未显式导出或以默认导出为主 | 界面组件或交互视图；文件名指向 `Error / Overview` 这一职责，结合所在目录可判断其服务于 `src/ink/components` 这条功能线。 |
| `Link.tsx` | 42 | `Props` | 界面组件或交互视图；导出符号以 `Props` 为主，结合所在目录可判断其服务于 `src/ink/components` 这条功能线。 |
| `Newline.tsx` | 39 | `Props` | 界面组件或交互视图；导出符号以 `Props` 为主，顶部注释说明：Number of newlines to insert. @default 1 |
| `NoSelect.tsx` | 68 | `NoSelect` | 界面组件或交互视图；导出符号以 `NoSelect` 为主，顶部注释说明：Extend the exclusion zone from column 0 to this box's right edge, for every row this box occupies. Use for gutters re... |
| `RawAnsi.tsx` | 57 | `RawAnsi` | 界面组件或交互视图；导出符号以 `RawAnsi` 为主，顶部注释说明：Pre-rendered ANSI lines. Each element must be exactly one terminal row (already wrapped to `width` by the producer) w... |
| `ScrollBox.tsx` | 237 | `ScrollBoxHandle`, `ScrollBoxProps` | 界面组件或交互视图；导出符号以 `ScrollBoxHandle, ScrollBoxProps` 为主，顶部注释说明：Scroll so `el`'s top is at the viewport top (plus `offset`). Unlike scrollTo which bakes a number that's stale by the... |
| `Spacer.tsx` | 20 | 未显式导出或以默认导出为主 | 界面组件或交互视图；文件名指向 `Spacer` 这一职责，顶部注释说明：A flexible space that expands along the major axis of its containing layout. It's useful as a shortcut for filling al... |
| `StdinContext.ts` | 49 | `Props` | 上下文状态定义；导出符号以 `Props` 为主，顶部注释说明：Stdin stream passed to `render()` in `options.stdin` or `process.stdin` by default. Useful if your app needs to handl... |
| `TerminalFocusContext.tsx` | 52 | `TerminalFocusContextProps`, `TerminalFocusProvider` | 上下文状态定义；导出符号以 `TerminalFocusContextProps, TerminalFocusProvider` 为主，结合所在目录可判断其服务于 `src/ink/components` 这条功能线。 |
| `TerminalSizeContext.tsx` | 7 | `TerminalSize`, `TerminalSizeContext` | 上下文状态定义；导出符号以 `TerminalSize, TerminalSizeContext` 为主，顶部注释说明：# sourceMappingURL=data:application/json;charset=utf-8;base64,eyJ2ZXJzaW9uIjozLCJuYW1lcyI6WyJjcmVhdGVDb250ZXh0IiwiVGV... |
| `Text.tsx` | 254 | `Props` | 界面组件或交互视图；导出符号以 `Props` 为主，顶部注释说明：Change text color. Accepts a raw color value (rgb, hex, ansi). |

## 直接子目录说明
该目录没有直接子目录。

