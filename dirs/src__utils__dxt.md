# 目录说明：`src/utils/dxt`

## 目录定位
该目录是 `src/utils` 下的子模块，围绕 `dxt` 这一主题组织实现文件。

## 目录快照
- 相对路径：`src/utils/dxt`
- 直接文件数：2
- 直接子目录数：0
- 递归文件数：2
- 主要文件类型：`.ts` x 2

## 依赖关系观察
- 该目录最常引用的仓库内目录：`src/utils` (6)
- 最常引用该目录的仓库内目录：`src/utils/plugins` (4)

## 直接文件说明
| 文件 | 行数 | 导出/关键符号 | 说明 |
|---|---:|---|---|
| `helpers.ts` | 88 | `validateManifest`, `parseAndValidateManifestFromText`, `parseAndValidateManifestFromBytes`, `generateExtensionId` | 辅助函数集合；导出符号以 `validateManifest, parseAndValidateManifestFromText, parseAndValidateManifestFromBytes, generateExtensionId` 为主，顶部注释说明：Parses and validates a DXT manifest from a JSON object. Lazy-imports @anthropic-ai/mcpb: that package uses zod v3 whi... |
| `zip.ts` | 226 | `isPathSafe`, `validateZipFile`, `unzipFile`, `parseZipModes`, `readAndUnzipFile` | 基础辅助逻辑；导出符号以 `isPathSafe, validateZipFile, unzipFile, parseZipModes` 为主，顶部注释说明：State tracker for zip file validation during extraction |

## 直接子目录说明
该目录没有直接子目录。

