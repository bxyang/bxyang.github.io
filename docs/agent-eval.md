---
title: "Agent Eval 周报"
description: "工业界大模型 Agent 评测的博客、访谈与工程方案，按周整理。"
---

# Agent Eval 周报

跟踪工业界如何评估大模型 Agent：从任务和评分标准，到多轮交互、运行环境、线上监控与失败分析。收集公司技术博客、从业者访谈、公开演讲及可执行的评测方案。

最近检索：**2026-12-16** · 累计 **135 条**资料。每周补充，按原始发布周归档，最新在前。

## 按年查看

- [2026 年周列表 · 135 条资料](/agent-eval/2026)

## 最近收录

- **12-11 · Expedia Group / LangChain · 实践博客** — [Expedia 的离线评测、发布门禁与线上监测](https://www.langchain.com/blog/evaluation-of-agentic-products-powered-by-langsmith-at-expedia-group)

  Expedia 团队介绍围绕失效模式构建数据集，并在开发、CI 门禁和线上采样中复用评分器。团队用人工标签校准模型裁判，先运行确定性检查，再将确认的线上失败补入开发集。

- **12-08 · LangChain / Cogent Security · 实践博客** — [安全 Agent 的沙箱回归与生产轨迹分析](https://www.langchain.com/blog/how-cogent-security-is-building-the-first-ai-native-cyber-defense-factory-with-langsmith)

  Cogent 介绍在本地沙箱多次运行 50—60 条查询，以模型裁判同时检查工具轨迹和最终回答；生产会话另按小时评分，线上失败回流测试集。团队利用 LangSmith Engine 分析轨迹寻找现有评分未覆盖的问题；效果为客户案例报告。

- **12-07 · AWS / NMDP · 工程方案** — [评估文档校验 Agent 的工具使用与结果](https://aws.amazon.com/blogs/machine-learning/building-a-scalable-evaluation-framework-for-intelligent-document-processing-with-amazon-bedrock-agentcore/)

  AWS 与 NMDP 介绍两层方案：多 Agent 根据业务规则校验文档提取结果，再用轨迹评分器检查校验 Agent 本身。示例对 10 份模拟 HLA 报告各运行并评分一次；规则检查不等同于临床正确性判断。

- **12-04 · LangChain · 方法博客** — [领域专家如何参与 Agent 评测](https://www.langchain.com/blog/citizen-evaluator-developer)

  讨论领域专家与工程师如何合作：专家定义期望行为并标注运行样本，工程师据此构建评分器和回归数据。文章以金融助手及内部销售 Agent 为例，介绍人工修改和用户后续交互等反馈信号的使用。

- **12-03 · LangChain · 产品方案** — [围绕业务目标分析 Agent 轨迹并生成回归案例](https://www.langchain.com/blog/goal-oriented-agent-improvement-langsmith-engine)

  介绍 LangSmith Engine Goals 如何依据业务目标调查生产轨迹，分析工具调用、用户反馈和执行路径，再建议改进。文章还描述将发现的问题加入回归数据集，并评估修复；这是产品团队介绍的方案。

- **12-02 · LangChain Labs · 实践博客** — [从生产轨迹构建文档 Agent 基准与线上评测](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces)

  团队从文档问答 Agent 的生产轨迹构建任务，保留 128 条问题作为评测集，并用模拟环境减少工具及数据变化带来的影响；每题重复 8 次，结合线上流量评测比较模型。测试集有意增加基础模型较难的问题，结果应按该设置理解。

## 收录方式

优先采用原作者、公司技术团队或活动主办方发布的资料。正文说明具体评测方法、工程经验或任务设计；单纯模型发布、泛化产品宣传和工具排行榜不作为周报主体。由公司参与的研究，只在有相关官方博客或方案说明时列入，论文介绍继续放在[公司研究](/companies)。

访谈按节目上线日归档，活动整理按文章发布日期归档。未观看视频时，只概括可核实的官方文字内容，并明确材料类型。每条简介用于判断是否值得阅读，不代替原文。

## 长期参考

以下是持续更新或首发早于 2026 年的资料，不混入 2026 年新发布列表。

- [Google Cloud：Agent 轨迹与最终响应评测](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/evaluation-agents) — 持续更新的官方文档。

- [MLflow：运行 Agent 评测](https://mlflow.org/docs/latest/genai/eval-monitor/running-evaluation/agents/) — 持续更新的官方文档。

- [Confident AI：Agent 评测指标](https://www.confident-ai.com/blog/llm-agent-evaluation-complete-guide) — 首发于 2025 年，2026 年更新。

- [Galileo：Agent 评测方法](https://galileo.ai/blog/ai-agent-evaluation) — 首发于 2025 年，2026 年更新。
