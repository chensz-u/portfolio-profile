# 陈盛漳 · AI 应用、后端与 Rust 系统开发

我用 Python 和 TypeScript 开发智能体与开发者工具，用 Java 和 PostgreSQL 实现交易服务，也参与了 Rust 教学内核开发。这里列出我在个人和团队项目中负责的功能、实现代码和评测结果。

[项目与代码索引](PORTFOLIO_EVIDENCE.md) · [工程案例与复盘](INTERVIEW_GUIDE.md)

## 主项目 · [IssuePilot V5](https://github.com/chensz-u/issuepilot) · GitHub Actions 故障调查助手

个人项目 · Python、FastAPI、LangGraph、SQLite、React

给出一次失败的 GitHub Actions 运行，IssuePilot 会读取失败提交当时的工作流，定位出错步骤，列出复验命令、工作目录和证据链接。遇到环境安装失败或多条命令都可能适用时，系统会请人核对。审批后也不会自动执行命令。

我用同一组 **8 个公开 CI 故障**离线对比两个版本，覆盖 Python、TypeScript 和 Rust。V5 在 7 例中选对命令，另 1 例正确提示人工核对运行环境。

| 回放指标 | V4 | V5 |
| --- | ---: | ---: |
| 验证动作和工作目录匹配 | 3/8 | **8/8** |
| 草稿命中关键证据（失败运行、对应版本的工作流） | 8/16 | **16/16** |

