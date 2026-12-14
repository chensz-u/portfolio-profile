# 项目与代码索引

[回到作品集](README.md) · [阅读工程复盘](INTERVIEW_GUIDE.md)

## AI 应用与开发工具

| 项目 | 可以直接检查的内容 |
| --- | --- |
| IssuePilot | [工作流](https://github.com/chensz-u/issuepilot/blob/main/src/issuepilot/investigation_graph.py)负责收集证据、生成假设和暂停审批。[测试用例](https://github.com/chensz-u/issuepilot/blob/main/tests/test_investigation_graph.py)覆盖重启恢复、并发审批和重复提交。 |
| IssuePilot 评测 | [评测程序](https://github.com/chensz-u/issuepilot/blob/main/src/issuepilot/investigation_evaluation.py)使用预置证据。[结果文件](https://github.com/chensz-u/issuepilot/blob/main/docs/evidence/investigation-evaluation.json)记录了 6 个合成案例和 8 项指标，适合检查流程回归，无法估计真实仓库故障的诊断准确率。 |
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
| Campus Resale | [团队仓库中的功能提交](https://github.com/Dlalmlurn/campus-resale/commit/35f875644aa68ba6032a0499b3d26984f380f7eb)包含商品信息、AI 审核提醒和服务测试。个人另做的 Python 发布辅助实验见[模型故障处理](INTERVIEW_GUIDE.md#商品发布辅助)。 |
| AI Research Radar | [采集测试](https://github.com/chensz-u/ai-research-radar/blob/main/backend/tests/test_ingestion_services.py)覆盖三类数据源。[去重测试](https://github.com/chensz-u/ai-research-radar/blob/main/backend/tests/test_dedup_service.py)区分新增、重复和无效条目。[报告接口测试](https://github.com/chensz-u/ai-research-radar/blob/main/backend/tests/test_reports_api.py)核对条目 ID 和来源链接。 |
| Building Energy | [BDG2 数据字典](https://github.com/chensz-u/building-energy-ai-mvp/blob/main/docs/data_dictionary.md)说明时区与字段精度。[固定评测](https://github.com/chensz-u/building-energy-ai-mvp/blob/main/scripts/run_fixture_evaluation.py)和[组合诊断评测](https://github.com/chensz-u/building-energy-ai-mvp/blob/main/scripts/run_diagnosis_evaluation.py)共覆盖 20 个常规问题、3 个边界问题和 2 个三工具诊断案例。 |

## 主动建图与机器人仿真

| 项目 | 可以直接检查的内容 |
| --- | --- |
| ActiveSGM + Qwen | [实验说明](https://github.com/chensz-u/ActiveSGM-Qwen-Planner)对比只记录模型建议与满足条件时采纳建议两种模式。实验范围为 Replica 的 `office0` 场景。 |
| C5 自主探索 | [自主探索测试](https://github.com/chensz-u/Aerial_Autonomy_Challenge/blob/main/src/c5_autonomous_exploration/test/test_autonomous_exploration.cpp)和[规划器接口测试](https://github.com/chensz-u/Aerial_Autonomy_Challenge/blob/main/src/diff_planner/plan_manage/test/c5_planner_bridge_core_test.cpp)位于基于赛事仓库开发的分支。 |

## 开源基础

IssuePilot 使用 [LangGraph](https://github.com/langchain-ai/langgraph) 管理工作流，轨迹设计参考 [mini-SWE-agent](https://github.com/SWE-agent/mini-swe-agent)。日志项目的脱敏设计参考 [Presidio](https://github.com/data-privacy-stack/presidio)。ActiveSGM 和 C5 均在已有研究或比赛代码上扩展，原始方法与上游项目见各仓库说明。
