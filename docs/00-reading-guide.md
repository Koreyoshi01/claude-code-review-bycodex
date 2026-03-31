# 00. 阅读指南

## 这套教程适合谁

这套教程适合三类读者：

1. 想搞懂 Claude Code 整体架构的人
2. 想研究 agent CLI / coding agent runtime 设计的人
3. 想从源码里学习“产品级 AI agent 是怎么被工程化出来的”的人

如果你只是想快速知道“Claude Code 主要有哪些模块”，看 [首页](index.md) 就够了。  
如果你想真正建立心智模型，建议按本页的顺序读。

## 推荐阅读路线

### 路线 A：先抓大图

适合第一次接触 Claude Code。

1. [00-background-knowledge.md](00-background-knowledge.md)
2. [01-startup-and-entry.md](01-startup-and-entry.md)
3. [02-query-engine-and-core-loop.md](02-query-engine-and-core-loop.md)
4. [03-tool-permission-execution.md](03-tool-permission-execution.md)

读完这 4 篇，你基本就能回答：

- 程序怎么启动
- 模型和工具怎么循环交互
- 工具怎么执行
- 权限为什么这么复杂

### 路线 B：建立完整运行时心智模型

适合想把 Claude Code 看成一套完整 agent runtime 的读者。

1. [00-background-knowledge.md](00-background-knowledge.md)
2. [01-startup-and-entry.md](01-startup-and-entry.md)
3. [02-query-engine-and-core-loop.md](02-query-engine-and-core-loop.md)
4. [03-tool-permission-execution.md](03-tool-permission-execution.md)
5. [04-state-context-memory-session.md](04-state-context-memory-session.md)
6. [05-agent-coordinator-and-custom-agents.md](05-agent-coordinator-and-custom-agents.md)
7. [06-plugin-hook-mcp-bridge.md](06-plugin-hook-mcp-bridge.md)

### 路线 C：最后做交叉验证

当你已经把前面主线看完，再读：

- [07-reference-comparison.md](07-reference-comparison.md)

这时它会更有价值，因为你已经有自己的理解了。

## 怎么配合源码一起读

最推荐的做法不是只看文档，而是“文档 + 源码来回切换”。

### 第一轮

先只读教程，不急着钻源码细节。目标是先知道：

- 有哪些层
- 每层负责什么
- 它们之间怎样连接

### 第二轮

按这一组源码文件回看：

1. `src/entrypoints/cli.tsx`
2. `src/main.tsx`
3. `src/setup.ts`
4. `src/QueryEngine.ts`
5. `src/query.ts`
6. `src/Tool.ts`
7. `src/tools.ts`
8. `src/state/AppStateStore.ts`
9. `src/utils/sessionStorage.ts`
10. `src/bridge/bridgeMain.ts`

### 第三轮

再带着问题去读专题文档。比如：

- “resume 到底怎么做” -> [04-state-context-memory-session.md](04-state-context-memory-session.md)
- “为什么 coordinator 不是全部多代理系统” -> [05-agent-coordinator-and-custom-agents.md](05-agent-coordinator-and-custom-agents.md)
- “MCP 为什么不是旁路系统” -> [06-plugin-hook-mcp-bridge.md](06-plugin-hook-mcp-bridge.md)

## 阅读时最容易卡住的点

### 1. 目录太多

不要先背目录树。先记住六层结构：

1. 启动层
2. 主循环层
3. 工具与权限层
4. 状态与上下文层
5. 多代理层
6. 扩展层

### 2. feature gate 太多

Claude Code 大量使用 `feature('...')` 和 `USER_TYPE === 'ant'`。  
阅读时要始终记住：

- 你看到的源码不等于每次发布都会全部启用
- 当前公开树里有一部分是 gate 后残留引用
- “代码中出现”不代表“当前版本一定可运行”

### 3. 容易把 Tool、Agent、Command 混起来

要强行区分这三件事：

- `Tool`：模型可调用动作
- `Command`：用户触发的 slash command
- `Agent`：一个带系统提示词和工具集合的角色

## 最后一个建议

把 Claude Code 想成：

> 一个以 `query()` 为核心循环、以 `Tool` 为动作抽象、以 `AppState + transcript + CLAUDE.md/memory` 为状态支撑、再被插件、Hooks、MCP、Bridge、多代理能力层层包起来的产品级 agent runtime。

只要先抓住这个总句子，后面的细节都会更容易进入。
