---
title: "Agent Eval 周报"
description: "工业界大模型 Agent 评测的博客、访谈与工程方案，按周整理。"
---

# Agent Eval 周报

跟踪工业界如何评估大模型 Agent：从任务和评分标准，到多轮交互、运行环境、线上监控与失败分析。收集公司技术博客、从业者访谈、公开演讲及可执行的评测方案。

最近检索：**2026-10-12** · 累计 **124 条**资料。每周补充，按原始发布周归档，最新在前。

## 按年查看

- [2026 年周列表 · 124 条资料](/agent-eval/2026)

## 最近收录

- **10-09 · Arize AI · 工程方案** — [用会话审阅界面校准 Agent 自动评分](https://arize.com/blog/alignment-is-a-human-ai-workflow-custom-views/)

  从 Alyx 生产会话中抽取成功、失败与模糊案例，将对话、工具序列、产物和 rubric 放在同一审阅界面。通过人工标签与自动评分的分歧修改裁判或标准，再在会话级仪表盘持续检查；强调保留原始证据，避免摘要遗漏影响判断。 **日期说明：**正文只显示月份，按官方文章 API 的原始发布日期归档。

- **10-08 · LangChain / Snyk · 实践博客** — [Snyk 支持 Agent 的离线回归与线上评价](https://www.langchain.com/blog/how-snyk-turned-an-internal-support-agent-into-a-customer-feature)

  介绍 Snyk Assist 如何把真实问题与参考答案、红队测试纳入离线评测，并在每次 PR 上运行真实 Agent，以仓库中约定的阈值控制发布。生产运行通过定时任务评价问题相关性与回答效果，失败轨迹再转入测试集；文中业务成效为团队报告，未作为独立验证结果。

- **10-06 · OpenAI / Ironclad · 研究博客** — [在合同软件中评估复杂业务流程的执行](https://openai.com/index/advancing-computer-use-with-ironclad/)

  与 Ironclad 从法律、商务和采购工作中选取 11 项研究任务，每项按 8—50 条标准检查配置成果，涵盖审批规则及不同条件下的流程行为。模型在产品环境中执行任务；比较采用不同推理档位，耗时为模拟估计，结果范围限于这组研究任务。

- **10-06 · Arize Phoenix 社区贡献者 · 工程方案** — [用确定性轨迹检查发现工具调用缺陷](https://arize.com/blog/agent-traces-without-llm-judge/)

  介绍 tracelint 如何结合 OpenInference 轨迹、工具 schema 与显式失败规则，检测无效参数和将失败结果用于有副作用操作等问题，并接入 CI。区分可证实缺陷、待人工复查的疑点和证据不足未检查；这些规则不代替任务语义正确性评价。 **日期说明：**正文只显示月份，按官方文章 API 的原始发布日期归档。

- **10-05 · Arize AI · 工程方案** — [用 Harbor 与 Phoenix 复现 Agent 及工具评测](https://arize.com/blog/ai-agent-benchmarking-harbor-arize-phoenix/)

  为每次试验建立独立沙箱，在预置数据的真实 Phoenix 服务上运行 PXI、Claude Code 或 Codex，通过验证器检查数据库状态与任务结果。把任务版本、奖励、执行错误和轨迹关联到实验，并检查即使答对仍可能出现的多余轮次和工具调用。 **日期说明：**正文只显示月份，按官方文章 API 的原始发布日期归档。 收录技术正文，未观看文中提及的 10 月 8 日活动。

- **10-02 · Arize AI · 实验博客** — [多轮购物 Agent 的缓存、成本与延迟比较](https://arize.com/blog/prompt-caching-benchmark/)

  用 Harbor 执行 20 组多轮购物对话，每个模型与服务商组合重复运行五次，再用 Phoenix 记录缓存、延迟和估算成本。缓存复用率高不一定意味着总成本低；模型与服务商同时变化，费用未与账单核对，不能把差异全部归因于缓存。 **日期说明：**正文只显示月份，按官方文章 API 的原始发布日期归档。

## 收录方式

优先采用原作者、公司技术团队或活动主办方发布的资料。正文说明具体评测方法、工程经验或任务设计；单纯模型发布、泛化产品宣传和工具排行榜不作为周报主体。由公司参与的研究，只在有相关官方博客或方案说明时列入，论文介绍继续放在[公司研究](/companies)。

访谈按节目上线日归档，活动整理按文章发布日期归档。未观看视频时，只概括可核实的官方文字内容，并明确材料类型。每条简介用于判断是否值得阅读，不代替原文。

## 长期参考

以下是持续更新或首发早于 2026 年的资料，不混入 2026 年新发布列表。

- [Google Cloud：Agent 轨迹与最终响应评测](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/evaluation-agents) — 持续更新的官方文档。

- [MLflow：运行 Agent 评测](https://mlflow.org/docs/latest/genai/eval-monitor/running-evaluation/agents/) — 持续更新的官方文档。

- [Confident AI：Agent 评测指标](https://www.confident-ai.com/blog/llm-agent-evaluation-complete-guide) — 首发于 2025 年，2026 年更新。

- [Galileo：Agent 评测方法](https://galileo.ai/blog/ai-agent-evaluation) — 首发于 2025 年，2026 年更新。
