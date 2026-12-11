---
title: "[EN] AutoBNN：基于组合贝叶斯神经网络的时间序列概率预测"
date: "2026-12-11T11:32:07+08:00"
slug: "en-autobnn"
source: "Google AI Blog"
source_url: "http://blog.research.google/2024/03/autobnn-probabilistic-time-series.html"
categories:
  - 人工智能
  - 机器学习
  - 开源工具
tags:
  - AutoBNN
  - 贝叶斯神经网络
  - 时间序列预测
  - 高斯过程
  - Google Research
  - JAX
  - 开源
summary: "Google Research 推出开源包 AutoBNN，用贝叶斯神经网络替代高斯过程，自动发现可解释的时间序列预测模型，提供高质量不确定性估计，并能高效扩展至大规模数据集。"
aigc: true
---
Google Research 推出开源包 AutoBNN，用贝叶斯神经网络替代高斯过程，自动发现可解释的时间序列预测模型，提供高质量不确定性估计，并能高效扩展至大规模数据集。

## 详细分析

时间序列预测是气象、交通、经济等领域的核心问题。传统贝叶斯方法如高斯过程（GP）和结构时间序列模型虽能提供不确定性估计，但依赖专家手动选择模型组件，且计算成本随数据量立方增长，难以扩展。神经网络方法虽可扩展，却缺乏可解释性和可靠的置信区间。AutoBNN 的推出正是为了解决这一矛盾。它基于过去十年关于学习型 GP 核结构的研究，将 GP 替换为贝叶斯神经网络（BNN），同时保留组合核结构——即通过加法、乘法、变化点等算子组合基础核（如线性、周期、Matérn 等）。这种设计既保留了传统概率模型的可解释性，又借助 BNN 实现了对大数据集的近似线性扩展，并更好地利用 GPU/TPU 加速。更重要的是，组合 BNN 可无缝结合传统深度 BNN，形成混合架构，让用户指定顶层结构（如加法、线性、周期、深度），由深度网络学习高维协变量的贡献。这一工作降低了时间序列建模的门槛，使领域专家无需精通 GP 即可构建合理先验，同时为大规模概率预测提供了实用工具。开源实现基于 JAX，有望推动时间序列分析在工业界的更广泛应用。

> *AutoBNN 巧妙地在可解释性与可扩展性之间取得平衡，其组合式设计让贝叶斯方法更易用，或将改变时间序列预测的工程实践。*

> 原文：[Google AI Blog](http://blog.research.google/2024/03/autobnn-probabilistic-time-series.html)