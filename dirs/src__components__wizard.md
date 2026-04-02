# 目录说明：`src/components/wizard`

## 目录定位
该目录是 `src/components` 下的子模块，围绕 `wizard` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/components/wizard`
- 直接文件数：5
- 直接子目录数：0
- 递归文件数：5
- 主要文件类型：`.tsx` x 3、`.ts` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/components/design-system` (3)、`src/hooks` (2)、`src/utils` (1)、`src` (1)、`src/components` (1)
- 最常引用该目录的仓库内目录：`src/components/agents/new-agent-creation/wizard-steps` (23)、`src/components/agents/new-agent-creation` (2)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `WizardDialogLayout.tsx` | 65 | `WizardDialogLayout` | 对话框或弹窗组件；导出符号以 `WizardDialogLayout` 为主，结合所在目录可判断其服务于 `src/components/wizard` 这条功能线。 |
| `WizardNavigationFooter.tsx` | 24 | `WizardNavigationFooter` | 向导流程组件；导出符号以 `WizardNavigationFooter` 为主，结合所在目录可判断其服务于 `src/components/wizard` 这条功能线。 |
| `WizardProvider.tsx` | 213 | `WizardContext`, `WizardProvider` | Provider/上下文注入层；导出符号以 `WizardContext, WizardProvider` 为主，顶部注释说明：Use any here for the context since it will be cast properly when used |
| `index.ts` | 9 | `useWizard`, `WizardDialogLayout`, `WizardNavigationFooter`, `WizardProvider` | 目录导出或注册入口；导出符号以 `useWizard, WizardDialogLayout, WizardNavigationFooter, WizardProvider` 为主，结合所在目录可判断其服务于 `src/components/wizard` 这条功能线。 |
| `useWizard.ts` | 13 | `useWizard` | 向导流程组件；导出符号以 `useWizard` 为主，结合所在目录可判断其服务于 `src/components/wizard` 这条功能线。 |

## 直接子目录说明
该目录没有直接子目录。

