# 01. 启动链与运行入口

## 学完这一章你应该知道什么

读完这一章后，你应该能回答三个问题：

1. Claude Code 真正的入口是哪里
2. 为什么不能只读 `query.ts`
3. 程序在进入 REPL 或 headless query 之前，到底完成了哪些准备

## 主入口并不是只有 `main.tsx`

阅读源码后，更准确的主线是两级入口：

1. 外层 CLI 引导：`src/entrypoints/cli.tsx`
2. 内层主程序：`src/main.tsx`

`entrypoints/cli.tsx` 先做 fast-path 分流：

- `--version`
- `--dump-system-prompt`
- `remote-control|rc|bridge`
- `daemon`
- `ps/logs/attach/kill`
- 某些特殊 headless runner

如果都不命中，才导入 `src/main.tsx`。

## 启动大图

```mermaid
flowchart TD
    A[进程启动] --> B[src/entrypoints/cli.tsx]
    B --> C{fast-path?}
    C -->|bridge/daemon/mcp等| D[对应专用入口]
    C -->|默认| E[src/main.tsx]
    E --> F[src/entrypoints/init.ts]
    E --> G[src/setup.ts]
    G --> H{交互模式?}
    H -->|是| I[showSetupScreens]
    I --> J[launchRepl / renderAndRun]
    H -->|否| K[print / SDK / remote]
    J --> L[src/screens/REPL.tsx]
    L --> M[src/query.ts]
```

## `main.tsx` 的四层职责

### 1. 早期预热

文件顶部就并行启动：

- profiler checkpoint
- MDM 读取
- keychain prefetch

这说明 Claude Code 刻意优化启动延迟，而不是串行 import 一切。

### 2. CLI 参数解析与模式分流

`main.tsx` 用 Commander 暴露了大量运行方式：

- 交互 REPL
- `--print`
- `--bare`
- `--output-format`
- `--input-format`
- `--max-turns`
- `--max-budget-usd`
- remote / assistant / bridge 相关选项

所以 Claude Code 从一开始就是一个 runtime 平台，而不是单一路径 CLI。

### 3. 运行时资源装配

进入具体执行前，`main.tsx` 会装配：

- commands
- tools
- agentDefinitions
- mcpClients
- plugins
- skills
- AppState initialState

QueryEngine 不是自己“发现世界”，而是被上层 runtime 注入一个已经拼装好的世界。

### 4. 进入不同执行入口

最终会分流到：

- 交互式 REPL
- 非交互式 print / SDK
- RemoteSession / Bridge
- MCP entrypoint

## `init.ts` 与 `setup.ts` 的分工

### `src/entrypoints/init.ts`

偏“全局前置条件”：

- `enableConfigs()`
- safe env vars
- graceful shutdown
- OAuth/remote managed settings/policy 预热
- proxy / preconnect

### `src/setup.ts`

偏“当前会话运行环境建立”：

- `setCwd`
- hooks snapshot / file watcher
- `--worktree` / `--tmux`
- UDS inbox
- session memory / plugin hook preload / analytics sink

换句话说：

- `init.ts` 解决“进程可以运行”
- `setup.ts` 解决“当前会话可以工作”

## `showSetupScreens()` 是 trust boundary

`interactiveHelpers.tsx` 中的 `showSetupScreens()` 不是附属 onboarding，而是启动阶段的安全边界控制器。它会处理：

- onboarding
- trust dialog
- GrowthBook 在 trust 之后的重新初始化
- mcp.json server approvals
- CLAUDE.md external includes warning
- custom API key 批准
- bypass permission 模式确认
- auto mode opt-in

这意味着很多能力的前提不是“工具执行时再判断”，而是“启动时先建立工作区信任”。

## 交互式与非交互式分叉

### 交互式

链路：

`main.tsx -> setup() -> showSetupScreens() -> launchRepl() -> renderAndRun()`

特点：

- 有完整 Ink UI
- 有 AppState Provider
- 有实时消息面板和权限弹窗

### 非交互式

链路：

`main.tsx -> setup() -> QueryEngine.ask() / print handler`

特点：

- trust dialog 不出现
- 输出可变成 text/json/stream-json
- 权限更多依赖既定模式与 hooks

### Bridge/Remote

第三条路径：

- `bridgeMain.ts` 处理远端环境和 session worker
- `RemoteSessionManager.ts` 处理远端 session 的 WS/HTTP 协调

## 这一章的推荐源码阅读顺序

推荐顺序：

1. `src/entrypoints/cli.tsx`
2. `src/main.tsx`
3. `src/entrypoints/init.ts`
4. `src/setup.ts`
5. `src/replLauncher.tsx`
6. `src/components/App.tsx`
7. `src/state/AppStateStore.ts`
8. `src/screens/REPL.tsx`
9. `src/query.ts`

## 本章小结

Claude Code 的启动层不是“调用 QueryEngine”这么简单，而是：

> 一个把 Node/Bun 进程、用户工作区、信任模型、插件与技能、会话状态和 UI/Remote 入口装配成“可执行 agent runtime”的总控层。
