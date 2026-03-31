# 04. 状态模型、上下文装配、记忆系统与会话持久化

## 学完这一章你应该知道什么

读完这一章后，你应该能回答：

1. 为什么 `AppState` 不是简单的 UI store
2. CLAUDE.md、memory、transcript 到底有什么区别
3. resume 为什么在 Claude Code 里可行

## `AppStateStore.ts`：产品级状态骨架

如果只看 `QueryEngine` 和 `query()`，会误以为 Claude Code 状态很轻；但 `AppStateStore.ts` 明确说明它已经是大型终端产品。

### 核心状态簇

- 工具与权限：`toolPermissionContext`、`denialTracking`
- 会话执行：`tasks`、`foregroundedTaskId`、`viewingAgentTaskId`
- 多代理：`agentDefinitions`、`agentNameRegistry`、`teamContext`、`inbox`
- Bridge / Remote / MCP：`mcp.*`、`replBridge*`、`remoteSessionUrl`
- 插件：`plugins.enabled/disabled/errors/installationStatus`
- 文件与 attribution：`fileHistory`、`attribution`
- prompt suggestion / speculation

这说明 `AppState` 的职责不是给 QueryEngine 存几个字段，而是统一承载 UI、任务、权限、扩展、bridge、team/swarm 等产品级状态。

## 上下文装配不是一次性读取，而是一条链

### `fetchSystemPromptParts()`

`src/utils/queryContext.ts` 会先取三块 cache-key 前缀：

- `defaultSystemPrompt`
- `userContext`
- `systemContext`

### `QueryEngine.submitMessage()`

再在此基础上叠加：

- custom system prompt
- append system prompt
- memory mechanics prompt
- coordinator user context

### 附件阶段再做动态注入

`attachments.ts` + `claudemd.ts` 继续按文件路径注入：

- `CLAUDE.md`
- `.claude/CLAUDE.md`
- `.claude/rules/*.md`
- nested memory attachments
- conditional rules

因此 Claude Code 的上下文至少分三层：

1. turn 开始时的稳定前缀
2. prompt 处理阶段的静态增强
3. tool execution 后的动态 attachment 注入

## `claudemd.ts`：项目指令系统

CLAUDE.md 处理远比“向上找一个文件”复杂。源码里实际会处理：

- managed memory
- user memory：`~/.claude/CLAUDE.md`
- project memory：`CLAUDE.md`
- `.claude/CLAUDE.md`
- `.claude/rules/*.md`
- additional directories
- conditional rules with paths
- external include 审批

它在系统中的作用不是普通说明文档，而是系统提示词装配器的一部分。

## `memdir.ts`：持久记忆系统，不等于 CLAUDE.md

`memdir.ts` 明确实现了：

- `MEMORY.md` 入口索引
- typed memory taxonomy
- auto memory / team memory / kairos daily log
- memory 目录存在性保障

所以：

- CLAUDE.md：规则/约束/项目指令
- memdir：未来会话可复用的持久记忆

这两者不能混为一谈。

## `sessionStorage.ts`：会话数据库

这是现有参考材料明显未完整展开的部分。

`sessionStorage.ts` 负责：

- transcript path 管理
- 主会话和 subagent transcript
- remote agent metadata
- append-only 写入队列
- flush
- session metadata 再追加
- load transcript
- resume 列表的 lite/enriched 两阶段读取
- sidechain / team session 过滤

这说明 transcript 已经演化成一个针对恢复和分析优化的日志系统，而不只是聊天记录。

## 为什么 resume 能工作

resume 的关键不是“把历史读出来”，而是：

1. 找到正确 transcript
2. 解析 JSONL
3. 重建 `parentUuid` 链
4. 处理 progress / compaction / sidechain 等特殊情况
5. 恢复 mode、agentSetting、title、PR metadata、file history 等辅助状态

这就是为什么 QueryEngine 中“先写 transcript 再进 query loop”如此重要。

## 三种不同时间尺度的状态

### 1. AppState

- 当前进程内、当前 session 的运行状态

### 2. transcript

- 当前 session 的历史事实
- 适合 resume、审计、事后分析

### 3. CLAUDE.md / memdir

- 跨 session 的长期规则与记忆
- 适合未来会话复用

三者一起，才构成 Claude Code 的完整记忆与状态系统。

## 和已有分析相比，这一章补了什么

现有参考 README 已把这些列为“计划中”主题：

- 会话持久化
- 上下文装配
- CLAUDE.md 解析

本章把它们补成了一个完整层级：

- `AppState` 是产品状态骨架
- `queryContext / claudemd / memdir` 是上下文装配系统
- `sessionStorage / conversationRecovery` 是会话数据库与恢复系统

## 本章小结

Claude Code 的状态层不是一个 store，而是一组按时间尺度分层的状态系统：进程内 `AppState`、会话级 transcript、跨会话的 CLAUDE.md/memdir 记忆资产，共同支撑其可恢复、可延续、可个性化的 agent 行为。
