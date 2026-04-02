# 目录说明：`src/commands/terminalSetup`

## 目录定位
该目录是 `src/commands` 下的子模块，围绕 `terminalSetup` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/commands/terminalSetup`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.ts` x 1、`.tsx` x 1

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (11)、`src` (4)、`utils` (1)、`src/ink` (1)、`src/types` (1)
- 最常引用该目录的仓库内目录：`src/components/PromptInput` (2)、`src` (1)、`src/components` (1)、`src/services/tips` (1)、`src/hooks` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `index.ts` | 23 | 未显式导出或以默认导出为主 | 目录导出或注册入口；文件名指向 `index` 这一职责，顶部注释说明：Terminals that natively support CSI u / Kitty keyboard protocol |
| `terminalSetup.tsx` | 531 | `getNativeCSIuTerminalDisplayName`, `shouldOfferTerminalSetup`, `setupTerminal`, `isShiftEnterKeyBindingInstalled`, `hasUsedBackslashReturn`, `markBackslashReturnUsed` | 界面组件或交互视图；导出符号以 `getNativeCSIuTerminalDisplayName, shouldOfferTerminalSetup, setupTerminal, isShiftEnterKeyBindingInstalled` 为主，结合所在目录可判断其服务于 `src/commands/terminalSetup` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

