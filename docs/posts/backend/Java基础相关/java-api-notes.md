---
title: Java 并发与 API 易错细节
date: 2026-11-18
tags: [Java, BigDecimal, HashSet, 并发, 虚拟线程]
categories: [Java基础]
description: 用金额、集合、线程、背压和对象创建场景纠正容易背错的 Java 短结论。
layout: doc
---

# Java 并发与 API 易错细节

复习 Java 时，容易把一句适用于某个实现或版本的话记成通用规则。下面按触发场景整理，遇到类似问题可以先找对应的边界。

## 金额、集合与对象创建

- **金额输入优先保留十进制文本。** 用十进制文本构造 `BigDecimal`，能保留输入所表达的十进制值。用 `double` 直接构造会保留该二进制浮点值的精确十进制表示。手头只有 `double` 时，`BigDecimal.valueOf` 使用它的规范字符串表示，先前的计算误差仍可能存在。数值比较还要留意 `equals` 会比较标度，`compareTo` 按数值比较。
- **`HashSet` 最多接受一个 `null` 元素。** OpenJDK 用 `HashMap` 的键存集合元素，对 `null` 有专门的哈希处理，重复添加该元素会返回 `false`。常见 OpenJDK `HashMap` 的桶数组按二的幂组织，以便用掩码定位桶。容量与集合当前元素数各有含义，详见 [哈希表扩容机制](./数据结构/哈希表/扩容机制)。
- **`new` 表达式的结果是对象引用。** 从语言语义看，创建实例时分配空间、给字段默认值、执行构造相关的初始化，成功后表达式产生引用。Java 语言没有把引用值规定成某种固定格式的内存地址。具体实现见 [对象创建与内存分配](./JVM虚拟机/执行机制/对象创建与内存分配)。

## 线程、同步与上下文

| 概念 | 放进实际场景理解 |
| --- | --- |
| 进程、线程、协程 | 进程提供资源和地址空间隔离。线程是执行单元，同一进程的线程共享一部分资源。协程通常由语言运行时或库调度，调度和切换成本取决于实现。 |
| `ThreadLocal` | 同一个 `ThreadLocal` 在不同线程上各有一个值槽。线程池复用线程，任务结束时应及时清理任务上下文。若不同线程存进同一个可变对象，仍须处理共享。 |
| `synchronized` 与 Monitor | Java 用对象的监视器提供互斥。HotSpot 在需要时可以使用 `ObjectMonitor`，具体加锁路径和对象头布局要看版本与实现。 |
| CAS 与 JMM | CAS 原子地比较和条件更新一个位置。“读库存、判断、扣减”是复合操作，需要完整的同步策略。JMM 定义并发程序允许观察到的结果，例如同一把锁的释放与后续获取之间的 happens-before 关系。 |

**虚拟线程钉住要带 JDK 版本。** 在 JDK 21 中，虚拟线程持有 `synchronized` 监视器时发生阻塞，可能连载体线程一起占住。JDK 24 改进了监视器实现，这类同步导致的钉住大部分被消除。本地方法相关调用仍需关注。JDK 21 上可以看 JFR 中的 `jdk.VirtualThreadPinned` 事件定位长时间钉住。

**背压表达下游还能接收多少。** 例如消费者每次只请求 32 条，处理完再申请下一批。Reactive Streams 的 `request(n)` 表达需求量，上游按需求发送。限速通常直接指定单位时间内允许通过多少请求，两者解决的控制问题各有侧重。

站内可继续读 [ThreadLocal](./并发线程/线程基础/ThreadLocal相关)、[CAS](./并发线程/线程安全/CAS相关) 和 [JMM](./并发线程/线程安全/JMM相关)。

## 参考资料

- [JDK 21 BigDecimal API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/BigDecimal.html)、[HashSet API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashSet.html)、[ThreadLocal API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ThreadLocal.html)
- [Java 语言规范 §15.9：实例创建](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.9)、[第 17 章：线程与锁](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html)
- [Oracle：JDK 21 虚拟线程](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)、[JDK 24 发行说明](https://www.oracle.com/java/technologies/javase/24-relnote-issues.html)、[Reactive Streams 规范](https://www.reactive-streams.org/)
