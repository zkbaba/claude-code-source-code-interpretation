# 目录说明：`src/context`

## 目录定位
React Context 容器目录，为通知、模态框、语音、统计与输入队列提供跨层共享状态。

## 目录快照
- 相对路径：`src/context`
- 直接文件数：9
- 直接子目录数：0
- 递归文件数：9
- 主要文件类型：`.tsx` x 9

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (4)、`src/state` (2)、`src` (1)、`src/ink/components` (1)、`state` (1)、`src/ink` (1)、`src/components/PromptInput` (1)
- 最常引用该目录的仓库内目录：`src/hooks` (16)、`src/components` (11)、`src/components/PromptInput` (6)、`src` (5)、`src/hooks/notifs` (5)、`src/components/Settings` (3)、`src/components/design-system` (2)、`src/components/CustomSelect` (2)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `QueuedMessageContext.tsx` | 63 | `useQueuedMessage`, `QueuedMessageProvider` | 上下文状态定义；导出符号以 `useQueuedMessage, QueuedMessageProvider` 为主，顶部注释说明：Width reduction for container padding (e.g., 4 for paddingX={2}) |
| `fpsMetrics.tsx` | 30 | `FpsMetricsProvider`, `useFpsMetrics` | 界面组件或交互视图；导出符号以 `FpsMetricsProvider, useFpsMetrics` 为主，结合所在目录可判断其服务于 `src/context` 这条功能线。 |
| `mailbox.tsx` | 38 | `MailboxProvider`, `useMailbox` | 界面组件或交互视图；导出符号以 `MailboxProvider, useMailbox` 为主，结合所在目录可判断其服务于 `src/context` 这条功能线。 |
| `modalContext.tsx` | 58 | `ModalContext`, `useIsInsideModal`, `useModalOrTerminalSize`, `useModalScrollRef` | 上下文状态定义；导出符号以 `ModalContext, useIsInsideModal, useModalOrTerminalSize, useModalScrollRef` 为主，顶部注释说明：Set by FullscreenLayout when rendering content in its `modal` slot — the absolute-positioned bottom-anchored pane for... |
| `notifications.tsx` | 240 | `Notification`, `useNotifications`, `getNext` | 界面组件或交互视图；导出符号以 `Notification, useNotifications, getNext` 为主，顶部注释说明：Keys of notifications that this notification invalidates. If a notification is invalidated, it will be removed from t... |
| `overlayContext.tsx` | 151 | `useRegisterOverlay`, `useIsOverlayActive`, `useIsModalOverlayActive` | 上下文状态定义；导出符号以 `useRegisterOverlay, useIsOverlayActive, useIsModalOverlayActive` 为主，顶部注释说明：Overlay tracking for Escape key coordination. This solves the problem of escape key handling when overlays (like Sele... |
| `promptOverlayContext.tsx` | 125 | `PromptOverlayData`, `PromptOverlayProvider`, `usePromptOverlay`, `usePromptOverlayDialog`, `useSetPromptOverlay`, `useSetPromptOverlayDialog` | 提示词/提示模板定义；导出符号以 `PromptOverlayData, PromptOverlayProvider, usePromptOverlay, usePromptOverlayDialog` 为主，顶部注释说明：Portal for content that floats above the prompt so it escapes FullscreenLayout's bottom-slot `overflowY:hidden` clip.... |
| `stats.tsx` | 220 | `StatsStore`, `createStatsStore`, `StatsContext`, `StatsProvider`, `useStats`, `useCounter` | 界面组件或交互视图；导出符号以 `StatsStore, createStatsStore, StatsContext, StatsProvider` 为主，结合所在目录可判断其服务于 `src/context` 这条功能线。 |
| `voice.tsx` | 88 | `VoiceState`, `VoiceProvider`, `useVoiceState`, `useSetVoiceState`, `useGetVoiceState` | 界面组件或交互视图；导出符号以 `VoiceState, VoiceProvider, useVoiceState, useSetVoiceState` 为主，顶部注释说明：Subscribe to a slice of voice state. Only re-renders when the selected value changes (compared via Object.is). |

## 直接子目录说明
该目录没有直接子目录。

