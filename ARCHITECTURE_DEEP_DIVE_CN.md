# Claude Code 源码深度介绍

本文不是按目录枚举文件，而是从“系统怎么跑起来”的角度，对 `claude-code-source-code-main` 做一份人工整理版介绍。适合在已经看过目录索引后，继续理解主执行链路、关键模块分工和阅读顺序。

## 1. 先说结论

这个项目本质上是一个终端中的 Agent Runtime，外层是 CLI/TUI，内层是一个“消息循环 + 工具执行 + 状态管理 + 外部集成”的代理框架。

从职责拆开看：

- `src/entrypoints/cli.tsx`
  负责 CLI 快路径分流，例如版本输出、bridge、daemon、background session 等。
- `src/main.tsx`
  负责真正的启动装配，初始化配置、权限、遥测、插件、技能、MCP、命令和工具池。
- `src/screens/REPL.tsx`
  负责交互式终端主界面，把输入框、消息流、任务面板、权限弹窗和各种 hooks 串起来。
- `src/QueryEngine.ts`
  负责“一个会话”的生命周期管理，维护消息、预算、权限拒绝、文件缓存和多轮提交状态。
- `src/query.ts`
  负责“单次查询/单轮 Agent 循环”的核心逻辑：发请求、接收流式输出、识别 tool_use、执行工具、回填 tool_result、继续追问直到终止。
- `src/tools.ts` + `src/tools/*`
  负责把模型可调用能力注册成标准工具。
- `src/commands.ts` + `src/commands/*`
  负责把用户命令注册成命令体系。
- `src/services/*`
  负责 API、MCP、compact、analytics、plugins、remote settings 等服务层。
- `src/components/*` + `src/ink/*`
  负责终端 UI 和交互表现层。

一句话概括：

> 这是一个把 Claude API、工具调用、终端 UI、权限系统、插件系统和远程集成，统一装配进一个交互式 Agent Runtime 的项目。

## 2. 顶层执行链路

```mermaid
flowchart TD
    A[用户启动 CLI] --> B[src/entrypoints/cli.tsx]
    B --> C[src/main.tsx]
    C --> D[初始化配置/状态/遥测/插件/MCP]
    D --> E[src/screens/REPL.tsx]
    E --> F[用户输入 Prompt 或命令]
    F --> G[src/QueryEngine.ts]
    G --> H[src/query.ts]
    H --> I[src/services/api/claude.ts]
    I --> J[Claude 流式响应]
    J --> K{是否产生 tool_use}
    K -- 否 --> L[生成 assistant 消息并渲染]
    K -- 是 --> M[src/services/tools/toolOrchestration.ts]
    M --> N[src/tools/* 执行具体工具]
    N --> O[回填 tool_result]
    O --> H
    L --> E
```

这个链路里有两个关键切分：

- 启动装配链路：`cli.tsx -> main.tsx -> REPL.tsx`
- Agent 运行链路：`REPL.tsx -> QueryEngine.ts -> query.ts -> API/Tools`

## 3. 启动阶段在做什么

### 3.1 `src/entrypoints/cli.tsx`

它不是完整应用逻辑，而是启动入口的“分发器”。

从代码可以直接看到几个设计点：

- 先处理极轻量快路径，例如 `--version`
- 再根据参数决定是否进入特殊模式
- 特殊模式包括：
  - `--claude-in-chrome-mcp`
  - `--chrome-native-host`
  - `remote-control` / `bridge`
  - `daemon`
  - background session 相关命令
  - 若干 feature gate 下的内部模式

这说明项目的 CLI 不是单一前台界面，而是一个多入口运行时壳层。

### 3.2 `src/main.tsx`

`main.tsx` 是真正的系统装配中心。

从导入和启动顺序可以看出，它会在早期并行触发很多预热动作：

- MDM 配置读取
- keychain 预取
- 配置和环境变量装配
- telemetry / analytics 初始化
- remote managed settings 加载
- policy limits 加载
- MCP 配置与资源预取
- skills / plugins 初始化
- 命令和工具池生成

它的特点不是“业务逻辑集中”，而是“系统依赖集中”。所以阅读 `main.tsx` 时最应该关注的是：

