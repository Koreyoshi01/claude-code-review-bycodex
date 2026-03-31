# 07. 与现有分析的对比总结

## 这一章怎么读

前面的 1 到 6 章已经按学习路径把 Claude Code 的主架构讲完了，这一章只做一件事：

- 把我的讲解和现有参考材料做一次收束式对比

也就是说，对比不是主线，只是最后的校验与总结。

## 先给结论

我对你提供的现有参考材料的判断是：

- 在线站点和本地 `claude-reviews-claude` 基本属于同一套分析脉络。
- 它们对 Claude Code 的核心架构判断总体正确，尤其是 QueryEngine、Tool、Coordinator、Permission 这些核心主题。
- 它们最大的不足不是“分析错了”，而是“还没有覆盖完整产品运行时”。

## 哪些地方高度一致

### 1. QueryEngine / `query()` 是系统核心

这一点完全一致：

- `QueryEngine` 维护会话态
- `query()` 维护 turn loop
- `AsyncGenerator` 是统一消息流协议

### 2. Tool 是统一动作抽象

一致。已有分析把 Tool System 视为“42+ 模块，一个接口”，源码完全支持这个结论。

### 3. Coordinator 是独立模式

一致。`getCoordinatorSystemPrompt()` 也明确把 coordinator 定义为：

- 负责分解、综合、调度
- 不负责直接做所有底层动作

### 4. Permission Pipeline 是多阶段纵深防御

完全一致。已有分析把它拆成 7 步，这和源码逻辑相当吻合。

## 现有分析的明显空白

### 1. 启动链没有被充分展开

已有分析大多从 QueryEngine 开始，但对：

- `entrypoints/cli.tsx`
- `main.tsx`
- `setup.ts`
- `interactiveHelpers.tsx`

这些内容展开不够。

### 2. `AppState` 缺少独立分析

现有分析讲执行链很多，但没把 `AppStateStore.ts` 当作“产品级状态总线”单独拆开。

### 3. transcript/resume 缺少体系化分析

这也是现有分析 README 自己承认的待补主题，但从源码规模看，`sessionStorage.ts` 已足够单独成为一个大专题。

### 4. CLAUDE.md / memory / context assembly 缺少闭环

已有分析会提到 CLAUDE.md 或 context，但没有把：

- `queryContext.ts`
- `claudemd.ts`
- `memdir.ts`
- attachments 阶段的 nested memory 注入

串成一条链。

### 5. Bridge/Remote 的产品化结构没有完全展开

已有分析提到 bridge，但没有清晰区分：

- `bridgeMain.ts`
- `RemoteSessionManager.ts`

分别处在 runtime/worker 侧与客户端会话侧。

## 从“分析报告”到“学习教程”的差别

如果把现有参考和我这份整理放在一起看，差别主要在组织方式：

### 现有参考的强项

- 主题切得很准
- 技术判断基本正确
- 对 QueryEngine、Tool、Permission 等专题讲得比较深入

### 我这份整理新增的价值

- 按学习路径组织，而不是只按专题拆分
- 强调启动链和进入主循环之前的运行时装配
- 把 `AppState`、transcript、CLAUDE.md、memory 这些“支撑层”放进主线
- 把 Bridge/Remote 纳入完整心智模型

## 一个实际差异点：统计数字并不总统一

参考材料里常出现类似：

- 1902 个文件
- 47.7 万行 TypeScript

而源码仓库 README 又出现过不同代码行数字。这说明：

- 文件数统计相对稳定
- 行数统计可能受版本、计数口径、是否包含某些生成/提取文件影响

因此这些数字更适合作为量级感知，不适合作为严格审计值。

## 对现有分析的最终评价

我会这样评价你给的参考材料：

- 作为“Claude Code 核心架构拆解”，它们是高质量的。
- 作为“从零开始的学习教程”，它们还不够完整，因为缺少启动、状态、持久化、上下文装配这些承上启下的层。

所以我这次补写的方向不是推翻它们，而是把它们补成一条更适合学习的主线。

## 最终结论

如果把这次工作压缩成一句话：

> 现有参考材料对 Claude Code 的核心执行架构判断基本正确，而这套文档的主要价值在于把它补成更适合学习和建立心智模型的教程式结构。
