---
title: 大模型、工具、工作流与 Agent 怎么区分
date: 2026-11-23
tags: [AI, Agent, LLM, 工具调用, 工作流]
categories: [AI Agent]
description: 跟一次售后咨询理解大模型、工具调用、固定工作流与 Agent 的职责和控制边界。
layout: doc
---

# 大模型、工具、工作流与 Agent 怎么区分

用户问“订单 A1048 的补发件还有多久送到？如果没出库，能改收货地址吗？”。第一个问题需要查订单，第二个问题取决于出库状态和售后规则。做成系统以后，需要有人决定查什么、怎么使用查到的数据、什么时候可以回答。

## 四个概念分别负责什么

| 概念 | 在售后场景中的职责 |
| --- | --- |
| 大语言模型（LLM） | 从输入识别用户意图，生成自然语言，并可根据工具描述提出带参数的调用请求。 |
| 工具（Tool） | 通过具体接口执行一次操作，例如查询订单状态或检索补发政策。 |
| 工作流（Workflow） | 由程序预先定义步骤和分支，例如先核验身份，再按出库状态走不同的处理路径。 |
| Agent | 运行时根据目标和已有结果决定下一步，执行查单、查政策、追问等动作，直到有足够信息或达到停止条件。 |

一次工具调用通常经过四步。模型提出工具名和参数，应用核对格式及权限，工具服务执行并返回结果，应用把结果提供给模型或流程。以订单查询为例，后端要用已认证的用户身份检查订单归属。订单号只是检索参数。

## 如何决定由谁编排

处理条件和顺序能提前写清时，可以用工作流固定关键步骤，让模型负责识别意图和解释结果。涉及多个未知条件时，可以让 Agent 在有限的只读工具之间选择。例如先查出库状态，再根据结果决定检索改址政策，或者向用户追问新地址所在地区。需要实际修改地址时，由应用确认用户意图并执行业务校验。

普通知识库问答可以直接走 RAG 链路。Agent 也可以把 RAG 当成一个查政策的工具，只在当前任务需要资料时调用。两者可以在同一个应用里按问题组合。

## 面试追问

**调用过一次工具的聊天助手，怎么判断它有没有 Agent 式编排？** 看决策发生在哪里。程序固定查单再回答，是预设流程。运行时能根据已查到的状态选择继续查政策、追问或结束，就具备了这个场景需要的 Agent 式决策。

## 参考资料

- [犬小哈教程 · Agent 与大模型](https://www.quanxiaoha.com/java-interview/agent-vs-llm-difference) · [Workflow、Agent 和 Tools](https://www.quanxiaoha.com/java-interview/workflow-agent-tools-differences)
- [Anthropic · Building effective agents](https://www.anthropic.com/research/building-effective-agents) · [Spring AI · Tool Calling](https://docs.spring.io/spring-ai/reference/api/tools.html)
