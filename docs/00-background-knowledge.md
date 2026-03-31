# 00. 背景知识

## 为什么读 Claude Code 源码前要补这页

Claude Code 不是普通 CLI 工具，也不是单纯的聊天客户端。  
如果没有几个基本概念，读源码时会很容易把不同层级的东西混在一起。

这一页只做一件事：在正式阅读前，先统一几个最关键的背景概念。

## 背景 1：它本质上是一个 agent runtime

最小的 agent loop 可以写成：

1. 把用户消息发给模型
2. 模型返回文本，或者返回 `tool_use`
3. 如果是 `tool_use`，执行工具
4. 把 `tool_result` 再发回模型
5. 重复直到模型结束

Claude Code 的本质仍然是这套循环，只不过它把这套循环工程化成了一个完整产品。

因此你读源码时，应该先问：

- 哪部分是 loop 本身
- 哪部分是在为 loop 提供产品级能力

## 背景 2：Tool、Command、Agent 是三种不同实体

这是最容易混淆的地方。

### Tool

模型可调用动作，例如：

- 读文件
- 写文件
- 运行命令
- 搜索网页
- 启动子代理

### Command

用户主动输入的 slash command，例如：

- `/resume`
- `/compact`
- `/config`

### Agent

一个带有：

- 系统提示词
- 工具集合
- 使用场景

的角色定义。

## 背景 3：会话状态不只一种

Claude Code 至少有三种不同时间尺度的状态：

### 1. 进程内状态

例如：

- 当前 REPL UI 状态
- 当前 tasks
- 当前 permissions mode

这主要落在 `AppState`。

### 2. 会话日志状态

例如：

- transcript
- compact boundary
- file history snapshot

这主要落在 `sessionStorage.ts`。

### 3. 跨会话长期状态

例如：

- CLAUDE.md
- memory 目录
- 用户自定义 agent 文件

这不是一回事。

## 背景 4：公开源码里有 feature gate 和缺失模块

Claude Code 大量使用：

- `feature('...')`
- `MACRO.*`
- `process.env.USER_TYPE === 'ant'`

这意味着你会看到三种情况：

1. 当前公开源码中确实存在的模块
2. 代码里被引用，但发布树中缺失的模块
3. 只有在内部构建或特定 gate 下才启用的模块

所以读源码时要避免一个常见误区：

> 看到某个名字被 import/require 了，就以为当前公开树里一定有完整实现。

## 背景 5：Claude Code 不只是本地终端

如果只看 `query.ts`，你会以为它只是本地 terminal agent。  
但源码显示它至少还有这些扩展面：

- 插件系统
- Hook 系统
- MCP
- Bridge / Remote session
- 多代理 / team / swarm

因此更准确的理解是：

> Claude Code 是“以终端为主界面”的 agent runtime，而不是“只能在终端里工作的单体程序”。

## 背景 6：为什么它的源码会显得特别大

因为它做的不只是“让模型调用几个工具”，还做了这些产品级事情：

- trust / onboarding
- permissions 与 classifier
- transcript / resume
- CLAUDE.md / memory / context assembly
- MCP / plugins / hooks
- bridge / remote control
- 多代理与 team/swarm
- 终端 UI、状态面板、审批流程

所以你看到的大量代码，很多都不是在增加“推理能力”，而是在增加“产品能力”。

## 带着这 6 个句子进入正文

开始正式阅读前，先记住下面 6 句话：

1. Claude Code 的内核仍然是一个 tool-using agent loop。
2. `Tool`、`Command`、`Agent` 是三种不同东西。
3. 状态至少分为 AppState、transcript、CLAUDE.md/memory 三层。
4. 公开源码存在 feature gate 和缺失模块。
5. Claude Code 不只是本地终端程序，还有 bridge/remote/MCP/多代理扩展面。
6. 它的大部分复杂度来自产品化，而不只是模型调用本身。

带着这 6 句话去读后面的章节，会顺很多。
