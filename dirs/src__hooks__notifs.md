# 目录说明：`src/hooks/notifs`

## 目录定位
该目录是 `src/hooks` 下的子模块，围绕 `notifs` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/hooks/notifs`
- 直接文件数：16
- 直接子目录数：0
- 递归文件数：16
- 主要文件类型：`.tsx` x 13、`.ts` x 3

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/bootstrap` (12)、`utils` (11)、`context` (8)、`src/utils` (7)、`src` (5)、`src/context` (5)、`src/state` (4)
- 最常引用该目录的仓库内目录：`src/screens` (2)、`src/hooks` (2)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `useAutoModeUnavailableNotification.ts` | 56 | `useAutoModeUnavailableNotification` | 功能实现文件；导出符号以 `useAutoModeUnavailableNotification` 为主，顶部注释说明：Shows a one-shot notification when the shift-tab carousel wraps past where auto mode would have been. Covers all reas... |
| `useCanSwitchToExistingSubscription.tsx` | 60 | `useCanSwitchToExistingSubscription` | 界面组件或交互视图；导出符号以 `useCanSwitchToExistingSubscription` 为主，顶部注释说明：Hook to check if the user has a subscription on Console but isn't logged into it. |
| `useDeprecationWarningNotification.tsx` | 44 | `useDeprecationWarningNotification` | 界面组件或交互视图；导出符号以 `useDeprecationWarningNotification` 为主，结合所在目录可判断其服务于 `src/hooks/notifs` 这条功能线。 |
| `useFastModeNotification.tsx` | 162 | `useFastModeNotification` | 界面组件或交互视图；导出符号以 `useFastModeNotification` 为主，结合所在目录可判断其服务于 `src/hooks/notifs` 这条功能线。 |
| `useIDEStatusIndicator.tsx` | 186 | `useIDEStatusIndicator` | 界面组件或交互视图；导出符号以 `useIDEStatusIndicator` 为主，结合所在目录可判断其服务于 `src/hooks/notifs` 这条功能线。 |
| `useInstallMessages.tsx` | 26 | `useInstallMessages` | 界面组件或交互视图；导出符号以 `useInstallMessages` 为主，结合所在目录可判断其服务于 `src/hooks/notifs` 这条功能线。 |
| `useLspInitializationNotification.tsx` | 143 | `useLspInitializationNotification` | 界面组件或交互视图；导出符号以 `useLspInitializationNotification` 为主，顶部注释说明：Hook that polls LSP status and shows a notification when: 1. Manager initialization fails 2. Any LSP server enters an... |
| `useMcpConnectivityStatus.tsx` | 88 | `useMcpConnectivityStatus` | 界面组件或交互视图；导出符号以 `useMcpConnectivityStatus` 为主，结合所在目录可判断其服务于 `src/hooks/notifs` 这条功能线。 |
| `useModelMigrationNotifications.tsx` | 52 | `useModelMigrationNotifications` | 模型选择、模型能力或模型映射逻辑；导出符号以 `useModelMigrationNotifications` 为主，顶部注释说明：Shows a one-time notification right after a model migration writes its |
| `useNpmDeprecationNotification.tsx` | 25 | `useNpmDeprecationNotification` | 界面组件或交互视图；导出符号以 `useNpmDeprecationNotification` 为主，结合所在目录可判断其服务于 `src/hooks/notifs` 这条功能线。 |
| `usePluginAutoupdateNotification.tsx` | 83 | `usePluginAutoupdateNotification` | 界面组件或交互视图；导出符号以 `usePluginAutoupdateNotification` 为主，顶部注释说明：Hook that displays a notification when plugins have been auto-updated. The notification tells the user to run /reload... |
| `usePluginInstallationStatus.tsx` | 128 | `usePluginInstallationStatus` | 界面组件或交互视图；导出符号以 `usePluginInstallationStatus` 为主，结合所在目录可判断其服务于 `src/hooks/notifs` 这条功能线。 |
| `useRateLimitWarningNotification.tsx` | 114 | `useRateLimitWarningNotification` | 界面组件或交互视图；导出符号以 `useRateLimitWarningNotification` 为主，结合所在目录可判断其服务于 `src/hooks/notifs` 这条功能线。 |
| `useSettingsErrors.tsx` | 69 | `useSettingsErrors` | 界面组件或交互视图；导出符号以 `useSettingsErrors` 为主，结合所在目录可判断其服务于 `src/hooks/notifs` 这条功能线。 |
| `useStartupNotification.ts` | 41 | `useStartupNotification` | 功能实现文件；导出符号以 `useStartupNotification` 为主，顶部注释说明：Fires notification(s) once on mount. Encapsulates the remote-mode gate and once-per-session ref guard that was hand-r... |
| `useTeammateShutdownNotification.ts` | 78 | `useTeammateLifecycleNotification` | 功能实现文件；导出符号以 `useTeammateLifecycleNotification` 为主，顶部注释说明：Fires batched notifications when in-process teammates spawn or shut down. Uses fold() to combine repeated events into... |

## 直接子目录说明
该目录没有直接子目录。

