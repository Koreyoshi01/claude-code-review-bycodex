# Claude Code 学习教程

欢迎来到这套面向源码阅读的 Claude Code 学习教程。

这套文档的目标不是只告诉你“有哪些模块”，而是帮助你建立一套完整心智模型：

1. 程序是如何启动的
2. `QueryEngine` 和 `query()` 如何驱动主循环
3. Tool、Permission、Hook、Sandbox 如何共同约束执行
4. `AppState`、transcript、CLAUDE.md、memory 如何共同构成状态层
5. 多代理、Coordinator、team/swarm 如何协作
6. 插件、MCP、Bridge/Remote 如何把系统扩展成更完整的 agent runtime

## 推荐阅读顺序

如果你是第一次系统阅读 Claude Code，建议按这个顺序：

1. [阅读指南](00-reading-guide.md)
2. [背景知识](00-background-knowledge.md)
3. [01 启动链与运行入口](01-startup-and-entry.md)
4. [02 QueryEngine 与核心主循环](02-query-engine-and-core-loop.md)
5. [03 工具体系、执行与权限](03-tool-permission-execution.md)
6. [04 状态、上下文、记忆与会话](04-state-context-memory-session.md)
7. [05 多代理、Coordinator 与 Agent 资产](05-agent-coordinator-and-custom-agents.md)
8. [06 插件、Hooks、MCP 与 Bridge/Remote](06-plugin-hook-mcp-bridge.md)
9. [07 与现有分析的对比](07-reference-comparison.md)

## 这套教程的来源

本教程基于三类材料整理：

- 本地源码仓库 `claude-code-source-code`
- 本地已有分析 `claude-reviews-claude`
- 在线参考文档

教程核心内容以源码校验为准，对比章节只作为补充。

## 当前状态

这份教程已经具备：

- MkDocs 文档站配置
- GitHub Pages 部署工作流
- 自定义域名 `claudecode.study` 的 `CNAME`
- Cloudflare + GitHub Pages 的部署说明

如果你只是想开始读源码，现在就可以从 [阅读指南](00-reading-guide.md) 开始。
