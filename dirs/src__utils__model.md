# 目录说明：`src/utils/model`

## 目录定位
该目录是 `src/utils` 下的子模块，围绕 `model` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/utils/model`
- 直接文件数：16
- 直接子目录数：0
- 递归文件数：16
- 主要文件类型：`.ts` x 16

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (29)、`src/utils/settings` (4)、`src/utils/permissions` (2)、`src/bootstrap` (2)、`src/constants` (2)、`services/analytics` (1)、`services` (1)
- 最常引用该目录的仓库内目录：`src/utils` (31)、`src` (7)、`src/components` (7)、`src/tools/AgentTool` (7)、`src/commands/model` (6)、`src/services/api` (5)、`src/migrations` (5)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `agent.ts` | 157 | `AGENT_MODEL_OPTIONS`, `AgentModelAlias`, `AgentModelOption`, `getDefaultSubagentModel`, `getAgentModel`, `getAgentModelDisplay` | 基础辅助逻辑；导出符号以 `AGENT_MODEL_OPTIONS, AgentModelAlias, AgentModelOption, getDefaultSubagentModel` 为主，顶部注释说明：Get the default subagent model. Returns 'inherit' so subagents inherit the model from the parent thread. |
| `aliases.ts` | 25 | `MODEL_ALIASES`, `ModelAlias`, `isModelAlias`, `MODEL_FAMILY_ALIASES`, `isModelFamilyAlias` | 基础辅助逻辑；导出符号以 `MODEL_ALIASES, ModelAlias, isModelAlias, MODEL_FAMILY_ALIASES` 为主，顶部注释说明：Bare model family aliases that act as wildcards in the availableModels allowlist. When "opus" is in the allowlist, AN... |
| `antModels.ts` | 64 | `AntModel`, `AntModelSwitchCalloutConfig`, `AntModelOverrideConfig`, `getAntModelOverrideConfig`, `getAntModels`, `resolveAntModel` | 模型选择、模型能力或模型映射逻辑；导出符号以 `AntModel, AntModelSwitchCalloutConfig, AntModelOverrideConfig, getAntModelOverrideConfig` 为主，顶部注释说明：Model defaults to adaptive thinking and rejects `thinking: { type: 'disabled' }`. |
| `bedrock.ts` | 265 | `getBedrockInferenceProfiles`, `findFirstMatch`, `createBedrockRuntimeClient`, `getInferenceProfileBackingModel`, `isFoundationModel`, `extractModelIdFromArn` | 基础辅助逻辑；导出符号以 `getBedrockInferenceProfiles, findFirstMatch, createBedrockRuntimeClient, getInferenceProfileBackingModel` 为主，结合所在目录可判断其服务于 `src/utils/model` 这条功能线。 |
| `check1mAccess.ts` | 72 | `checkOpus1mAccess`, `checkSonnet1mAccess` | 基础辅助逻辑；导出符号以 `checkOpus1mAccess, checkSonnet1mAccess` 为主，顶部注释说明：Check if extra usage is enabled based on the cached disabled reason. Extra usage is considered enabled if there's no ... |
| `configs.ts` | 118 | `ModelConfig`, `CLAUDE_3_7_SONNET_CONFIG`, `CLAUDE_3_5_V2_SONNET_CONFIG`, `CLAUDE_3_5_HAIKU_CONFIG`, `CLAUDE_HAIKU_4_5_CONFIG`, `CLAUDE_SONNET_4_CONFIG` | 配置读取或配置定义；导出符号以 `ModelConfig, CLAUDE_3_7_SONNET_CONFIG, CLAUDE_3_5_V2_SONNET_CONFIG, CLAUDE_3_5_HAIKU_CONFIG` 为主，顶部注释说明：@[MODEL LAUNCH]: Add a new CLAUDE_*_CONFIG constant here. Double check the correct model strings |
| `contextWindowUpgradeCheck.ts` | 47 | `getUpgradeMessage` | 上下文状态定义；导出符号以 `getUpgradeMessage` 为主，顶部注释说明：@[MODEL LAUNCH]: Add a branch for the new model if it supports a 1M context upgrade path. |
| `deprecation.ts` | 101 | `getModelDeprecationWarning` | 基础辅助逻辑；导出符号以 `getModelDeprecationWarning` 为主，顶部注释说明：Model deprecation utilities Contains information about deprecated models and their retirement dates. |
| `model.ts` | 618 | `ModelShortName`, `ModelName`, `ModelSetting`, `getSmallFastModel`, `isNonCustomOpusModel`, `getUserSpecifiedModelSetting` | 模型选择、模型能力或模型映射逻辑；导出符号以 `ModelShortName, ModelName, ModelSetting, getSmallFastModel` 为主，顶部注释说明：biome-ignore-all assist/source/organizeImports: ANT-ONLY import markers must not be reordered |
| `modelAllowlist.ts` | 170 | `isModelAllowed` | 模型选择、模型能力或模型映射逻辑；导出符号以 `isModelAllowed` 为主，顶部注释说明：Check if a model belongs to a given family by checking if its name (or resolved name) contains the family identifier. |
| `modelCapabilities.ts` | 118 | `ModelCapability`, `getModelCapability`, `refreshModelCapabilities` | 模型选择、模型能力或模型映射逻辑；导出符号以 `ModelCapability, getModelCapability, refreshModelCapabilities` 为主，结合所在目录可判断其服务于 `src/utils/model` 这条功能线。 |
| `modelOptions.ts` | 540 | `ModelOption`, `getDefaultOptionForUser`, `getSonnet46_1MOption`, `getOpus46_1MOption`, `getMaxSonnet46_1MOption`, `getMaxOpus46_1MOption` | 模型选择、模型能力或模型映射逻辑；导出符号以 `ModelOption, getDefaultOptionForUser, getSonnet46_1MOption, getOpus46_1MOption` 为主，顶部注释说明：biome-ignore-all assist/source/organizeImports: ANT-ONLY import markers must not be reordered |
| `modelStrings.ts` | 166 | `ModelStrings`, `resolveOverriddenModel`, `getModelStrings`, `ensureModelStringsInitialized` | 模型选择、模型能力或模型映射逻辑；导出符号以 `ModelStrings, resolveOverriddenModel, getModelStrings, ensureModelStringsInitialized` 为主，顶部注释说明：Maps each model version to its provider-specific model ID string. Derived from ALL_MODEL_CONFIGS — adding a model the... |
| `modelSupportOverrides.ts` | 50 | `ModelCapabilityOverride`, `get3PModelCapabilityOverride` | 模型选择、模型能力或模型映射逻辑；导出符号以 `ModelCapabilityOverride, get3PModelCapabilityOverride` 为主，顶部注释说明：Check whether a 3p model capability override is set for a model that matches one of the pinned ANTHROPIC_DEFAULT_*_MO... |
| `providers.ts` | 40 | `APIProvider`, `getAPIProvider`, `getAPIProviderForStatsig`, `isFirstPartyAnthropicBaseUrl` | Provider/上下文注入层；导出符号以 `APIProvider, getAPIProvider, getAPIProviderForStatsig, isFirstPartyAnthropicBaseUrl` 为主，顶部注释说明：Check if ANTHROPIC_BASE_URL is a first-party Anthropic API URL. Returns true if not set (default API) or points to ap... |
| `validateModel.ts` | 159 | `validateModel` | 模型选择、模型能力或模型映射逻辑；导出符号以 `validateModel` 为主，顶部注释说明：biome-ignore-all assist/source/organizeImports: ANT-ONLY import markers must not be reordered |

## 直接子目录说明
该目录没有直接子目录。

