# 目录说明：`src/ink/events`

## 目录定位
该目录是 `src/ink` 下的子模块，围绕 `events` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/ink/events`
- 直接文件数：10
- 直接子目录数：0
- 递归文件数：10
- 主要文件类型：`.ts` x 10

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/ink` (2)、`src/utils` (1)
- 最常引用该目录的仓库内目录：`src/ink/components` (10)、`src/components/tasks` (6)、`src/ink` (6)、`src/components/agents` (5)、`src/components/design-system` (5)、`src/hooks` (5)、`src/components/CustomSelect` (2)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `click-event.ts` | 38 | `ClickEvent` | 功能实现文件；导出符号以 `ClickEvent` 为主，顶部注释说明：Mouse click event. Fired on left-button release without drag, only when mouse tracking is enabled (i.e. inside <Alter... |
| `dispatcher.ts` | 233 | `Dispatcher` | 功能实现文件；导出符号以 `Dispatcher` 为主，顶部注释说明：Collect all listeners for an event in dispatch order. Uses react-dom's two-phase accumulation pattern: - Walk from ta... |
| `emitter.ts` | 39 | `EventEmitter` | 功能实现文件；导出符号以 `EventEmitter` 为主，顶部注释说明：Similar to node's builtin EventEmitter, but is also aware of our `Event` |
| `event-handlers.ts` | 73 | `EventHandlerProps`, `HANDLER_FOR_EVENT`, `EVENT_HANDLER_PROPS` | 功能实现文件；导出符号以 `EventHandlerProps, HANDLER_FOR_EVENT, EVENT_HANDLER_PROPS` 为主，顶部注释说明：Props for event handlers on Box and other host components. Follows the React/DOM naming convention: - onEventName: ha... |
| `event.ts` | 11 | `Event` | 功能实现文件；导出符号以 `Event` 为主，结合所在目录可判断其服务于 `src/ink/events` 这条功能线。 |
| `focus-event.ts` | 21 | `FocusEvent` | 功能实现文件；导出符号以 `FocusEvent` 为主，顶部注释说明：Focus event for component focus changes. Dispatched when focus moves between elements. 'focus' fires on the newly foc... |
| `input-event.ts` | 205 | `Key`, `InputEvent` | 功能实现文件；导出符号以 `Key, InputEvent` 为主，结合所在目录可判断其服务于 `src/ink/events` 这条功能线。 |
| `keyboard-event.ts` | 51 | `KeyboardEvent` | 功能实现文件；导出符号以 `KeyboardEvent` 为主，顶部注释说明：Keyboard event dispatched through the DOM tree via capture/bubble. Follows browser KeyboardEvent semantics: `key` is ... |
| `terminal-event.ts` | 107 | `TerminalEvent`, `EventTarget` | 功能实现文件；导出符号以 `TerminalEvent, EventTarget` 为主，顶部注释说明：Base class for all terminal events with DOM-style propagation. Extends Event so existing event types (ClickEvent, Inp... |
| `terminal-focus-event.ts` | 19 | `TerminalFocusEventType`, `TerminalFocusEvent` | 功能实现文件；导出符号以 `TerminalFocusEventType, TerminalFocusEvent` 为主，顶部注释说明：Event fired when the terminal window gains or loses focus. Uses DECSET 1004 focus reporting - the terminal sends: - C... |

## 直接子目录说明
该目录没有直接子目录。

