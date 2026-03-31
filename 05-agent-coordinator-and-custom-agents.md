# 05. 多代理、Coordinator 与自定义 Agent 资产

## 先给结论

Claude Code 的多代理能力可以分成三个层次：

1. 运行时调度层
   - `AgentTool`
   - `SendMessageTool`
   - `TaskStopTool`
   - `spawnMultiAgent`
2. 协议与模式层
   - `coordinatorMode.ts`
   - task notifications
   - team/swarm mailbox
3. 资产定义层
   - built-in agents
   - custom agents
   - plugin agents
   - 用户目录下的 `agents/*.md`

很多讨论会把这三层混在一起，这正是这章最想澄清的地方。

## `coordinatorMode.ts` 的真实角色

现有参考把它描述为“隐藏的多智能体协调器模式”，这个判断基本成立。

它主要做：

- 判断是否处于 coordinator mode
- 生成 coordinator 专属 user context
- 生成 coordinator system prompt
- 约束 coordinator 的工具箱

但它并不是整个多代理系统的全部实现。真正的 worker 启动、team 跟踪、消息路由，大量分散在：

- `tools/AgentTool/`
- `tools/shared/spawnMultiAgent.ts`
- `SendMessageTool`
- `TeamCreateTool`
- `TeamDeleteTool`
- `TaskStopTool`
- `AppState.teamContext`

所以更准确的说法是：

> `coordinatorMode.ts` 定义的是 coordinator 身份与行为协议，不是整个多代理子系统的全部实现。

## Coordinator 模式的核心约束

从 `getCoordinatorSystemPrompt()` 可以清楚看出设计哲学：

- coordinator 负责理解、分解、综合
- workers 负责研究、实现、验证
- worker 看不到 coordinator 的对话历史
- coordinator 不能把“理解工作”偷懒转包给 worker

这和现有参考材料的总结是一致的。

## Agent 相关工具链

### `AgentTool`

负责：

- 启动 subagent
- 选择 agent definition
- 处理 fork / worktree / in-process 等不同模式
- 注册 agent 名称到 `agentNameRegistry`

### `SendMessageTool`

负责：

- 向已有 agent 继续发消息
- 通过 agent ID 或注册名路由
- 与 team/swarm 通信协作

### `TaskStopTool`

负责：

- 中断错误方向的 worker
- 保持 task state 和 UI 一致

### `TeamCreateTool` / `TeamDeleteTool`

负责：

- 创建/销毁 team context
- 建立多成员协作的状态与 UI 展示

## `AppState` 里的多代理痕迹

真正说明多代理规模的不是 `coordinatorMode.ts`，而是 `AppState`：

- `tasks`
- `agentNameRegistry`
- `teamContext`
- `inbox`
- `workerSandboxPermissions`
- `pendingWorkerRequest`

这说明多代理不是“额外加个 spawn 命令”，而是已经深入 UI、权限、任务、消息路由和状态呈现。

## 普通 subagent 与 team/swarm 的区别

### 普通 subagent

- 更像一次性任务
- 有自己的 agentId
- 可通过 `SendMessageTool` 继续

### team/swarm

- 有 `teamContext`
- 有 teammates 注册
- 有 inbox/mailbox
- 有 leader / member 语义
- 有 worker sandbox permission 转发

所以“多代理”内部其实还有两级：

1. 一次性 subagent
2. 持续性 team/swarm

## Agent definition 所在的层

当前源码和运行时会装配多类 agent：

- built-in agents
- custom agents
- plugin agents

这些 agent 定义描述的是：

- 这个 agent 是谁
- 什么时候用
- 它能调用哪些工具
- 它的系统提示词是什么

这和 `Tool` 的职责完全不同。

## 为什么自定义 agent 文件更像 agent 资产

用户自定义的 agent 文件通常具有典型 agent 资产结构：

- frontmatter：`name / description / model / tools`
- 正文：职责、边界、使用方式

它最像：

- built-in `verificationAgent`
- built-in `planAgent`
- built-in `exploreAgent`

而不像：

- BashTool 这种运行动作
- Permission pipeline 这种执行护栏
- Bridge 这种基础设施

因此如果按架构层级归类，它应该归到：

> agent asset / agent definition 层

## 工具实现层与 agent 资产层不是一回事

公开源码里能看到：

- 某些工具只以 feature-gated 方式出现在 `src/tools.ts`
- 当前发布树不一定包含对应实现目录

这意味着要始终区分：

- 工具实现：运行时动作单元
- agent 文件：角色定义资产

## 相对已有分析的新增点

1. 区分 coordinator 协议层与整个多代理实现层
2. 明确 `AppState` 中多代理状态的规模
3. 区分普通 subagent 与 team/swarm
4. 明确自定义 agent 文件属于 agent asset，而不是内核实现

## 最终定义

Claude Code 的多代理系统，本质上是“调度工具 + coordinator 协议 + agent 资产 + team/swarm 状态机”的组合体；自定义 agent 文件属于其中最上层的角色资产定义，不属于内核执行实现层。