- 它初始化了哪些能力
- 哪些能力在启动前必须完成
- 哪些能力被延迟到运行中
- 哪些能力受 feature gate 控制

## 4. 交互层怎么组织

### 4.1 `src/screens/REPL.tsx`

`REPL.tsx` 是交互式模式的总控屏幕。它非常大，原因不是单点逻辑复杂，而是它承担了太多“会话 UI 编排”职责。

它主要负责：

- 维护消息列表和当前输入状态
- 绑定快捷键、搜索、通知、IDE 集成、远程会话等 hooks
- 组合 `PromptInput`、`Messages`、任务列表、权限请求弹窗、survey、callout 等组件
- 在用户提交输入后调用 `query(...)`
- 把流式事件逐步转成 UI 消息
- 维护任务、文件历史、speculation、session restore、background session 等运行期状态

可以把它理解成：

> “Agent 会话控制台”的总装配层，而不是单纯的消息页面。

### 4.2 `src/components/Messages.tsx`

`Messages.tsx` 是消息显示层的核心组件。

从代码能看到它做的不只是渲染数组，而是包含大量“消息重写和显示策略”：

- 对消息做 normalize / reorder
- 折叠 background bash 通知
- 折叠 hook summary、read/search group、teammate shutdown 等噪声
- 在 brief mode 下过滤非关键消息
- 支持 streaming text / streaming thinking / streaming tool use
- 配合虚拟列表与 transcript search 提升大对话性能

这说明消息系统是“语义化消息流”，不是简单聊天气泡。

## 5. Agent 核心循环怎么运转

### 5.1 `src/QueryEngine.ts`

`QueryEngine` 管理的是“一个会话”的长期状态，不是单次 API 请求。

它保存的状态包括：

- 当前消息历史
- abort controller
- permission denials
- usage 汇总
- 文件读取缓存
- 已发现技能名
- 已加载记忆路径

它对外暴露的重点方法是 `submitMessage(...)`。这个方法相当于：

1. 接收一条新的用户输入
2. 组装当前会话配置
3. 包装权限校验逻辑
4. 驱动 `query(...)`
5. 持续产出 SDK/流式事件
6. 把本轮结果写回会话状态

所以：

- `QueryEngine` 解决“会话连续性”
- `query.ts` 解决“单轮执行循环”

这两个文件要分开理解。

### 5.2 `src/query.ts`

`query.ts` 是最核心的 Agent loop。

它的职责可以概括成五步：

1. 组装发给模型的消息和 system prompt
2. 调用 `src/services/api/claude.ts` 发起流式请求
3. 消费流式事件并生成 assistant / system / tombstone / summary 等消息
4. 如果模型返回 `tool_use`，则交给工具编排层执行
5. 把工具结果补回消息历史，再继续下一轮，直到终止

这份文件还处理了很多“真实产品级”问题：

- token budget
- compact / auto compact / reactive compact
- prompt too long 恢复
- max_output_tokens 恢复
- thinking block 规则
- stop hooks
- attachment / memory 注入
- slash command drain
- tool use summary

所以它不是简单的“请求 Claude 一次”，而是一个带恢复机制、带压缩机制、带工具闭环的状态机。

## 6. API 层怎么和模型交互

### `src/services/api/claude.ts`

这是模型调用适配层，不只是一个 HTTP client。

它负责：

- 把内部消息格式转换成 Anthropic SDK 所需格式
- 把工具定义转换成 API schema
- 组装 beta headers、effort、thinking、task budget、cache 相关参数
- 处理 provider / model 差异
- 记录请求日志、成本、配额状态、遥测
- 处理错误、fallback、retry、quota 提取
- 消费和规范化流式响应

这层的价值在于把“业务侧 Agent loop”与“底层模型 API 协议”隔离开。

换句话说：

- `query.ts` 关心“这轮对话怎么继续”
- `claude.ts` 关心“这个请求怎么合法且高效地发给模型”

## 7. 工具系统怎么工作

### 7.1 注册层：`src/Tool.ts` 和 `src/tools.ts`

`src/Tool.ts` 定义了统一工具协议，包括：

- 工具输入 schema
- tool use context
- permission context
- progress / notification / app state 注入能力

`src/tools.ts` 则把所有工具注册成一个池，并基于：

