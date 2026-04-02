# 目录说明：`src/bridge`

## 目录定位
远程控制/桥接模式目录，负责将本机暴露为可连接环境与桥接服务端。

## 目录快照
- 相对路径：`src/bridge`
- 直接文件数：31
- 直接子目录数：0
- 递归文件数：31
- 主要文件类型：`.ts` x 31

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (83)、`src/services/analytics` (14)、`src/entrypoints` (6)、`src/constants` (5)、`src/entrypoints/sdk` (5)、`src/utils/permissions` (5)、`src/types` (4)
- 最常引用该目录的仓库内目录：`src/hooks` (7)、`src/commands/bridge` (5)、`src/components` (3)、`src/components/PromptInput` (2)、`src/tools/SendMessageTool` (2)、`src/commands` (2)、`src` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `bridgeApi.ts` | 539 | `validateBridgeId`, `BridgeFatalError`, `createBridgeApiClient`, `isExpiredErrorType`, `isSuppressible403` | 远程 API 调用封装；导出符号以 `validateBridgeId, BridgeFatalError, createBridgeApiClient, isExpiredErrorType` 为主，顶部注释说明：Called on 401 to attempt OAuth token refresh. Returns true if refreshed, in which case the request is retried once. I... |
| `bridgeConfig.ts` | 48 | `getBridgeTokenOverride`, `getBridgeBaseUrlOverride`, `getBridgeAccessToken`, `getBridgeBaseUrl` | 配置读取或配置定义；导出符号以 `getBridgeTokenOverride, getBridgeBaseUrlOverride, getBridgeAccessToken, getBridgeBaseUrl` 为主，顶部注释说明：Shared bridge auth/URL resolution. Consolidates the ant-only CLAUDE_BRIDGE_* dev overrides that were previously copy-... |
| `bridgeDebug.ts` | 135 | `BridgeDebugHandle`, `registerBridgeDebugHandle`, `clearBridgeDebugHandle`, `getBridgeDebugHandle`, `injectBridgeFault`, `wrapApiForFaultInjection` | 功能实现文件；导出符号以 `BridgeDebugHandle, registerBridgeDebugHandle, clearBridgeDebugHandle, getBridgeDebugHandle` 为主，顶部注释说明：Ant-only fault injection for manually testing bridge recovery paths. Real failure modes this targets (BQ 2026-03-12, ... |
| `bridgeEnabled.ts` | 202 | `isBridgeEnabled`, `isBridgeEnabledBlocking`, `getBridgeDisabledReason`, `isEnvLessBridgeEnabled`, `isCseShimEnabled`, `checkBridgeMinVersion` | 功能实现文件；导出符号以 `isBridgeEnabled, isBridgeEnabledBlocking, getBridgeDisabledReason, isEnvLessBridgeEnabled` 为主，顶部注释说明：Namespace import breaks the bridgeEnabled → auth → config → bridgeEnabled |
| `bridgeMain.ts` | 2999 | `BackoffConfig`, `runBridgeLoop`, `isConnectionError`, `isServerError`, `ParsedArgs`, `parseArgs` | 主入口或启动流程；导出符号以 `BackoffConfig, runBridgeLoop, isConnectionError, isServerError` 为主，结合所在目录可判断其服务于 `src/bridge` 这条功能线。 |
| `bridgeMessaging.ts` | 461 | `isSDKMessage`, `isSDKControlResponse`, `isSDKControlRequest`, `isEligibleBridgeMessage`, `extractTitleText`, `handleIngressMessage` | 功能实现文件；导出符号以 `isSDKMessage, isSDKControlResponse, isSDKControlRequest, isEligibleBridgeMessage` 为主，顶部注释说明：Shared transport-layer helpers for bridge message handling. Extracted from replBridge.ts so both the env-based core (... |
| `bridgePermissionCallbacks.ts` | 43 | `isBridgePermissionResponse` | 权限相关逻辑；导出符号以 `isBridgePermissionResponse` 为主，顶部注释说明：Cancel a pending control_request so the web app can dismiss its prompt. |
| `bridgePointer.ts` | 210 | `BRIDGE_POINTER_TTL_MS`, `BridgePointer`, `getBridgePointerPath`, `writeBridgePointer`, `readBridgePointer`, `readBridgePointerAcrossWorktrees` | 功能实现文件；导出符号以 `BRIDGE_POINTER_TTL_MS, BridgePointer, getBridgePointerPath, writeBridgePointer` 为主，顶部注释说明：Upper bound on worktree fanout. git worktree list is naturally bounded (50 is a LOT), but this caps the parallel stat... |
| `bridgeStatusUtil.ts` | 163 | `StatusState`, `TOOL_DISPLAY_EXPIRY_MS`, `SHIMMER_INTERVAL_MS`, `timestamp`, `abbreviateActivity`, `buildBridgeConnectUrl` | 功能实现文件；导出符号以 `StatusState, TOOL_DISPLAY_EXPIRY_MS, SHIMMER_INTERVAL_MS, timestamp` 为主，顶部注释说明：Bridge status state machine states. |
| `bridgeUI.ts` | 530 | `createBridgeLogger` | 功能实现文件；导出符号以 `createBridgeLogger` 为主，顶部注释说明：Generate a QR code and return its lines. |
| `capacityWake.ts` | 56 | `CapacitySignal`, `CapacityWake`, `createCapacityWake` | 功能实现文件；导出符号以 `CapacitySignal, CapacityWake, createCapacityWake` 为主，顶部注释说明：Shared capacity-wake primitive for bridge poll loops. Both replBridge.ts and bridgeMain.ts need to sleep while "at ca... |
| `codeSessionApi.ts` | 168 | `createCodeSession`, `RemoteCredentials`, `fetchRemoteCredentials` | 远程 API 调用封装；导出符号以 `createCodeSession, RemoteCredentials, fetchRemoteCredentials` 为主，顶部注释说明：Thin HTTP wrappers for the CCR v2 code-session API. Separate file from remoteBridgeCore.ts so the SDK /bridge subpath... |
| `createSession.ts` | 384 | `createBridgeSession`, `getBridgeSession`, `archiveBridgeSession`, `updateBridgeSessionTitle` | 功能实现文件；导出符号以 `createBridgeSession, getBridgeSession, archiveBridgeSession, updateBridgeSessionTitle` 为主，顶部注释说明：Create a session on a bridge environment via POST /v1/sessions. Used by both `claude remote-control` (empty session s... |
| `debugUtils.ts` | 141 | `redactSecrets`, `debugTruncate`, `debugBody`, `describeAxiosError`, `extractHttpStatus`, `extractErrorDetail` | 通用辅助逻辑；导出符号以 `redactSecrets, debugTruncate, debugBody, describeAxiosError` 为主，顶部注释说明：Truncate a string for debug logging, collapsing newlines. |
| `envLessBridgeConfig.ts` | 165 | `EnvLessBridgeConfig`, `DEFAULT_ENV_LESS_BRIDGE_CONFIG`, `getEnvLessBridgeConfig`, `checkEnvLessBridgeMinVersion`, `shouldShowAppUpgradeMessage` | 配置读取或配置定义；导出符号以 `EnvLessBridgeConfig, DEFAULT_ENV_LESS_BRIDGE_CONFIG, getEnvLessBridgeConfig, checkEnvLessBridgeMinVersion` 为主，顶部注释说明：withRetry — init-phase backoff (createSession, POST /bridge, recovery /bridge) |
| `flushGate.ts` | 71 | `FlushGate` | 功能实现文件；导出符号以 `FlushGate` 为主，顶部注释说明：State machine for gating message writes during an initial flush. When a bridge session starts, historical messages ar... |
| `inboundAttachments.ts` | 175 | `InboundAttachment`, `extractInboundAttachments`, `resolveInboundAttachments`, `prependPathRefs`, `resolveAndPrepend` | 功能实现文件；导出符号以 `InboundAttachment, extractInboundAttachments, resolveInboundAttachments, prependPathRefs` 为主，顶部注释说明：Resolve file_uuid attachments on inbound bridge user messages. Web composer uploads via cookie-authed /api/{org}/uplo... |
| `inboundMessages.ts` | 80 | `extractInboundMessageFields`, `normalizeImageBlocks` | 功能实现文件；导出符号以 `extractInboundMessageFields, normalizeImageBlocks` 为主，顶部注释说明：Process an inbound user message from the bridge, extracting content and UUID for enqueueing. Supports both string con... |
| `initReplBridge.ts` | 569 | `InitBridgeOptions`, `initReplBridge` | 功能实现文件；导出符号以 `InitBridgeOptions, initReplBridge` 为主，顶部注释说明：REPL-specific wrapper around initBridgeCore. Owns the parts that read bootstrap state — gates, cwd, session ID, git c... |
| `jwtUtils.ts` | 256 | `decodeJwtPayload`, `decodeJwtExpiry`, `createTokenRefreshScheduler` | 通用辅助逻辑；导出符号以 `decodeJwtPayload, decodeJwtExpiry, createTokenRefreshScheduler` 为主，顶部注释说明：Format a millisecond duration as a human-readable string (e.g. "5m 30s"). |
| `pollConfig.ts` | 110 | `getPollIntervalConfig` | 配置读取或配置定义；导出符号以 `getPollIntervalConfig` 为主，结合所在目录可判断其服务于 `src/bridge` 这条功能线。 |
| `pollConfigDefaults.ts` | 82 | `PollIntervalConfig`, `DEFAULT_POLL_CONFIG` | 配置读取或配置定义；导出符号以 `PollIntervalConfig, DEFAULT_POLL_CONFIG` 为主，顶部注释说明：Bridge poll interval defaults. Extracted from pollConfig.ts so callers that don't need live GrowthBook tuning (daemon... |
| `remoteBridgeCore.ts` | 1008 | `EnvLessBridgeParams`, `initEnvLessBridgeCore`, `fetchRemoteCredentials`, `createCodeSession`, `type RemoteCredentials` | 功能实现文件；导出符号以 `EnvLessBridgeParams, initEnvLessBridgeCore, fetchRemoteCredentials, createCodeSession` 为主，顶部注释说明：biome-ignore-all assist/source/organizeImports: ANT-ONLY import markers must not be reordered |
| `replBridge.ts` | 2406 | `ReplBridgeHandle`, `BridgeState`, `BridgeCoreParams`, `BridgeCoreHandle`, `initBridgeCore`, `startWorkPollLoop` | 功能实现文件；导出符号以 `ReplBridgeHandle, BridgeState, BridgeCoreParams, BridgeCoreHandle` 为主，顶部注释说明：biome-ignore-all assist/source/organizeImports: ANT-ONLY import markers must not be reordered |
| `replBridgeHandle.ts` | 36 | `setReplBridgeHandle`, `getReplBridgeHandle`, `getSelfBridgeCompatId` | 功能实现文件；导出符号以 `setReplBridgeHandle, getReplBridgeHandle, getSelfBridgeCompatId` 为主，顶部注释说明：Global pointer to the active REPL bridge handle, so callers outside useReplBridge's React tree (tools, slash commands... |
| `replBridgeTransport.ts` | 370 | `ReplBridgeTransport`, `createV1ReplTransport`, `createV2ReplTransport` | 功能实现文件；导出符号以 `ReplBridgeTransport, createV1ReplTransport, createV2ReplTransport` 为主，顶部注释说明：Transport abstraction for replBridge. Covers exactly the surface that replBridge.ts uses against HybridTransport so t... |
| `sessionIdCompat.ts` | 57 | `setCseShimGate`, `toCompatSessionId`, `toInfraSessionId` | 功能实现文件；导出符号以 `setCseShimGate, toCompatSessionId, toInfraSessionId` 为主，顶部注释说明：Session ID tag translation helpers for the CCR v2 compat layer. Lives in its own file (rather than workSecret.ts) so ... |
| `sessionRunner.ts` | 550 | `safeFilenameId`, `PermissionRequest`, `createSessionSpawner`, `extractActivities` | 功能实现文件；导出符号以 `safeFilenameId, PermissionRequest, createSessionSpawner, extractActivities` 为主，顶部注释说明：Sanitize a session ID for use in file names. Strips any characters that could cause path traversal (e.g. `../`, `/`) ... |
| `trustedDevice.ts` | 210 | `getTrustedDeviceToken`, `clearTrustedDeviceTokenCache`, `clearTrustedDeviceToken`, `enrollTrustedDevice` | 功能实现文件；导出符号以 `getTrustedDeviceToken, clearTrustedDeviceTokenCache, clearTrustedDeviceToken, enrollTrustedDevice` 为主，顶部注释说明：Trusted device token source for bridge (remote-control) sessions. Bridge sessions have SecurityTier=ELEVATED on the s... |
| `types.ts` | 262 | `DEFAULT_SESSION_TIMEOUT_MS`, `BRIDGE_LOGIN_INSTRUCTION`, `BRIDGE_LOGIN_ERROR`, `REMOTE_CONTROL_DISCONNECTED_MSG`, `WorkData`, `WorkResponse` | 类型定义；导出符号以 `DEFAULT_SESSION_TIMEOUT_MS, BRIDGE_LOGIN_INSTRUCTION, BRIDGE_LOGIN_ERROR, REMOTE_CONTROL_DISCONNECTED_MSG` 为主，顶部注释说明：Default per-session timeout (24 hours). |
| `workSecret.ts` | 127 | `decodeWorkSecret`, `buildSdkUrl`, `sameSessionId`, `buildCCRv2SdkUrl`, `registerWorker` | 功能实现文件；导出符号以 `decodeWorkSecret, buildSdkUrl, sameSessionId, buildCCRv2SdkUrl` 为主，顶部注释说明：Decode a base64url-encoded work secret and validate its version. |

## 直接子目录说明
该目录没有直接子目录。

