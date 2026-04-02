# 目录说明：`src/buddy`

## 目录定位
该目录是 `src` 下的子模块，围绕 `buddy` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/buddy`
- 直接文件数：6
- 直接子目录数：0
- 递归文件数：6
- 主要文件类型：`.ts` x 4、`.tsx` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (8)、`src` (2)、`src/state` (2)、`src/hooks` (1)、`src/ink` (1)、`src/types` (1)、`src/context` (1)
- 最常引用该目录的仓库内目录：`src/components/PromptInput` (2)、`src/utils` (2)、`src/screens` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `CompanionSprite.tsx` | 371 | `MIN_COLS_FOR_FULL_SPRITE`, `companionReservedColumns`, `CompanionSprite`, `CompanionFloatingBubble` | 界面组件或交互视图；导出符号以 `MIN_COLS_FOR_FULL_SPRITE, companionReservedColumns, CompanionSprite, CompanionFloatingBubble` 为主，结合所在目录可判断其服务于 `src/buddy` 这条功能线。 |
| `companion.ts` | 133 | `Roll`, `roll`, `rollWithSeed`, `companionUserId`, `getCompanion` | 功能实现文件；导出符号以 `Roll, roll, rollWithSeed, companionUserId` 为主，结合所在目录可判断其服务于 `src/buddy` 这条功能线。 |
| `prompt.ts` | 36 | `companionIntroText`, `getCompanionIntroAttachment` | 提示词/提示模板定义；导出符号以 `companionIntroText, getCompanionIntroAttachment` 为主，结合所在目录可判断其服务于 `src/buddy` 这条功能线。 |
| `sprites.ts` | 514 | `renderSprite`, `spriteFrameCount`, `renderFace` | 功能实现文件；导出符号以 `renderSprite, spriteFrameCount, renderFace` 为主，结合所在目录可判断其服务于 `src/buddy` 这条功能线。 |
| `types.ts` | 148 | `RARITIES`, `Rarity`, `duck`, `goose`, `blob`, `cat` | 类型定义；导出符号以 `RARITIES, Rarity, duck, goose` 为主，结合所在目录可判断其服务于 `src/buddy` 这条功能线。 |
| `useBuddyNotification.tsx` | 98 | `isBuddyTeaserWindow`, `isBuddyLive`, `useBuddyNotification`, `findBuddyTriggerPositions` | 界面组件或交互视图；导出符号以 `isBuddyTeaserWindow, isBuddyLive, useBuddyNotification, findBuddyTriggerPositions` 为主，结合所在目录可判断其服务于 `src/buddy` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

