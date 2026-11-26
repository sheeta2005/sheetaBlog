---
title: Agent 如何执行任务与调整计划
date: 2026-11-24
tags: [AI, Agent, ReAct, 任务规划]
categories: [AI Agent]
description: 从一次售后查询看懂 Agent 的决策与执行循环，比较 ReAct 和先规划后执行的适用条件。
layout: doc
---

# Agent 如何执行任务与调整计划

用户问“两个订单里，哪个补发件还能改地址？”。处理结果取决于订单状态、配送环节和售后政策。系统可以先查两笔订单，读取结果后再决定要查哪一条政策。工具每次返回的新信息都会影响下一步。

## ReAct 与先规划后执行

| 方式 | 在这道题里怎么跑 | 哪种条件下更合适 |
| --- | --- | --- |
| ReAct 式循环 | 查到第一笔已交运后，决定再查第二笔，随后根据两笔状态选择要核对的规则。 | 当前结果会决定接下来查什么，适合边获得信息边调整。 |
| 先规划后执行 | 先列出查两笔订单、核对适用政策、汇总结论的步骤，两笔独立的只读查询可以并发。 | 初始信息足以拆清依赖关系，适合提前安排多个步骤。 |

ReAct 的主要思路是让模型的判断与实际行动交替进行。应用每步可以记录选择了哪个工具、工具返回了什么，以及为何继续或停止。先规划后执行也可以在前提变化时重做剩余计划。例如查询发现其中一笔订单已取消，之后就无需查询它的配送状态。

## 工具结果如何影响下一步

查单成功、查不到订单和接口超时是三种不同结果。接口超时时，应用可以在预算内对只读查询做有限重试，或告知用户目前无法确认状态。查不到用户有权访问的订单时，应结束该分支或请用户核对订单号。执行时由应用跟踪已完成步骤、剩余时间和调用上限，达到停止条件就返回现有结果和缺失信息。

常规售后查询可以先用固定工作流作为基线。引入 Agent 后，用同一组问题比较完成率、工具调用次数、处理时间，以及遇到超时或缺失数据时的结果。

## 面试追问

**先规划后执行时，计划被工具结果推翻怎么办？** 保留已核实的事实和已完成的步骤，只重新计算后续依赖。对于可能造成业务变更的操作，应先查询执行状态并核对幂等约束，再决定是否重试。

## 参考资料

- [犬小哈教程 · Agent 架构](https://www.quanxiaoha.com/java-interview/agent-architecture-core-components) · [ReAct、Plan-and-Execute 与 Reflection](https://www.quanxiaoha.com/java-interview/react-plan-execute-reflection-difference)
- [Yao 等 · ReAct 原论文](https://arxiv.org/abs/2210.03629) · [Anthropic · Building effective agents](https://www.anthropic.com/research/building-effective-agents)
