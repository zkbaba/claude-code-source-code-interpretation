# 目录说明：`src/ink/hooks`

## 目录定位
该目录主要放置 hooks，用于封装状态派生、副作用和复用交互逻辑。

## 目录快照
- 相对路径：`src/ink/hooks`
- 直接文件数：12
- 直接子目录数：0
- 递归文件数：12
- 主要文件类型：`.ts` x 12

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/ink` (10)、`src/ink/components` (9)、`src/ink/termio` (3)、`src/ink/events` (1)
- 最常引用该目录的仓库内目录：`src/hooks` (4)、`src/components` (3)、`src/components/design-system` (3)、`src/screens` (2)、`src/components/PromptInput` (1)、`src/components/CustomSelect` (1)、`src/ink/components` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `use-animation-frame.ts` | 57 | `useAnimationFrame` | 功能实现文件；导出符号以 `useAnimationFrame` 为主，顶部注释说明：Hook for synchronized animations that pause when offscreen. Returns a ref to attach to the animated element and the c... |
| `use-app.ts` | 8 | 未显式导出或以默认导出为主 | 功能实现文件；文件名指向 `use / app` 这一职责，顶部注释说明：`useApp` is a React hook, which exposes a method to manually exit the app (unmount). |
| `use-declared-cursor.ts` | 73 | `useDeclaredCursor` | 功能实现文件；导出符号以 `useDeclaredCursor` 为主，顶部注释说明：Declares where the terminal cursor should be parked after each frame. Terminal emulators render IME preedit text at t... |
| `use-input.ts` | 92 | 未显式导出或以默认导出为主 | 功能实现文件；文件名指向 `use / input` 这一职责，顶部注释说明：Enable or disable capturing of user input. Useful when there are multiple useInput hooks used at once to avoid handli... |
| `use-interval.ts` | 67 | `useAnimationTimer`, `useInterval` | 功能实现文件；导出符号以 `useAnimationTimer, useInterval` 为主，顶部注释说明：Returns the clock time, updating at the given interval. Subscribes as non-keepAlive — won't keep the clock alive on i... |
| `use-search-highlight.ts` | 53 | `useSearchHighlight` | 功能实现文件；导出符号以 `useSearchHighlight` 为主，顶部注释说明：Set the search highlight query on the Ink instance. Non-empty → all visible occurrences are inverted on the next fram... |
| `use-selection.ts` | 104 | `useSelection`, `useHasSelection` | 功能实现文件；导出符号以 `useSelection, useHasSelection` 为主，顶部注释说明：Access to text selection operations on the Ink instance (fullscreen only). Returns no-op functions when fullscreen mo... |
| `use-stdin.ts` | 8 | 未显式导出或以默认导出为主 | 功能实现文件；文件名指向 `use / stdin` 这一职责，顶部注释说明：`useStdin` is a React hook, which exposes stdin stream. |
| `use-tab-status.ts` | 72 | `TabStatusKind`, `useTabStatus` | 功能实现文件；导出符号以 `TabStatusKind, useTabStatus` 为主，顶部注释说明：Declaratively set the tab-status indicator (OSC 21337). Emits a colored dot + short status text to the tab sidebar. T... |
| `use-terminal-focus.ts` | 16 | `useTerminalFocus` | 功能实现文件；导出符号以 `useTerminalFocus` 为主，顶部注释说明：Hook to check if the terminal has focus. Uses DECSET 1004 focus reporting - the terminal sends escape sequences when ... |
| `use-terminal-title.ts` | 31 | `useTerminalTitle` | 功能实现文件；导出符号以 `useTerminalTitle` 为主，顶部注释说明：Declaratively set the terminal tab/window title. Pass a string to set the title. ANSI escape sequences are stripped a... |
| `use-terminal-viewport.ts` | 96 | `useTerminalViewport` | 功能实现文件；导出符号以 `useTerminalViewport` 为主，顶部注释说明：Whether the element is currently within the terminal viewport |

## 直接子目录说明
该目录没有直接子目录。

