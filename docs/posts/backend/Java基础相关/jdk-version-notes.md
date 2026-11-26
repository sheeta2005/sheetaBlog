---
title: JDK 版本差异速查
date: 2026-11-14
tags: [JDK, OpenJDK, HotSpot, 虚拟线程, GC]
categories: [Java基础]
description: 按版本核对泛型、集合、GC、偏向锁、终结机制和虚拟线程的变化。
layout: doc
---

# JDK 版本差异速查

JDK 升级可能改变语言规则、标准库 API、虚拟机实现和默认参数。接口默认方法属于语言层，`CompletableFuture` 属于标准库，偏向锁属于 HotSpot 实现。排查升级问题时可以先判断变化在哪一层。

## 版本与对应变化

| 版本 | 值得记住的变化 |
| --- | --- |
| JDK 5 | Java 引入泛型，编译器可以检查集合元素等类型约束。 |
| JDK 6 | HotSpot 提供偏向锁、自适应自旋和锁粗化等同步优化。JIT 在能证明安全的条件下也可以消除锁操作。 |
| JDK 7 | HotSpot 将驻留字符串移入主 Java 堆。驻留字符串所在位置和每个类的运行时常量池是两个概念。 |
| JDK 8 | 接口支持默认方法，类库引入 `CompletableFuture`。HotSpot 移除永久代，类元数据改用元空间。OpenJDK 的 `HashMap` 在满足条件时会将碰撞较多的桶树化，`ConcurrentHashMap` 的主体实现改用 CAS 和桶级同步等机制，兼容序列化的遗留结构仍可见。 |
| JDK 9 | 引入模块系统和接口私有方法。G1 成为服务器配置下的默认收集器，CMS 被弃用，`Object.finalize()` 被标记为弃用。 |
| JDK 14–15 | JDK 14 移除 CMS。JDK 15 默认关闭偏向锁，并弃用相关参数。 |
| JDK 17 | OpenJDK 为 Windows 的默认 NIO `Selector` 采用基于 wepoll 的实现。这个变化只涉及对应平台的实现。 |
| JDK 18 | 偏向锁相关选项作废，传入这些选项会收到警告，选项会被忽略。JEP 421 将终结机制标记为待移除。 |
| JDK 21 | 虚拟线程正式交付。`Object.finalize()` 仍在 API 中，状态为弃用且待移除。 |
| JDK 24 | 虚拟线程由于 `synchronized` 监视器同步而发生的钉住大部分被消除。涉及本地代码时仍可能发生钉住。 |

## 三个升级时值得查的问题

- **启动参数还能用吗？** 从 JDK 8 升到较新版本时，检查脚本是否仍包含永久代大小、CMS 或偏向锁选项。名称相似的参数可能经历默认关闭、作废和移除几个不同阶段。
- **资源释放交给谁？** `finalize()` 的执行时机无法保证。文件、连接等有明确生命周期的资源应在使用结束时确定性关闭，通常用 `try-with-resources`。
- **集合行为变了还是实现变了？** 桶树化、分段锁和 CAS 解释的是对应版本的实现。判断并发操作的正确性时，先看具体方法的契约，例如复合更新能否交给单个原子 API 完成。

## 参考资料

- [Oracle：Java SE 6 HotSpot 性能白皮书](https://www.oracle.com/java/technologies/javase/6performance.html)、[JDK 7 JVM 变更](https://docs.oracle.com/javase/7/docs/technotes/guides/vm/enhancements-7.html)、[Java SE 8 集合改进](https://docs.oracle.com/javase/8/docs/technotes/guides/collections/changes8.html)
- [OpenJDK：移除永久代](https://openjdk.org/jeps/122)、[G1 成为默认收集器](https://openjdk.org/jeps/248)、[移除 CMS](https://openjdk.org/jeps/363)、[默认禁用偏向锁](https://openjdk.org/jeps/374)
- [OpenJDK：JDK 8 ConcurrentHashMap 源码](https://github.com/openjdk/jdk8u/blob/master/jdk/src/share/classes/java/util/concurrent/ConcurrentHashMap.java)、[Windows wepoll Selector](https://bugs.openjdk.org/browse/JDK-8266369)
- [Oracle：JDK 18 发行说明](https://www.oracle.com/java/technologies/javase/18all-relnotes.html)、[JDK 21 待移除 API](https://docs.oracle.com/en/java/javase/21/docs/api/deprecated-list.html)
- [OpenJDK：虚拟线程](https://openjdk.org/jeps/444)、[虚拟线程与同步钉住](https://openjdk.org/jeps/491)
