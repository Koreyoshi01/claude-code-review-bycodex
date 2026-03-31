# 02. QueryEngine 与核心主循环

## 学完这一章你应该知道什么

读完这一章后，你应该能回答：

1. `QueryEngine` 和 `query()` 的分工是什么
2. Claude Code 为什么要坚持 `AsyncGenerator`
3. 为什么它的主循环看起来简单，但产品行为并不简单

## 两层结构，而不是一个“大脑类”

现有参考把 `QueryEngine` 称为“大脑”，方向是对的，但更准确的拆法是：

- `QueryEngine`：会话级 orchestrator
- `query()`：单回合 agent loop

```mermaid
flowchart TD
    A[用户输入 / SDK 输入] --> B[QueryEngine.submitMessage]
    B --> C[processUserInput]
    C --> D[组装 systemPrompt / userContext / systemContext]
    D --> E[query()]
    E --> F{stop_reason}
    F -->|tool_use| G[执行工具]
    G --> H[tool_result / attachments / progress]
    H --> E
    F -->|end_turn| I[result]
    I --> J[会话级累积 usage / transcript / mutableMessages]
```

## `QueryEngine`：会话级状态容器

`src/QueryEngine.ts` 持有跨 turn 的状态：

- `mutableMessages`
- `abortController`
- `permissionDenials`
- `totalUsage`
- `readFileState`

它做的关键事：

1. 包装 `canUseTool` 以记录权限拒绝
2. 调 `fetchSystemPromptParts()`
3. 合成最终 system prompt
4. 调 `processUserInput()`
5. 在进入 query loop 前先把用户消息写入 transcript
6. `for await` 消费 `query()` 并生成统一结果

## 为什么 transcript 预落盘很关键

这是源码里非常重要的产品设计：

- 用户消息在 API 返回前就会 `recordTranscript()`
- 这样即使进程在模型响应前崩掉，session 仍然可 resume

也就是说，这不是实现细节，而是恢复设计的核心。

## `query()`：真正的 turn loop

`src/query.ts` 核心仍然是一个 `while (true)`：

1. 预处理与压缩
2. 调模型
3. 解析流式输出
4. 若有 `tool_use` 则执行工具并继续
5. 否则生成终止结果

现有参考强调“loop 结构被刻意保持简单”，这点和源码一致。但系统总体并不简单，因为 loop 前后包了大量工程逻辑。

## 每次迭代的关键步骤

### A. 压缩流水线

当前源码能看到完整链路：

1. tool result budget
2. `snipCompact`
3. `microcompact`
4. `contextCollapse`
5. `autocompact`

### B. 流式 API 调用

会处理：

- `message_start`
- `message_delta`
- `message_stop`

并同步累计 token usage、stop reason。

### C. assistant 输出分叉

- 纯文本：走 stop hooks 和完成判定
- `tool_use`：进入工具执行阶段

### D. tools + attachments

Claude Code 不是只 append `tool_result`，还会把很多附加消息拼回上下文：

- progress
- queued commands
- memory attachments
- skill discovery attachments
- file change attachments

这使得“递归回模型前的上下文”比极简 demo 丰富很多。

## `StreamingToolExecutor` 的工程意义

`src/services/tools/StreamingToolExecutor.ts` 说明工具层已经具备执行引擎特征：

- 并发安全工具可以并行
- 非并发工具独占
- 结果按原始顺序 yield
- progress 可以即时输出
- 某些 Bash 错误会触发 sibling cancel

这部分是 Claude Code 工程化很强的一环，现有参考提到得不算充分。

## 预算与恢复

公开源码明确有多类边界：

- `maxTurns`
- `maxBudgetUsd`
- structured output retry 上限
- `max_output_tokens` 恢复循环

这说明 Claude Code 不只是“看 stop_reason 决定继续或结束”，而是对常见失败模式做了显式恢复设计。

## 为什么 `AsyncGenerator` 是核心抽象

现有参考把它称为统一通信协议，我完全同意。它让这些事情可以共用一条总线：

- 模型 stream event
- 工具 progress
- assistant/user/system/attachment 消息
- SDK / REPL / stream-json 输出

## 本章相对已有分析的新增点

1. 强调了 transcript 预落盘的恢复价值
2. 强调了 `StreamingToolExecutor` 是重要工程实现
3. 强调了 attachments 体系让回模型前上下文远大于传统 `tool_result`
4. 把 QueryEngine 明确定义为会话级 orchestrator，而不是简单 wrapper

## 本章小结

Claude Code 的核心 loop 可以定义为：

> 一个以 `AsyncGenerator` 为统一消息总线、以 `QueryEngine` 维持会话态、以 `query()` 执行 turn 递归、并在 loop 前后嵌入压缩、恢复、预算、工具并发与 transcript 持久化的生产级 agent runtime。
