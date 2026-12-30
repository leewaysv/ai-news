---
title: "Claude Code之父开炮：多Agent未涌现、RAG不如纯文本，好框架都在狂删Harness"
date: "2026-12-30T02:36:06+08:00"
slug: "claude-codeagentragharness"
source: "量子位"
source_url: "https://www.qbitai.com/2026/12/519770.html"
categories:
  - AI工程
  - Agent技术
  - 行业观点
tags:
  - Claude Code
  - 多Agent
  - RAG
  - Agent框架
  - Harness
  - Anthropic
  - 长上下文
  - AI基础设施
summary: "Anthropic的Claude Code负责人Boris Cherny抛出“暴论”：多Agent协作尚未出现真正涌现，RAG效果不如直接塞纯文本，而优秀Agent框架的趋势是大幅删减Harness层。这一观点直指当前AI Agent工程化中的过度设计问题。"
aigc: true
---
Anthropic的Claude Code负责人Boris Cherny抛出“暴论”：多Agent协作尚未出现真正涌现，RAG效果不如直接塞纯文本，而优秀Agent框架的趋势是大幅删减Harness层。这一观点直指当前AI Agent工程化中的过度设计问题。

## 详细分析

Boris Cherny作为Claude Code的核心缔造者，其言论在AI工程社区具有相当的分量。这次他集中开火的三个方向，恰好对应了过去两年Agent赛道最热闹的三条技术路线：多Agent编排、RAG检索增强、以及厚重的Agent框架。先说多Agent。自2024年以来，AutoGen、CrewAI、LangGraph等框架纷纷押注“多Agent协作”叙事，市场上甚至出现了专门做Agent编排层的创业公司。但Cherny的判断是，多Agent的“涌现”能力至今没有在真实生产场景中被可靠复现——多数演示停留在玩具任务，一旦进入复杂工程环境，协调开销和错误传播反而成为负资产。这与业界一些 quietly 的观察吻合：不少团队在试水多Agent后回退到单Agent加工具调用的简单架构。再说RAG。RAG曾是2023年最火的LLM落地范式，向量数据库赛道因此吸金无数。但Cherny认为，随着上下文窗口从4K扩展到200K甚至1M，直接把相关文档塞进上下文的效果往往优于精心设计的检索管线——检索的召回损失、分块策略的调参成本、以及多跳检索的复杂性，在长上下文时代显得性价比存疑。这并非否定RAG在超大规模知识库中的价值，而是指出“默认上RAG”的惯性思维需要被重新审视。最后是Harness。所谓Harness，指包裹在模型外面的提示模板、工具定义、状态管理、重试逻辑等脚手架。Cherny观察到，真正好用的Agent框架都在做减法——Claude Code本身就是一个极简Harness的例证，把复杂度留给模型而非工程层。这一判断对整个Agent基础设施赛道构成挑战：如果模型能力持续吞噬工程脚手架的价值，那么以“编排层”为核心卖点的中间件公司需要重新寻找护城河。当然，Cherny的立场有其自身利益考量——Anthropic既是模型提供方，也是Agent产品方，淡化框架和RAG的价值客观上有利于“模型即产品”的叙事。但抛开立场，他指出的过度工程化问题在行业内确实普遍存在，值得每一位Agent开发者冷静复盘。

> *来自Claude Code之父的“暴论”之所以值得认真对待，不在于每个判断都绝对正确，而在于他站在模型能力前沿，看到了工程层被模型吞噬的速度。Agent赛道的创业者该问的不是“他说得对不对”，而是“如果他对了，我的护城河还剩什么”。*

> 原文：[量子位](https://www.qbitai.com/2026/12/519770.html)