- 环境变量
- feature flag
- 用户类型
- MCP / swarm / worktree / LSP 等能力状态

动态决定哪些工具真的可用。

这意味着工具系统不是静态列表，而是“运行时装配出来的能力集合”。

### 7.2 执行层：`src/services/tools/toolOrchestration.ts`

当模型返回多个 `tool_use` 时，系统不会无脑串行执行，而是先分批：

- 并发安全工具合并成一个 batch
- 非并发安全工具单独串行执行

这里的判断来自工具本身的 `isConcurrencySafe(...)`。

执行模型大致是：

1. 识别每个 `tool_use` 对应的工具实现
2. 判断是否可并发
3. 调用 `runToolUse(...)`
4. 在执行过程中持续产出消息更新
5. 将上下文修改延迟或实时回写
6. 清理 in-progress tool use 状态

这层体现出该项目已经不是“玩具级 function calling”，而是一个有并发和上下文传播语义的工具运行时。

## 8. 状态系统在管理什么

### `src/state/AppStateStore.ts`

`AppState` 很大，但这是理解 REPL 的关键。

它管理的不是单一 UI 状态，而是整个平台会话态，包括：

- settings / model / verbose
- permission context
- 远程会话状态
- bridge 状态
- task 列表与前后台切换
- MCP 客户端、MCP 工具、MCP 资源
- 插件启用/禁用与安装状态
- agent definitions
- file history
- attribution
- todos
- notifications / elicitation
- thinking 开关
- session hooks
- tungsten / bagel / computer use 等扩展能力状态

因此可以把 `AppState` 看成：

> 终端 Agent 工作台的全局运行时快照。

## 9. 这个项目为什么显得“特别大”

不是因为它只有一个核心功能，而是因为它把很多能力塞进了同一个运行时：

- 普通聊天/编码代理
- 文件读写与 Shell 执行
- MCP 工具与资源
- 子代理 / team / swarm
- remote session / bridge / direct connect
- 插件系统
- 技能系统
- 记忆系统
- compact 与预算控制
- IDE 集成
- 语音 / browser / remote trigger 等 feature-gated 能力

所以它更像一个“终端版 AI Agent 平台”，而不是一个单纯的聊天客户端。

## 10. 推荐阅读顺序

如果你想继续深入，不建议再按文件名随机翻。更好的顺序是：

1. `src/entrypoints/cli.tsx`
   先看入口如何分流。
2. `src/main.tsx`
   看系统启动时装配了哪些能力。
3. `src/screens/REPL.tsx`
   看交互式会话如何组织。
4. `src/QueryEngine.ts`
   看一个会话如何跨多轮保存状态。
5. `src/query.ts`
   看单轮 Agent loop 如何执行。
6. `src/services/api/claude.ts`
   看模型请求如何被封装。
7. `src/tools.ts` 与 `src/services/tools/toolOrchestration.ts`
   看工具池和工具执行器。
8. `src/components/Messages.tsx`
   看消息流怎么变成 UI。
9. `src/state/AppStateStore.ts`
   看全局状态到底在承载什么。

## 11. 一句话理解各大目录

- `src/commands`
  用户显式触发的命令层。
- `src/tools`
  模型隐式调用的工具层。
- `src/services`
  和外部系统或复杂业务能力打交道的服务层。
- `src/utils`
  通用基础设施层。
- `src/components`
  终端 UI 组件层。
- `src/hooks`
  REPL 行为胶水层。
- `src/tasks`
  后台任务与代理执行体层。
- `src/services/mcp` + `src/server` + `src/bridge`
  外部连接与远程控制层。

## 12. 最后的判断

如果把这个仓库压缩成一句技术判断：

> 它的核心不是某一个工具、某一个 prompt 或某一个界面，而是一个围绕 Claude 构建的可扩展 Agent Runtime；CLI、TUI、工具调用、权限系统、插件系统、MCP 集成和远程会话都只是这个 Runtime 的不同表面。

如果你要，我下一步可以继续补下面任一方向的专题文档：

- `src/tools` 深度解析
- `src/services` 深度解析
- `src/components` 深度解析
- `src/commands` 深度解析
- `src/services/mcp` 与远程控制专题
