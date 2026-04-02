# 目录说明：`src/services/policyLimits`

## 目录定位
该目录是 `src/services` 下的子模块，围绕 `policyLimits` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/services/policyLimits`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.ts` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (11)、`src/constants` (1)、`src/utils/model` (1)、`src/services/api` (1)
- 最常引用该目录的仓库内目录：`src/components/FeedbackSurvey` (2)、`src` (1)、`src/entrypoints` (1)、`src/skills/bundled` (1)、`src/tools/RemoteTriggerTool` (1)、`src/bridge` (1)、`src/utils/background/remote` (1)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `index.ts` | 663 | `_resetPolicyLimitsForTesting`, `initializePolicyLimitsLoadingPromise`, `isPolicyLimitsEligible`, `waitForPolicyLimitsToLoad`, `isPolicyAllowed`, `loadPolicyLimits` | 目录导出或注册入口；导出符号以 `_resetPolicyLimitsForTesting, initializePolicyLimitsLoadingPromise, isPolicyLimitsEligible, waitForPolicyLimitsToLoad` 为主，顶部注释说明：Policy Limits Service Fetches organization-level policy restrictions from the API and uses them to disable CLI featur... |
| `types.ts` | 27 | `PolicyLimitsResponseSchema`, `PolicyLimitsResponse`, `PolicyLimitsFetchResult` | 类型定义；导出符号以 `PolicyLimitsResponseSchema, PolicyLimitsResponse, PolicyLimitsFetchResult` 为主，顶部注释说明：Schema for the policy limits API response Only blocked policies are included. If a policy key is absent, it's allowed. |

## 直接子目录说明
该目录没有直接子目录。

