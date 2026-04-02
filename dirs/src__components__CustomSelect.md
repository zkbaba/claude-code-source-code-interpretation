# 目录说明：`src/components/CustomSelect`

## 目录定位
该目录是 `src/components` 下的子模块，围绕 `CustomSelect` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/components/CustomSelect`
- 直接文件数：10
- 直接子目录数：0
- 递归文件数：10
- 主要文件类型：`.ts` x 6、`.tsx` x 4

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (10)、`src` (5)、`src/components` (3)、`src/keybindings` (2)、`src/components/design-system` (2)、`src/context` (2)、`src/ink/events` (2)
- 最常引用该目录的仓库内目录：`src/components` (36)、`src/components/permissions/rules` (7)、`src/components/mcp` (4)、`src/components/hooks` (4)、`src/components/agents/new-agent-creation/wizard-steps` (3)、`src/components/agents` (2)、`src/components/permissions` (2)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `SelectMulti.tsx` | 213 | `SelectMultiProps`, `SelectMulti` | 界面组件或交互视图；导出符号以 `SelectMultiProps, SelectMulti` 为主，顶部注释说明：Text for the submit button. When provided, a submit button is shown and Enter toggles selection (submit only fires wh... |
| `index.ts` | 3 | 未显式导出或以默认导出为主 | 目录导出或注册入口；文件名指向 `index` 这一职责，结合所在目录可判断其服务于 `src/components/CustomSelect` 这条功能线。 |
| `option-map.ts` | 50 | 未显式导出或以默认导出为主 | 界面组件或交互视图；文件名指向 `option / map` 这一职责，结合所在目录可判断其服务于 `src/components/CustomSelect` 这条功能线。 |
| `select-input-option.tsx` | 488 | `SelectInputOption` | 界面组件或交互视图；导出符号以 `SelectInputOption` 为主，顶部注释说明：eslint-disable-next-line custom-rules/prefer-use-keybindings -- UP arrow exit not in Attachments bindings |
| `select-option.tsx` | 68 | `SelectOptionProps`, `SelectOption` | 界面组件或交互视图；导出符号以 `SelectOptionProps, SelectOption` 为主，顶部注释说明：Determines if option is focused. |
| `select.tsx` | 690 | `OptionWithDescription`, `SelectProps`, `Select` | 界面组件或交互视图；导出符号以 `OptionWithDescription, SelectProps, Select` 为主，结合所在目录可判断其服务于 `src/components/CustomSelect` 这条功能线。 |
| `use-multi-select-state.ts` | 414 | `UseMultiSelectStateProps`, `MultiSelectState`, `useMultiSelectState` | 状态存取与派生逻辑；导出符号以 `UseMultiSelectStateProps, MultiSelectState, useMultiSelectState` 为主，顶部注释说明：eslint-disable-next-line custom-rules/prefer-use-keybindings -- raw space/arrow multiselect input |
| `use-select-input.ts` | 287 | `UseSelectProps`, `useSelectInput` | 界面组件或交互视图；导出符号以 `UseSelectProps, useSelectInput` 为主，顶部注释说明：When disabled, user input is ignored. @default false |
| `use-select-navigation.ts` | 653 | `UseSelectNavigationProps`, `SelectNavigation`, `useSelectNavigation` | 界面组件或交互视图；导出符号以 `UseSelectNavigationProps, SelectNavigation, useSelectNavigation` 为主，顶部注释说明：Map where key is option's value and value is option's index. |
| `use-select-state.ts` | 157 | `UseSelectStateProps`, `SelectState`, `useSelectState` | 状态存取与派生逻辑；导出符号以 `UseSelectStateProps, SelectState, useSelectState` 为主，顶部注释说明：Number of items to display. @default 5 |

## 直接子目录说明
该目录没有直接子目录。

