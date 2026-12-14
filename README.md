# 陈盛漳 · AI 应用开发与 Rust 系统研发

我用 Python 和 TypeScript 开发故障排查助手、日志分析智能体和 Codex 任务控制台，也用 Rust 参与 RISC-V 教学内核开发。下面列出了我负责的功能、对应代码和验证方法。

[项目与代码索引](PORTFOLIO_EVIDENCE.md) · [工程案例与复盘](INTERVIEW_GUIDE.md)

## 代表项目

### [IssuePilot](https://github.com/chensz-u/issuepilot) · GitHub 故障排查助手

个人项目，使用 Python、FastAPI、LangGraph 和 SQLite。

输入故障描述后，工作流从仓库文档、Issue、失败的 Actions 运行、近期提交和源码中收集证据。每条建议都能回到对应来源。证据不足或工具报错时，系统阻止批准。服务重启后，待审批任务可以从检查点继续。

[界面截图](https://github.com/chensz-u/issuepilot/blob/main/docs/assets/issuepilot-v4.png) · [调查流程](https://github.com/chensz-u/issuepilot/blob/main/src/issuepilot/investigation_graph.py) · [恢复与并发审批测试](https://github.com/chensz-u/issuepilot/blob/main/tests/test_investigation_graph.py) · [6 个合成案例的评测结果](https://github.com/chensz-u/issuepilot/blob/main/docs/evidence/investigation-evaluation.json)

### [恒脑日志分析智能体](https://github.com/lizhikeer/hengnao-autonomous-agent) · 调查工作流与评测

校企团队项目。我把混合检索接入调查流程，让检索结果影响后续工具选择。针对模型返回的代码块、嵌套 JSON 和缺失字段，我补充了结构化输出校验，并保留首次调查与复验的差异。

已合入的贡献包括 [检索与调查流程 #39](https://github.com/lizhikeer/hengnao-autonomous-agent/pull/39)、[结构化输出修复 #56](https://github.com/lizhikeer/hengnao-autonomous-agent/pull/56) 和 [盲测复验 #68](https://github.com/lizhikeer/hengnao-autonomous-agent/pull/68)。

### [AgentDeck](https://github.com/chensz-u/agentdeck) · 本地 Codex 任务控制台

个人项目，使用 TypeScript、Next.js、SSE 和 Git worktree。

每个隔离任务都有独立工作目录和起始提交。用户可以查看运行事件、回答问题，再按起始提交检查差异。任务中断时保留现场，清理前检查未提交的修改。

[工作目录管理](https://github.com/chensz-u/agentdeck/blob/main/src/lib/services/worktree-service.ts) · [从创建到清理的浏览器测试](https://github.com/chensz-u/agentdeck/blob/main/e2e/worktree-v2.spec.ts)

### [AhaCore](https://github.com/Snowed-night/AhaCore) · Rust 教学内核

团队项目。我实现了匿名内存映射与解除映射、Stride 调度和跨页写回。调度实验按进程权重归一化运行量，检查不同权重的进程能否获得相应的执行机会。

[内存映射与调度 PR #4](https://github.com/Snowed-night/AhaCore/pull/4) · [跨页写回 PR #1](https://github.com/Snowed-night/AhaCore/pull/1)

## 其他实践

| 方向 | 项目与个人工作 |
| --- | --- |
| 后端与数据 | [Log AI Assistant](https://github.com/Dlalmlurn/log-ai-assistant) · 在团队项目中实现异常事件构建，记录行为相对基线的偏差。 |
| 商品发布 | [Campus Resale](https://github.com/Dlalmlurn/campus-resale) · 参与卖家发布、审核状态管理和 AI 辅助提醒。 |
| 工具调用 | [Building Energy](https://github.com/chensz-u/building-energy-ai-mvp) · 用 PostgreSQL 查询和三个分析工具回答能耗问题，返回计算依据。 |
| 主动建图 | [ActiveSGM + Qwen](https://github.com/chensz-u/ActiveSGM-Qwen-Planner) · 在已有规划器的候选视点中做受约束的选择，记录模型建议与最终决策。 |
| 机器人仿真 | [C5 自主探索](https://github.com/chensz-u/Aerial_Autonomy_Challenge/tree/main/src/c5_autonomous_exploration) · 在比赛方提供的仿真环境上集成自主探索模块和 Diff-Planner。 |