[90 秒演示](https://github.com/chensz-u/issuepilot/blob/main/docs/demo/90-second-demo.md) · [Rust 故障回放截图](https://github.com/chensz-u/issuepilot/blob/main/docs/assets/issuepilot-v5.png) · [逐例结果与评分方法](https://github.com/chensz-u/issuepilot/blob/main/docs/evidence/historical-replay.md) · [验证方案生成代码](https://github.com/chensz-u/issuepilot/blob/main/src/issuepilot/planning.py)

## 团队项目中的个人改进

### [Code Navi](https://github.com/chensz-u/code-navi) · 多源论文检索

**Python · BM25 · 倒数排名融合（RRF）**

同一篇论文在不同来源可能有多个标题，同名论文也可能有不同的 DOI。我在 CODE-NAVI-X 团队项目中改进了 OpenAlex、Crossref 和 arXiv 的结果排序与去重。系统结合文本匹配度与各来源的排名，在标识符冲突时保留独立记录。

固定 78 条合成题录，用 24 条中文、英文和中英混合查询离线对比。**Recall@3 从 47.92% 提高到 70.83%**。322 对不同论文中，误合并从 9 对降到 0 对。21 对同一论文中，仍有 1 对未能合并。

[检索实现](https://github.com/chensz-u/code-navi/blob/main/src/code_navi/research/academic.py) · [离线评测与失败案例](https://github.com/chensz-u/code-navi/blob/main/docs/development/academic-search-evaluation.md) · [团队署名](https://github.com/chensz-u/code-navi/blob/main/CONTRIBUTORS.md)

### [Campus Resale](https://github.com/chensz-u/campus-resale) · 二手商品交易与搜索

**Java 21 · Spring Boot · PostgreSQL · React**

我在课程团队中负责卖家发布与内容审核，随后在个人分支上改进下单、支付回调和商品搜索。在 PostgreSQL 集成测试中，32 个买家同时抢购同一件商品，**只有 1 笔订单成功**。同一买家用相同条件重试 32 次，返回同一个占用中的订单号。

在 10 万条合成商品的本地单关键词测试中，将列表与总数合并查询后，服务层 P95 从 311 毫秒降到 203 毫秒。完整后端测试中复测为 211 毫秒。

[订单并发与事务验证](https://github.com/chensz-u/campus-resale/blob/16eec692bcce2792bb194b322d17e1cd486a7b41/docs/开发指南/订单并发与事务验证.md) · [搜索实测与执行计划](https://github.com/chensz-u/campus-resale/blob/16eec692bcce2792bb194b322d17e1cd486a7b41/docs/开发指南/商品搜索与性能评测.md) · [GitHub CI](https://github.com/chensz-u/campus-resale/actions/runs/49542677439)

## 其他代表项目

### [恒脑日志分析智能体](https://github.com/lizhikeer/hengnao-autonomous-agent) · 调查工作流与评测

校企团队项目。我把混合检索接入调查流程，让检索结果影响后续工具选择。针对模型返回的代码块、嵌套 JSON 和缺失字段，我补充了结构化输出校验，并保留首次调查与复验的差异。

已合入的贡献包括 [检索与调查流程 #39](https://github.com/lizhikeer/hengnao-autonomous-agent/pull/39)、[结构化输出修复 #56](https://github.com/lizhikeer/hengnao-autonomous-agent/pull/56) 和 [盲测复验 #68](https://github.com/lizhikeer/hengnao-autonomous-agent/pull/68)。

### [AgentDeck](https://github.com/chensz-u/agentdeck) · 本地 Codex 任务控制台

个人项目，使用 TypeScript、Next.js、SSE 和 Git worktree。

为每个隔离任务记录起始提交，把运行事件、文件差异和人工验收放在同一页。即使进程正常退出，审查者仍能依据预先写下的标准判断结果，记录未通过的原因。任务中断时保留工作区供检查。

[验收截图](https://github.com/chensz-u/agentdeck/blob/main/docs/assets/agentdeck-acceptance-summary.png) · [90 秒演示](https://github.com/chensz-u/agentdeck/blob/main/docs/demo/90-second-demo.md) · [验收逻辑](https://github.com/chensz-u/agentdeck/blob/main/src/lib/services/task-acceptance-service.ts)

### [AhaCore](https://github.com/Snowed-night/AhaCore) · Rust 教学内核

团队项目。我实现了匿名内存映射与解除映射、Stride 调度和跨页写回。调度实验按进程权重归一化运行量，检查不同权重的进程能否获得相应的执行机会。

[内存映射与调度 PR #4](https://github.com/Snowed-night/AhaCore/pull/4) · [跨页写回 PR #1](https://github.com/Snowed-night/AhaCore/pull/1)

## 数据应用

### [AI Research Radar](https://github.com/chensz-u/ai-research-radar) · AI 研究动态看板

把 arXiv 论文、GitHub 项目和 Hugging Face 模型发布整理成统一条目，按 URL 去重，用 FastAPI 提供查询和报告接口。Next.js 看板可以浏览不同类型的条目，Markdown 简报保留原始来源。仓库附带示例数据，首次运行无需模型密钥。

[去重逻辑](https://github.com/chensz-u/ai-research-radar/blob/main/backend/app/services/dedup_service.py) · [报告生成](https://github.com/chensz-u/ai-research-radar/blob/main/backend/app/services/report_service.py) · [报告 API 测试](https://github.com/chensz-u/ai-research-radar/blob/main/backend/tests/test_reports_api.py)

### [Building Energy](https://github.com/chensz-u/building-energy-ai-mvp) · 建筑能耗分析

用 Python 和 PostgreSQL 处理 BDG2 一栋建筑的季度数据。2,184 个电表时点中有 4 个缺少气温，余下 2,180 条用于趋势、异常高值和温度关联分析。接口同时返回计算依据和查询范围，便于复核结果。

[数据处理记录](https://github.com/chensz-u/building-energy-ai-mvp/blob/main/docs/evidence/public-data-closeout-v1.md) · [分析工具](https://github.com/chensz-u/building-energy-ai-mvp/blob/main/app/tools.py) · [离线演示](https://github.com/chensz-u/building-energy-ai-mvp/blob/main/scripts/run_interview_demo.py)

## 其他实践

| 方向 | 项目与个人工作 |
| --- | --- |
| 后端与数据 | [Log AI Assistant](https://github.com/Dlalmlurn/log-ai-assistant) · 在团队项目中实现异常事件构建，记录行为相对基线的偏差。 |
| 主动建图 | [ActiveSGM + Qwen](https://github.com/chensz-u/ActiveSGM-Qwen-Planner) · 在已有规划器的候选视点中做受约束的选择，记录模型建议与最终决策。 |
| 机器人仿真 | [C5 自主探索](https://github.com/chensz-u/Aerial_Autonomy_Challenge/tree/main/src/c5_autonomous_exploration) · 在比赛方提供的仿真环境上集成自主探索模块和 Diff-Planner。 |
