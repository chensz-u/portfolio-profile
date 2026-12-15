# 项目与代码索引

[回到作品集](README.md) · [阅读工程复盘](INTERVIEW_GUIDE.md)

## [IssuePilot V5](https://github.com/chensz-u/issuepilot) · 从失败运行到验证方案

| 要核对的问题 | 实现与证据 |
| --- | --- |
| 如何找到故障发生时的配置？ | [GitHub 读取工具](https://github.com/chensz-u/issuepilot/blob/main/src/issuepilot/investigation_tools.py)按运行编号读取作业和失败步骤，用该次运行的 `head_sha` 定位工作流文件。[测试](https://github.com/chensz-u/issuepilot/blob/main/tests/test_planning.py)覆盖版本定位、工作目录和命令歧义。 |
| 什么时候给出命令？ | [方案生成逻辑](https://github.com/chensz-u/issuepilot/blob/main/src/issuepilot/planning.py)匹配作业、步骤和项目配置。只有能确定唯一受支持的检查时才推荐命令。缺少故障证据时不生成方案。 |
| 如何比较两个版本？ | [回放程序](https://github.com/chensz-u/issuepilot/blob/main/src/issuepilot/replay.py)将 GitHub 响应摘录交给实际读取工具，调查结束后再加载答案。[V4 基线](https://github.com/chensz-u/issuepilot/blob/main/scripts/capture_v4.py)从 Git 历史采集。相同 8 例中，验证动作和目录匹配从 3/8 提高到 8/8，关键证据命中从 8/16 提高到 16/16。[逐例 JSON](https://github.com/chensz-u/issuepilot/blob/main/docs/evidence/replay-comparison.json) |
| 换一个仓库还有用吗？ | 规则定版后，系统从 [thiserror 的三条 Cargo 命令](https://github.com/chensz-u/issuepilot/blob/main/docs/evidence/holdout/inputs/thiserror-nightly.json)中选中实际失败的一条。[追加案例](https://github.com/chensz-u/issuepilot/blob/main/docs/evidence/holdout/comparison.json)、[三次在线调查](https://github.com/chensz-u/issuepilot/blob/main/docs/evidence/live-availability.json)和 [6 例合成回归](https://github.com/chensz-u/issuepilot/blob/main/docs/evidence/investigation-evaluation-v5.json)均单独记录。 |
| 审批被打断怎么办？ | [LangGraph 工作流](https://github.com/chensz-u/issuepilot/blob/main/src/issuepilot/investigation_graph.py)在审批前持久化检查点。[并发与恢复测试](https://github.com/chensz-u/issuepilot/blob/main/tests/test_investigation_graph.py)覆盖重启恢复、冲突决策和重复提交。[接口测试](https://github.com/chensz-u/issuepilot/blob/main/tests/test_investigation_api.py)验证审计包内容与校验值。 |

## 其他 AI 应用与开发工具

| 项目 | 可以直接检查的内容 |
| --- | --- |
| [Code Navi](https://github.com/chensz-u/code-navi) | [团队基线](https://github.com/chensz-u/code-navi/tree/2903252c5bf334b688df63f62ed763c4663623a8)与[个人改动](https://github.com/chensz-u/code-navi/commit/fcb8889dac61b09eab2b6255921aa64f2aebbea7)分别保留。可对照[检索与去重](https://github.com/chensz-u/code-navi/blob/main/src/code_navi/research/academic.py)、[合成题录与查询标注](https://github.com/chensz-u/code-navi/blob/main/examples/academic_search.json)和[评分脚本](https://github.com/chensz-u/code-navi/blob/main/scripts/evaluate_academic_search.py)。[评测报告](https://github.com/chensz-u/code-navi/blob/main/docs/development/academic-search-evaluation.md)列出分语言结果和 72 次单源超时模拟。 |
| 恒脑日志分析智能体 | [调查流程 #39](https://github.com/lizhikeer/hengnao-autonomous-agent/pull/39)、[输出校验 #56](https://github.com/lizhikeer/hengnao-autonomous-agent/pull/56) 和 [盲测复验 #68](https://github.com/lizhikeer/hengnao-autonomous-agent/pull/68) 均已合入团队主分支。 |
| AgentDeck | [人工输入测试](https://github.com/chensz-u/agentdeck/blob/main/src/lib/services/human-input-service.test.ts)检查答复与待处理请求的对应关系。[工作目录测试](https://github.com/chensz-u/agentdeck/blob/main/e2e/worktree-v2.spec.ts)检查差异审阅、清理和中断后的恢复入口。 |
| AgentDeck 验收 | [运行摘要](https://github.com/chensz-u/agentdeck/blob/main/src/components/task-run-summary.tsx)分别显示进程结果、文件改动和人工判断。[浏览器回放](https://github.com/chensz-u/agentdeck/blob/main/e2e/portfolio-evidence.spec.ts)使用临时 Git 仓库和受控适配器，能复现界面与验收记录，无需调用真实模型。 |

## Rust 与系统开发

| 项目 | 可以直接检查的内容 |
| --- | --- |
| AhaCore 内存与调度 | [PR #4](https://github.com/Snowed-night/AhaCore/pull/4) 记录了匿名映射、解除映射与 Stride 调度。该次 QEMU 验证中，按权重归一化后的运行量最大值与最小值之比为 1.043，实验要求小于 1.5。 |
| AhaCore 系统调用 | [PR #1](https://github.com/Snowed-night/AhaCore/pull/1) 实现 `sys_get_time`，处理返回数据跨越用户页边界的情况。 |

## 业务后端与数据分析

| 项目 | 可以直接检查的内容 |
| --- | --- |
| Log AI Assistant | 团队仓库保留了[异常事件构建与单元测试](https://github.com/Dlalmlurn/log-ai-assistant/commit/8064e70f775598c56cfbfd7e2d800096ad4f3c05)和[基线偏差写入与测试](https://github.com/Dlalmlurn/log-ai-assistant/commit/ba13edae5da19b8a1d8eccaf47c7081b8adb6af7)。 |
| [Campus Resale](https://github.com/chensz-u/campus-resale) · 交易 | [订单服务](https://github.com/chensz-u/campus-resale/blob/16eec692bcce2792bb194b322d17e1cd486a7b41/backend/src/main/java/com/campusresale/order/OrderService.java)与[并发测试](https://github.com/chensz-u/campus-resale/blob/16eec692bcce2792bb194b322d17e1cd486a7b41/backend/src/test/java/com/campusresale/order/OrderConcurrencyPostgresTest.java)覆盖竞争下单、回调重放、超时取消、通知失败回滚。[运行方法和判定条件](https://github.com/chensz-u/campus-resale/blob/16eec692bcce2792bb194b322d17e1cd486a7b41/docs/开发指南/订单并发与事务验证.md) |
| Campus Resale · 搜索 | [查询实现](https://github.com/chensz-u/campus-resale/blob/16eec692bcce2792bb194b322d17e1cd486a7b41/backend/src/main/java/com/campusresale/goods/GoodsRepository.java)按相关度排序后分页加载卖家与封面。[对比测试](https://github.com/chensz-u/campus-resale/blob/16eec692bcce2792bb194b322d17e1cd486a7b41/backend/src/test/java/com/campusresale/goods/GoodsSearchPostgresTest.java)同时记录分页总数、服务层耗时和首页标题匹配数。[数据与复现步骤](https://github.com/chensz-u/campus-resale/blob/16eec692bcce2792bb194b322d17e1cd486a7b41/docs/开发指南/商品搜索与性能评测.md) |
| Campus Resale · 卖家发布 | [团队仓库中的功能提交](https://github.com/Dlalmlurn/campus-resale/commit/35f875644aa68ba6032a0499b3d26984f380f7eb)包含商品信息、AI 审核提醒和服务测试。个人另做的 Python 发布辅助实验见[模型故障处理](INTERVIEW_GUIDE.md#商品发布辅助)。 |
| AI Research Radar | [采集测试](https://github.com/chensz-u/ai-research-radar/blob/main/backend/tests/test_ingestion_services.py)覆盖三类数据源。[去重测试](https://github.com/chensz-u/ai-research-radar/blob/main/backend/tests/test_dedup_service.py)区分新增、重复和无效条目。[报告接口测试](https://github.com/chensz-u/ai-research-radar/blob/main/backend/tests/test_reports_api.py)核对条目 ID 和来源链接。 |
| Building Energy | [BDG2 数据字典](https://github.com/chensz-u/building-energy-ai-mvp/blob/main/docs/data_dictionary.md)说明时区与字段精度。[固定评测](https://github.com/chensz-u/building-energy-ai-mvp/blob/main/scripts/run_fixture_evaluation.py)和[组合诊断评测](https://github.com/chensz-u/building-energy-ai-mvp/blob/main/scripts/run_diagnosis_evaluation.py)共覆盖 20 个常规问题、3 个边界问题和 2 个三工具诊断案例。 |

## 主动建图与机器人仿真

| 项目 | 可以直接检查的内容 |
| --- | --- |
| ActiveSGM + Qwen | [实验说明](https://github.com/chensz-u/ActiveSGM-Qwen-Planner)对比只记录模型建议与满足条件时采纳建议两种模式。实验范围为 Replica 的 `office0` 场景。 |
| C5 自主探索 | [自主探索测试](https://github.com/chensz-u/Aerial_Autonomy_Challenge/blob/main/src/c5_autonomous_exploration/test/test_autonomous_exploration.cpp)和[规划器接口测试](https://github.com/chensz-u/Aerial_Autonomy_Challenge/blob/main/src/diff_planner/plan_manage/test/c5_planner_bridge_core_test.cpp)位于基于赛事仓库开发的分支。 |

## 开源基础

IssuePilot 使用 [LangGraph](https://github.com/langchain-ai/langgraph) 管理工作流，轨迹设计参考 [mini-SWE-agent](https://github.com/SWE-agent/mini-swe-agent)。日志项目的脱敏设计参考 [Presidio](https://github.com/data-privacy-stack/presidio)。ActiveSGM 和 C5 均在已有研究或比赛代码上扩展，原始方法与上游项目见各仓库说明。
