# 06. 插件、Hooks、MCP 与 Bridge/Remote

## 这一层的共同点

插件、Hooks、MCP、Bridge 看起来像四个主题，但从架构角度它们有共同点：

- 都不是核心 loop 本身
- 都是围绕核心 loop 提供扩展能力或边界连接能力

## 插件系统：多平面注入

现有参考仓库对插件系统已经有较完整分析。结合源码，我认为最重要的判断是：

插件不是简单命令集，它可以向系统注入：

- commands
- hooks
- agents
- MCP servers
- LSP servers
- skills
- output styles

### `PluginInstallationManager.ts`

这个文件体现了插件系统的产品化：

- marketplace diff
- 后台安装
- AppState installation status 更新
- 安装后自动 refresh
- 更新后设置 `needsRefresh`

所以插件系统不是“启动时扫目录”，而是带后台 reconcile 和 UI 状态反馈的持续扩展机制。

## Hook 系统：运行时治理平面

`utils/hooks.ts` 规模很大，说明 Hook 在 Claude Code 中不是点缀功能。

它能拦截的事件非常多，例如：

- `PreToolUse`
- `PostToolUse`
- `SessionStart`
- `SessionEnd`
- `Setup`
- `Stop`
- `PermissionRequest`
- `InstructionsLoaded`
- `SubagentStart`
- `SubagentStop`
- `TaskCreated`
- `TaskCompleted`
- `UserPromptSubmit`

### Hook 的三种作用

1. 观测
2. 拦截
3. 修改

比如：

- PreToolUse 能影响权限决策
- PermissionRequest hooks 能替代 headless 环境里的交互弹窗
- InstructionsLoaded hooks 能观察 CLAUDE.md/rules 的装载

所以 Hook 更像治理平面，而不是普通 lifecycle callback。

## MCP：统一工具池的外部总线

从 `tools.ts` 和 MCP 相关服务可以看到：

- built-in tools 和 MCP tools 被装配到同一个 tool pool
- 权限规则支持 server 级匹配
- QueryEngine / REPL / AgentTool 都通过 `toolUseContext` 把 MCP 纳入统一上下文

这意味着 MCP 在 Claude Code 里不是旁路能力，而是：

- 动态扩展工具池
- 进入同一权限系统
- 进入同一 prompt/cache 策略
- 进入同一消息与执行回路

## Bridge：把本地 CLI 扩展成远端 worker runtime

`bridgeMain.ts` 明显是完整子系统，而不是几个 HTTP 调用。它负责：

- 环境注册
- session spawn / attach / reconnect
- heartbeat
- token refresh
- poll/backoff
- status display
- worktree spawn mode
- crash recovery pointer
- headless bridge worker

更准确的定义是：

> Bridge 的本质不是“给远端发 prompt”，而是把 Claude Code CLI 进程包装成一个可被远端环境调度、恢复、心跳维持、并带 session 生命周期管理的 worker runtime。

## `RemoteSessionManager`：远端 session 的轻协调层

相对 `bridgeMain.ts`，`remote/RemoteSessionManager.ts` 更像客户端侧 adapter。

它负责：

- 建立 WebSocket
- 接收 SDK messages
- 处理 control requests / permission requests
- 通过 HTTP 发送用户消息
- 返回 permission response
- cancel / reconnect

所以：

- `bridgeMain.ts` 偏 worker/runtime 侧
- `RemoteSessionManager.ts` 偏客户端 session 连接侧

## 它们如何插入主循环

```mermaid
flowchart TD
    A[main.tsx / setup] --> B[插件与 skill/agent/command 装配]
    B --> C[REPL / QueryEngine]
    C --> D[query()]
    D --> E[Tool Pool]
    E --> F[MCP tools]
    D --> G[Permission pipeline]
    G --> H[PermissionRequest / PreToolUse hooks]
    C --> I[CLAUDE.md / memory / InstructionsLoaded hooks]
    J[Bridge / Remote] --> C
    J --> K[远端 session 生命周期]
```

## 相对已有分析的新增点

1. 插件不是“功能模块”，而是多平面运行时注入系统
2. Hook 是治理平面，不只是事件回调
3. MCP 是统一工具池的外部总线
4. Bridge 与 Remote 是两层不同的远端架构：
   - worker/runtime 侧
   - session client/adaptor 侧

## 最终定义

插件、Hooks、MCP、Bridge/Remote 共同构成了 Claude Code 的扩展层：插件扩充静态能力面，Hooks 介入执行治理，MCP 扩张动态工具面，Bridge/Remote 扩展会话运行位置和控制边界。
