# 00. 研究方法与资料来源

## 目标

这次工作的目标不是再写一份总览 README，而是把 Claude Code 拆成几个层级，写成一套更容易学习的教程：

1. 启动与运行时装配层
2. 核心 agent loop 层
3. 工具与权限执行层
4. 状态、上下文、记忆、持久化层
5. 多代理与 agent 资产层
6. 插件、Hook、MCP、Bridge/Remote 扩展层

## 主要资料

### A. 源码

重点阅读了：

- `src/entrypoints/cli.tsx`
- `src/main.tsx`
- `src/setup.ts`
- `src/interactiveHelpers.tsx`
- `src/QueryEngine.ts`
- `src/query.ts`
- `src/Tool.ts`
- `src/tools.ts`
- `src/state/AppStateStore.ts`
- `src/utils/sessionStorage.ts`
- `src/utils/queryContext.ts`
- `src/utils/claudemd.ts`
- `src/memdir/memdir.ts`
- `src/utils/permissions/permissions.ts`
- `src/utils/hooks.ts`
- `src/coordinator/coordinatorMode.ts`
- `src/bridge/bridgeMain.ts`
- `src/remote/RemoteSessionManager.ts`

### B. 现有分析

重点参考：

- `claude-reviews-claude/README.md`
- `claude-reviews-claude/architecture/zh-CN/01-query-engine.md`
- `claude-reviews-claude/architecture/zh-CN/02-tool-system.md`
- `claude-reviews-claude/architecture/zh-CN/03-coordinator.md`
- `claude-reviews-claude/architecture/zh-CN/07-permission-pipeline.md`

### C. 在线参考

在线站点主要用于确认它和本地分析仓库是否为同一脉络的产物。结论是：

- 它的总览结构与本地 `claude-reviews-claude` 高度一致。
- 在线版更像导航入口和公开展示面。
- 本地版提供了更完整的 markdown 专题文章，更适合作为可复用参考。

## 分析方法

### 1. 先区分“公开源码”和“仅 gate 引用”

Claude Code 大量使用 `feature('...')` 和 `process.env.USER_TYPE === 'ant'` 做编译期/运行期裁剪，所以会并存三类模块：

1. 真正存在于当前公开源码树中的模块
2. 在代码里被引用，但已在发布构建中被裁掉的模块
3. 与源码实现无关、属于用户侧或插件侧的配置/资产文件

例如：

- `src/tools.ts` 中出现了 `MonitorTool`
- 但当前发布树中没有 `src/tools/MonitorTool/`
- 与此同时，用户侧存在 `~/.claude/agents/monitor.md`

### 2. 区分“会话级状态”和“回合级状态”

这是理解 Claude Code 的关键：

- `QueryEngine` 是 conversation/session 级别
- `query()` 是单次 turn 级别

### 3. 用“层”而不是“目录”来写教程

Claude Code 的目录很多，但真正好用的理解方式不是按目录树背诵，而是按职责层拆：

- 入口层
- 核心 loop 层
- 工具/权限执行层
- 状态/上下文/持久化层
- 多代理编排层
- 扩展层

## 与现有分析的关系

这套教程与 `claude-reviews-claude` 的关系不是替代，而是“校验 + 扩展”：

- 对其已有结论，能从源码验证的地方就直接验证。
- 对其未覆盖的主题，补出新的专题。
- 对其可能引起误解的点，增加边界说明。

最典型的补充点有四个：

1. 启动链路与 REPL/SDK/Remote 分流
2. `AppState` 作为产品级状态骨架
3. transcript/resume 机制
4. `monitor.md` 这类 agent 资产文件的准确定位

## 一个最重要的学习前提

> Claude Code 的内核不是“多智能体框架”本身，而是一个被产品化包装得非常完整的单回合 agent loop；多代理、插件、Hook、Bridge、MCP、session 持久化，都是围绕这个 loop 生长出来的运行时系统。
