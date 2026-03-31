# Claude Code 学习教程（Codex 版）

本目录基于三类材料整理：

- 源码：`claude-code-source-code`
- 本地分析：`claude-reviews-claude`
- 在线参考：`https://plain-sun-1ffe.hunshcn429.workers.dev/`

这套文档按“学习教程”的思路来写，而不是单纯的技术分析报告。主线目标是帮助你从零建立 Claude Code 的整体心智模型，再在最后一章和已有分析做对比。

这份教程做了三件事：

1. 用源码重新验证主架构链路。
2. 对照已有分析，标出一致点与空白。
3. 补上已有材料覆盖较弱的主题：启动链、状态模型、会话持久化、Bridge/Remote、上下文装配，以及 agent 资产层。

## 这套教程适合怎么读

如果你是第一次系统理解 Claude Code，建议先把它想成一个六层系统：

1. 启动层：程序怎么起来
2. 主循环层：模型和工具怎么一轮轮交互
3. 工具与权限层：动作怎么被执行和约束
4. 状态与上下文层：历史、记忆、CLAUDE.md 怎么进入系统
5. 多代理层：子代理、coordinator、team/swarm 怎么协作
6. 扩展层：插件、Hooks、MCP、Bridge/Remote 怎么接进来

如果你想先进入学习状态，再开始读主线，建议先看：

1. [00-reading-guide.md](00-reading-guide.md)
2. [00-background-knowledge.md](00-background-knowledge.md)
3. [01-startup-and-entry.md](01-startup-and-entry.md)

## 快速结论

- Claude Code 的主线仍然是：`main.tsx` 装配运行时，`QueryEngine` 管会话态，`query()` 驱动单回合 loop，`Tool`/`tools.ts` 提供统一动作接口，权限系统与 Hook/沙箱构成执行护栏。
- `claude-reviews-claude` 对 `QueryEngine / Tool System / Coordinator / Plugin / Hook / Bash / Permission` 七大主题的判断整体准确。
- 它的主要空白是：启动过程、`AppState`、transcript/resume、CLAUDE.md 与 memory/context 装配、Bridge/Remote。
- 这套教程的主要价值，是把这些主题串成一条更适合学习的主线。

## 文档索引

- [00-reading-guide.md](00-reading-guide.md)
- [00-background-knowledge.md](00-background-knowledge.md)
- [00-method-and-sources.md](00-method-and-sources.md)
- [01-startup-and-entry.md](01-startup-and-entry.md)
- [02-query-engine-and-core-loop.md](02-query-engine-and-core-loop.md)
- [03-tool-permission-execution.md](03-tool-permission-execution.md)
- [04-state-context-memory-session.md](04-state-context-memory-session.md)
- [05-agent-coordinator-and-custom-agents.md](05-agent-coordinator-and-custom-agents.md)
- [06-plugin-hook-mcp-bridge.md](06-plugin-hook-mcp-bridge.md)
- [07-reference-comparison.md](07-reference-comparison.md)

## 当前源码树的关键统计

基于当前 `src/` 目录直接统计：

- 总源码文件数：`1902`
- `utils/`：`564`
- `components/`：`389`
- `commands/`：`207`
- `tools/`：`184`
- `services/`：`130`
- `hooks/`：`104`
- `bridge/`：`31`

## 推荐阅读顺序

1. `00-reading-guide.md`
2. `00-background-knowledge.md`
3. `01-startup-and-entry.md`
4. `02-query-engine-and-core-loop.md`
5. `03-tool-permission-execution.md`
6. `04-state-context-memory-session.md`
7. `05-agent-coordinator-and-custom-agents.md`
8. `06-plugin-hook-mcp-bridge.md`
9. `07-reference-comparison.md`
