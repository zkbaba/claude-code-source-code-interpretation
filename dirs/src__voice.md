# 目录说明：`src/voice`

## 目录定位
该目录是 `src` 下的子模块，围绕 `voice` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/voice`
- 直接文件数：1
- 直接子目录数：0
- 递归文件数：1
- 主要文件类型：`.ts` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/services/analytics` (1)、`src/utils` (1)
- 最常引用该目录的仓库内目录：`src/commands/voice` (2)、`src/components/LogoV2` (1)、`src/tools/ConfigTool` (1)、`src/hooks` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `voiceModeEnabled.ts` | 54 | `isVoiceGrowthBookEnabled`, `hasVoiceAuth`, `isVoiceModeEnabled` | 功能实现文件；导出符号以 `isVoiceGrowthBookEnabled, hasVoiceAuth, isVoiceModeEnabled` 为主，顶部注释说明：Kill-switch check for voice mode. Returns true unless the `tengu_amber_quartz_disabled` GrowthBook flag is flipped on... |

## 直接子目录说明
该目录没有直接子目录。

