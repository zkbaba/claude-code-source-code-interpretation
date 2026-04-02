# 目录说明：`src/keybindings`

## 目录定位
快捷键定义与解析目录，包含 schema、解析器、保留键位和用户自定义加载。

## 目录快照
- 相对路径：`src/keybindings`
- 直接文件数：14
- 直接子目录数：0
- 递归文件数：14
- 主要文件类型：`.ts` x 12、`.tsx` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (15)、`src` (5)、`src/services/analytics` (4)、`src/ink/events` (2)、`src/context` (1)、`utils` (1)
- 最常引用该目录的仓库内目录：`src/components` (32)、`src/hooks` (15)、`src/components/agents/new-agent-creation/wizard-steps` (7)、`src/components/PromptInput` (7)、`src/components/tasks` (6)、`src/commands/plugin` (6)、`src/skills/bundled` (5)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `KeybindingContext.tsx` | 243 | `KeybindingProvider`, `useKeybindingContext`, `useOptionalKeybindingContext`, `useRegisterKeybindingContext` | 上下文状态定义；导出符号以 `KeybindingProvider, useKeybindingContext, useOptionalKeybindingContext, useRegisterKeybindingContext` 为主，顶部注释说明：Handler registration for action callbacks |
| `KeybindingProviderSetup.tsx` | 308 | `KeybindingSetup` | Provider/上下文注入层；导出符号以 `KeybindingSetup` 为主，顶部注释说明：Setup utilities for integrating KeybindingProvider into the app. This file provides the bindings and a composed provi... |
| `defaultBindings.ts` | 340 | `DEFAULT_BINDINGS` | 功能实现文件；导出符号以 `DEFAULT_BINDINGS` 为主，顶部注释说明：Default keybindings that match current Claude Code behavior. These are loaded first, then user keybindings.json overr... |
| `loadUserBindings.ts` | 472 | `isKeybindingCustomizationEnabled`, `KeybindingsLoadResult`, `getKeybindingsPath`, `loadKeybindings`, `loadKeybindingsSync`, `loadKeybindingsSyncWithWarnings` | 功能实现文件；导出符号以 `isKeybindingCustomizationEnabled, KeybindingsLoadResult, getKeybindingsPath, loadKeybindings` 为主，顶部注释说明：User keybinding configuration loader with hot-reload support. Loads keybindings from ~/.claude/keybindings.json and w... |
| `match.ts` | 120 | `getKeyName`, `matchesKeystroke`, `matchesBinding` | 功能实现文件；导出符号以 `getKeyName, matchesKeystroke, matchesBinding` 为主，顶部注释说明：Modifier keys from Ink's Key type that we care about for matching. Note: `fn` from Key is intentionally excluded as i... |
| `parser.ts` | 203 | `parseKeystroke`, `parseChord`, `keystrokeToString`, `chordToString`, `keystrokeToDisplayString`, `chordToDisplayString` | 解析逻辑；导出符号以 `parseKeystroke, parseChord, keystrokeToString, chordToString` 为主，顶部注释说明：Parse a keystroke string like "ctrl+shift+k" into a ParsedKeystroke. Supports various modifier aliases (ctrl/control,... |
| `reservedShortcuts.ts` | 127 | `ReservedShortcut`, `NON_REBINDABLE`, `TERMINAL_RESERVED`, `MACOS_RESERVED`, `getReservedShortcuts`, `normalizeKeyForComparison` | 功能实现文件；导出符号以 `ReservedShortcut, NON_REBINDABLE, TERMINAL_RESERVED, MACOS_RESERVED` 为主，顶部注释说明：Shortcuts that are typically intercepted by the OS, terminal, or shell and will likely never reach the application. |
| `resolver.ts` | 244 | `ResolveResult`, `ChordResolveResult`, `resolveKey`, `getBindingDisplayText`, `keystrokesEqual`, `resolveKeyWithChordState` | 解析/决策分发逻辑；导出符号以 `ResolveResult, ChordResolveResult, resolveKey, getBindingDisplayText` 为主，顶部注释说明：Resolve a key input to an action. Pure function - no state, no side effects, just matching logic. @param input - The ... |
| `schema.ts` | 236 | `KEYBINDING_CONTEXTS`, `KEYBINDING_CONTEXT_DESCRIPTIONS`, `KEYBINDING_ACTIONS`, `KeybindingBlockSchema`, `KeybindingsSchema`, `KeybindingsSchemaType` | schema 或约束定义；导出符号以 `KEYBINDING_CONTEXTS, KEYBINDING_CONTEXT_DESCRIPTIONS, KEYBINDING_ACTIONS, KeybindingBlockSchema` 为主，顶部注释说明：Zod schema for keybindings.json configuration. Used for validation and JSON schema generation. |
| `shortcutFormat.ts` | 63 | `getShortcutDisplay` | 功能实现文件；导出符号以 `getShortcutDisplay` 为主，结合所在目录可判断其服务于 `src/keybindings` 这条功能线。 |
| `template.ts` | 52 | `generateKeybindingsTemplate` | 功能实现文件；导出符号以 `generateKeybindingsTemplate` 为主，顶部注释说明：Keybindings template generator. Generates a well-documented template file for ~/.claude/keybindings.json |
| `useKeybinding.ts` | 196 | `useKeybinding`, `useKeybindings` | 功能实现文件；导出符号以 `useKeybinding, useKeybindings` 为主，顶部注释说明：Which context this binding belongs to (default: 'Global') |
| `useShortcutDisplay.ts` | 59 | `useShortcutDisplay` | 功能实现文件；导出符号以 `useShortcutDisplay` 为主，顶部注释说明：Hook to get the display text for a configured shortcut. Returns the configured binding or a fallback if unavailable. ... |
| `validate.ts` | 498 | `KeybindingWarningType`, `KeybindingWarning`, `checkDuplicateKeysInJson`, `validateUserConfig`, `checkDuplicates`, `checkReservedShortcuts` | 功能实现文件；导出符号以 `KeybindingWarningType, KeybindingWarning, checkDuplicateKeysInJson, validateUserConfig` 为主，顶部注释说明：Types of validation issues that can occur with keybindings. |

## 直接子目录说明
该目录没有直接子目录。

