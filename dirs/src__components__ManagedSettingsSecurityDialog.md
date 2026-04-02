# 目录说明：`src/components/ManagedSettingsSecurityDialog`

## 目录定位
该目录是 `src/components` 下的子模块，围绕 `ManagedSettingsSecurityDialog` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/components/ManagedSettingsSecurityDialog`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.tsx` x 1、`.ts` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils/settings` (2)、`src/utils` (2)、`src/hooks` (1)、`src` (1)、`src/keybindings` (1)、`src/components/CustomSelect` (1)、`src/components/permissions` (1)
- 最常引用该目录的仓库内目录：`src/services/remoteManagedSettings` (2)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `ManagedSettingsSecurityDialog.tsx` | 149 | `ManagedSettingsSecurityDialog` | 对话框或弹窗组件；导出符号以 `ManagedSettingsSecurityDialog` 为主，结合所在目录可判断其服务于 `src/components/ManagedSettingsSecurityDialog` 这条功能线。 |
| `utils.ts` | 144 | `DangerousSettings`, `extractDangerousSettings`, `hasDangerousSettings`, `hasDangerousSettingsChanged`, `formatDangerousSettingsList` | 通用辅助逻辑；导出符号以 `DangerousSettings, extractDangerousSettings, hasDangerousSettings, hasDangerousSettingsChanged` 为主，顶部注释说明：Extract dangerous settings from a settings object. Dangerous env vars are determined by checking against SAFE_ENV_VAR... |

## 直接子目录说明
该目录没有直接子目录。

