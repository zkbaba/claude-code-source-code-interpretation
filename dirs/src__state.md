# 目录说明：`src/state`

## 目录定位
应用状态与状态仓库目录，负责 AppState 默认值、store 和变更副作用。

## 目录快照
- 相对路径：`src/state`
- 直接文件数：6
- 直接子目录数：0
- 递归文件数：6
- 主要文件类型：`.ts` x 5、`.tsx` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (12)、`src/utils/settings` (5)、`src/utils/permissions` (4)、`src/types` (4)、`src` (3)、`src/services/mcp` (3)、`src/context` (2)
- 最常引用该目录的仓库内目录：`src/hooks` (24)、`src/components` (15)、`src/utils` (14)、`src` (10)、`src/components/mcp` (5)、`src/components/PromptInput` (5)、`src/components/permissions` (5)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `AppState.tsx` | 200 | `AppStoreContext`, `AppStateProvider`, `useAppState`, `useSetAppState`, `useAppStateStore`, `useAppStateMaybeOutsideOfProvider` | 状态存取与派生逻辑；导出符号以 `AppStoreContext, AppStateProvider, useAppState, useSetAppState` 为主，结合所在目录可判断其服务于 `src/state` 这条功能线。 |
| `AppStateStore.ts` | 569 | `CompletionBoundary`, `SpeculationResult`, `SpeculationState`, `IDLE_SPECULATION_STATE`, `FooterItem`, `AppState` | 状态存取与派生逻辑；导出符号以 `CompletionBoundary, SpeculationResult, SpeculationState, IDLE_SPECULATION_STATE` 为主，结合所在目录可判断其服务于 `src/state` 这条功能线。 |
| `onChangeAppState.ts` | 171 | `externalMetadataToAppState`, `onChangeAppState` | 状态存取与派生逻辑；导出符号以 `externalMetadataToAppState, onChangeAppState` 为主，结合所在目录可判断其服务于 `src/state` 这条功能线。 |
| `selectors.ts` | 76 | `getViewedTeammateTask`, `ActiveAgentForInput`, `getActiveAgentForInput` | 功能实现文件；导出符号以 `getViewedTeammateTask, ActiveAgentForInput, getActiveAgentForInput` 为主，顶部注释说明：Selectors for deriving computed state from AppState. Keep selectors pure and simple - just data extraction, no side e... |
| `store.ts` | 34 | `Store`, `createStore` | 功能实现文件；导出符号以 `Store, createStore` 为主，结合所在目录可判断其服务于 `src/state` 这条功能线。 |
| `teammateViewHelpers.ts` | 141 | `enterTeammateView`, `exitTeammateView`, `stopOrDismissAgent` | 辅助函数集合；导出符号以 `enterTeammateView, exitTeammateView, stopOrDismissAgent` 为主，顶部注释说明：Inlined from framework.ts — importing creates a cycle through |

## 直接子目录说明
该目录没有直接子目录。

