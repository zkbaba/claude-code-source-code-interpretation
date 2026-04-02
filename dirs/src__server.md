# 目录说明：`src/server`

## 目录定位
本地直连会话与服务器端配套目录，负责 direct connect 等会话建立。

## 目录快照
- 相对路径：`src/server`
- 直接文件数：3
- 直接子目录数：0
- 递归文件数：3
- 主要文件类型：`.ts` x 3

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (5)、`src/entrypoints` (1)、`src/entrypoints/sdk` (1)、`src/remote` (1)、`src/utils/teleport` (1)
- 最常引用该目录的仓库内目录：`src` (1)、`src/screens` (1)、`src/hooks` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `createDirectConnectSession.ts` | 88 | `DirectConnectError`, `createDirectConnectSession` | 功能实现文件；导出符号以 `DirectConnectError, createDirectConnectSession` 为主，顶部注释说明：Errors thrown by createDirectConnectSession when the connection fails. |
| `directConnectManager.ts` | 213 | `DirectConnectConfig`, `DirectConnectCallbacks`, `DirectConnectSessionManager` | 资源或生命周期管理器；导出符号以 `DirectConnectConfig, DirectConnectCallbacks, DirectConnectSessionManager` 为主，结合所在目录可判断其服务于 `src/server` 这条功能线。 |
| `types.ts` | 57 | `connectResponseSchema`, `ServerConfig`, `SessionState`, `SessionInfo`, `SessionIndexEntry`, `SessionIndex` | 类型定义；导出符号以 `connectResponseSchema, ServerConfig, SessionState, SessionInfo` 为主，顶部注释说明：Idle timeout for detached sessions (ms). 0 = never expire. |

## 直接子目录说明
该目录没有直接子目录。

