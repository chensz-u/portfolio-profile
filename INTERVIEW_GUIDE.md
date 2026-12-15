# 工程案例与复盘

[回到作品集](README.md) · [查看代码和测试](PORTFOLIO_EVIDENCE.md)

## [IssuePilot V5](https://github.com/chensz-u/issuepilot) 的故障回放与审批恢复

**为什么 Rust 项目会收到一条 Python 测试命令？**

V4 一旦找到支持故障报告的证据，就建议运行 `python -m pytest -q`。原来的 6 个合成案例直接提供证据，检查不出真实仓库采用哪种测试工具。回放 Rust 项目 `syn` 的失败运行时，这个问题就暴露出来了。

我让调查流程多读取一次作业详情，按失败提交查找当时的工作流，再匹配作业和步骤。对照[回放截图](https://github.com/chensz-u/issuepilot/blob/main/docs/assets/issuepilot-v5.png)，V5 给出的 `cargo test --all-features --release --tests` 保留了功能开关、构建模式和测试范围。

**什么时候应该停下来让人核对？**

AgentDeck 的测试和构建已经通过，失败的是浏览器依赖安装。直接重跑单元测试无法验证安装环境。V5 标出失败步骤，提示核对运行环境，留空命令。这个案例也解释了为什么 8 次验证动作匹配里只有 7 条命令。

**怎样避免用修复结果提示系统？**

我把故障发生时的 GitHub 响应摘录与后续提交、通过记录和评分答案分开保存。两个版本收到同样的报告，先通过读取工具生成草稿和方案，再用同一套规则计分。每例多读取一次作业详情，关键证据命中从 8/16 提高到 16/16。这个结果衡量的是验证方案与证据引用，不能推算线上根因诊断准确率。

[历史故障与评分口径](https://github.com/chensz-u/issuepilot/blob/main/docs/evidence/historical-replay.md) · [回放与审批测试](https://github.com/chensz-u/issuepilot/blob/main/tests/test_replay.py)

**服务重启后，谁能继续审批？**

一次调查可能已经收集完证据，正在等待用户决定。LangGraph 把工作流状态写入 SQLite 检查点，事件记录保留工具调用轨迹。服务重新启动后，可以从暂停点继续处理。

如果两个请求同时批准和驳回同一份结果，只有持有当前决策租约的请求能推进流程。重复提交相同的终态决定会得到原有结果。没有支持证据或工具报错时，系统拒绝批准。批准只更新调查状态，系统不会执行建议中的命令或向 GitHub 发评论。

[查看重启恢复、并发决策与幂等测试](https://github.com/chensz-u/issuepilot/blob/main/tests/test_investigation_graph.py)

## Code Navi 的跨来源论文去重

**两篇论文标题完全相同，为什么还要保留两条？**

仅凭标题合并，可能把两篇不同的论文算成一篇。我先比较 DOI 和 arXiv 标识符，保留来源信息。标识符冲突时分开处理。缺少标识符时，再看标题、作者、年份能否相互印证。排序同时考虑文本与查询的匹配程度，以及不同来源给出的名次。

这条规则也会漏掉重复记录。在 `document-tables` 样例中，OpenAlex 和 arXiv 各返回一条同名记录，但前者缺少作者、年份和标识符。系统保留了两条。这是评测中 21 对同论文记录里唯一漏合并的一对。

**某个来源超时，结果还能用吗？**

对 24 条查询分别模拟三个来源中的一个超时，72 次中有 70 次在前三名找到相关论文。两次未命中都发生在新用户推荐主题。OpenAlex 超时后，arXiv 没有候选，Crossref 的相关论文也缺少摘要，标题没有命中查询词。这里测试的是固定候选上的降级行为，无法据此推断真实服务的可用率。

[样例与标注](https://github.com/chensz-u/code-navi/blob/main/examples/academic_search.json) · [各语言和超时结果](https://github.com/chensz-u/code-navi/blob/main/docs/development/academic-search-evaluation.md) · [评分测试](https://github.com/chensz-u/code-navi/blob/main/tests/test_academic_search_metrics.py)

## Campus Resale 的交易一致性与搜索开销

**32 个买家抢一件商品，和同一个买家重试 32 次，结果应该一样吗？**

前一种场景只能有一笔订单成功。后一种场景应该返回同一个订单号，前提是商品仍被该订单占用，买家、议价约定和面交信息都相同。取消后释放占用，买家就能重新购买。我用 PostgreSQL 行锁和部分唯一索引约束商品占用，在独立事务里并发调用服务，检查订单、商品状态与通知记录。

支付时先锁订单，再锁支付单。16 次模拟支付与 16 次独立回调竞争时，测试确认只产生一条托管流水。测试还分别触发两种写入失败。创建订单时通知写入失败，商品会恢复在售。支付时订单状态记录违反外键约束，支付单和流水也会一起回滚。

**列表查询变慢了，为什么搜索服务反而更快？**

旧版为总数和当页商品分别过滤一次。新版用 `COUNT(*) OVER ()` 随结果返回总数，分页后才加载首图等信息。一次执行计划里，列表语句耗时从 78 毫秒升到 92 毫秒，但它已经完成了原先单独执行的计数。页码越界时没有结果行，服务才在同一事务里补查总数。

在 10 万件合成商品上搜索 `MapleDock`，共匹配 1 万件。预热 3 次、串行测量 20 次，服务层 P95 从 311 毫秒降至 203 毫秒。首页 20 件商品中，标题完全匹配数从 2 件增加到 20 件。该结果只适用于这组数据和查询，未测 HTTP 并发吞吐量。

[交易验证](https://github.com/chensz-u/campus-resale/blob/16eec692bcce2792bb194b322d17e1cd486a7b41/docs/开发指南/订单并发与事务验证.md) · [搜索对照与复现方法](https://github.com/chensz-u/campus-resale/blob/16eec692bcce2792bb194b322d17e1cd486a7b41/docs/开发指南/商品搜索与性能评测.md)

## 恒脑日志分析智能体的输出校验

**模型没有给出能直接使用的结论，应该重试吗？**

我把处理过程分成两步。先提取结构化结果，区分代码块、嵌套对象、缺少字段和无法解析的输出，再核对结论引用的证据。格式异常可以单独复验。缺少必要证据时保留人工复核，避免把一次格式正常的回答当成可信结论。

复验时分别记录首次结果和补跑结果。这样可以看清哪些改进来自程序处理，哪些需要再次调用模型。

[结构化输出修复](https://github.com/lizhikeer/hengnao-autonomous-agent/pull/56) · [复验记录](https://github.com/lizhikeer/hengnao-autonomous-agent/pull/68)

## AgentDeck 的任务中断与验收

**进程正常退出，为什么还要单独验收？**

退出码只能说明进程怎样结束。任务是否达标，还要根据创建任务时写下的要求逐项核对。运行摘要把进程结果、变更文件和人工判断分别保存。在这张[受控演示截图](https://github.com/chensz-u/agentdeck/blob/main/docs/assets/agentdeck-acceptance-summary.png)中，进程正常退出，人工验收通过，任务仍处于待审查状态。后续合并由使用者决定。

**任务执行到一半断开，磁盘上的修改怎么办？**

隔离任务记录工作目录、分支和起始提交。即使运行进程已经退出，仍可检查磁盘上的改动。需要用户答复的请求依赖发起它的实时连接。连接丢失时，程序记录失败，保留工作目录供检查。清理操作会拒绝带有未提交修改的目录。

[查看隔离任务的浏览器测试](https://github.com/chensz-u/agentdeck/blob/main/e2e/worktree-v2.spec.ts)

## AhaCore 的调度实验

**不同进程的权重不同，怎样判断调度是否符合预期？**

在 Stride 调度中，权重大的进程每次运行后增加的步长较小，因此能更频繁地被选中。直接比较运行次数会把预期的权重差异也算进去。实验先把每个进程的运行量除以权重，再比较归一化后的最大值与最小值。

[PR #4 的实验记录](https://github.com/Snowed-night/AhaCore/pull/4)列出了当次 QEMU 环境和结果。这个比值衡量给定负载下的份额分配，吞吐量与响应时间需要另行测量。

## 其他项目中的实现取舍

### 日志任务的跨进程互斥

在 Log AI Assistant 的个人扩展中，原先的进程内锁无法阻止两个调度进程处理同一任务。我用两个子进程复现竞争，再分别用 Windows 字节锁和 POSIX 文件锁协调访问。检查项包括首次竞争、异常退出后的释放和同一任务再次执行时的处理。

### 商品发布辅助

在 Campus Resale 团队项目之外，我用 Python 和 FastAPI 做了发布辅助实验。模型返回的建议先通过 Pydantic 校验，再和规则结果合并。规则判为高风险时，模型不能调低风险等级。超时、缺少配置或返回结构不合格时，系统使用规则结果，并向前端返回稳定的原因码。40 条固定样例用于回放这些分支。

### 研究简报的重复条目与时间范围

[AI Research Radar](https://github.com/chensz-u/ai-research-radar) 定时采集多个来源，同一个 URL 可能在几次采集中反复出现。写入前先查 URL，并分别统计新增、重复和无效条目。这个办法适合重复采集同一网址，无法识别用不同网址发布的同一篇论文。

[报告服务](https://github.com/chensz-u/ai-research-radar/blob/main/backend/app/services/report_service.py)会复用同类型、同起止日期的已有报告。指定日期范围没有记录时，会选取最近的条目。因此读者需要核对原始时间，特别是在使用简报统计当日新增数量时。

### 能耗数据的时间与精度

[Building Energy](https://github.com/chensz-u/building-energy-ai-mvp) 的电表记录以纽约当地时间划分季度。直接追加 `Z` 会改变查询窗口。我先按 `America/New_York` 解释时间，再转为 UTC。第一季度的记录由此跨到 UTC 的 4 月 1 日，日聚合共有 92 个日期。

2,184 个电表时点中，2,180 个匹配到气温。我把数据库字段精度调整为四位小数，核对这批记录在 CSV 和数据库中的用电量合计。两条路径都得到 461.5294 kWh。[数据处理记录](https://github.com/chensz-u/building-energy-ai-mvp/blob/main/docs/evidence/public-data-closeout-v1.md)还列出了 75 条超过统计阈值的读数。样本里没有设备故障标签，不能据此计算故障识别准确率。
