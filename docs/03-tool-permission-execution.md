# 03. 工具体系、执行管线与权限系统

## 学完这一章你应该知道什么

读完这一章后，你应该能回答：

1. Claude Code 为什么需要一个这么大的 `Tool` 接口
2. 工具“可见性”和工具“执行”为什么要拆成两层
3. 权限系统为什么不是一个简单弹窗

## 总体判断

Claude Code 里，`tools / permissions / tool execution` 不是一块单体逻辑，而是至少 4 层：

1. 工具定义与工具池装配：决定模型能看到什么工具
2. 工具执行编排：决定多个 `tool_use` 怎么并发/串行跑
3. 权限判定与权限 UI：决定能不能跑、谁来批
4. Hook/沙箱/分类器：决定“即使 ask 了之后，还要怎么治理”

现有参考对方向判断是对的，但源码还能进一步看出它们之间的分层非常清晰。

## `Tool.ts`：统一运行契约

`Tool` 类型不只是“call 一个函数”，而是把这些能力捆在一起：

- identity：`name`、`aliases`
- schema：`inputSchema`、`outputSchema`
- execution：`call()`
- permission：`validateInput()`、`checkPermissions()`
- behavior：`isReadOnly()`、`isDestructive()`、`isConcurrencySafe()`
- UI：tool use / progress / result 的渲染
- classifier：`toAutoClassifierInput()`
- search/defer：`searchHint`、`shouldDefer`、`alwaysLoad`

### `ToolUseContext` 是工具运行总线

这一点非常关键。`ToolUseContext` 里同时放了：

- tools / commands / MCP clients
- AppState getter/setter
- permission 相关状态
- message history
- readFileState
- task 注册入口
- UI 回调

所以工具系统不是“函数库”，而是围绕 `ToolUseContext` 这个上下文总线运转的运行时协议层。

## `buildTool()`：保守默认值

`buildTool()` 为很多高风险属性设置了保守默认值：

- `isConcurrencySafe -> false`
- `isReadOnly -> false`
- `isDestructive -> false`

这不是单纯减少样板代码，而是 fail-closed 风格：如果作者没声明，系统默认你不安全。

## `tools.ts`：工具池装配器

### 第一层：基础工具全集

`getAllBaseTools()` 汇总内建工具：

- 文件工具
- 执行工具
- Agent/Task/Team 工具
- Web/MCP/LSP 工具
- Plan/Worktree/Skill 工具
- 各类 feature-gated 工具

### 第二层：按模式过滤

`getTools(permissionContext)` 会考虑：

- simple mode
- REPL mode
- coordinator mode
- deny rules
- `isEnabled()`

### 第三层：合并 MCP 工具

`assembleToolPool()` 再把 built-in tools 和 MCP tools 合并，并保持 built-in 前缀稳定。

这和已有分析对“prompt cache 稳定性”的判断是一致的，源码注释也明确支持这一点。

## 工具执行：`runTools()` + `StreamingToolExecutor`

### `runTools()`

`toolOrchestration.ts` 负责按 `isConcurrencySafe()` 切批次：

- 并发安全工具可并行
- 写工具或不安全工具串行

### `StreamingToolExecutor`

`StreamingToolExecutor.ts` 进一步做了：

- 并发安全工具并行
- 非并发工具独占
- progress 即时 yield
- 结果按原始顺序返回
- 某些 Bash 错误触发 sibling cancel

这说明 Claude Code 的工具层已经是一个 execution engine，而不是简单的 tool dispatcher。

## 权限主链：`permissions.ts`

现有参考把它概括为七步流水线，这个总结和源码基本一致。

更具体地说，`hasPermissionsToUseTool()` 会汇总：

- 规则来源
- 工具自身 `checkPermissions()`
- 模式变换
- classifier
- headless hook fallback

### 规则来源

源码里能看到多来源规则：

- `userSettings`
- `projectSettings`
- `localSettings`
- `policySettings`
- `flagSettings`
- `cliArg`
- `command`
- `session`

### Agent 也在权限系统里

这点很重要。`filterDeniedAgents()` 说明 agent 也能被权限规则直接约束，语法就是 `Agent(agentType)`。

所以权限系统不只管 Bash/Read/Edit，也管“能不能 spawn 某类 agent”。

## 权限不是 UI 先行，而是逻辑先行

### 核心判断层

在 `utils/permissions/permissions.ts`：

- 先得出 `allow / ask / deny`
- 再附带 decision reason

### 交互编排层

在 `useCanUseTool.tsx`：

- 如果已 `allow`，直接放行
- 如果 `ask`，按场景分三条路径：
  - coordinator worker
  - swarm worker
  - main interactive

### UI 层

`components/permissions/` 中的各种组件只是最终人工裁决器，而不是权限核心逻辑本身。

这是一个很重要的设计点：

> 权限 UI 并不决定规则；权限 UI 只是最后的人类介面。

## swarm / coordinator / interactive 的权限分流

从源码看，权限请求不是统一弹窗，而是按角色分流：

- coordinator worker：尽量先走 hooks/classifier，减少打断用户
- swarm worker：转发给 leader 批准
- main interactive：弹本地对话框，同时还能 race 远端 bridge / channel 回复

这说明权限系统已经和多代理系统深度耦合。

## Hook 与权限的关系

Hook 不是旁路系统，而是权限链上的主动参与者。

尤其在 headless/async agent 场景：

- 无法弹交互式权限对话框
- 先跑 `PermissionRequest` hooks
- 若 hooks 不给决策，再自动拒绝

因此 Claude Code 实际上把权限抽象成了一个治理平面，而不是单纯的前端交互。

## 沙箱的地位

沙箱不是权限系统的替代品，而是下层补充：

1. 上层规则、工具内容检查、classifier 先尽量阻止危险动作
2. 下层 OS sandbox 再控制最终 blast radius

## 和已有分析相比，这一章补了什么

1. 强调 `ToolUseContext` 是运行时总线
2. 强调工具执行层已经具备 execution engine 特征
3. 强调 agent 也被纳入权限规则系统
4. 强调权限分流已经与 swarm/coordinator/bridge 深度耦合

## 本章小结

Claude Code 的工具执行层，是一个把“模型想做什么”转换为“系统允许什么、如何安全执行、怎样向 UI/SDK 回报结果”的统一动作编排层。
