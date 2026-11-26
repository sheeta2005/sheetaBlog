---
title: 后端缩写与术语速查
date: 2026-11-26
tags: [后端, 术语, Java, 网络, 数据库]
categories: [后端基础]
description: 按 Java、操作系统、网络和存储整理常见缩写，区分 TLS 与 TTL、AQS 与 CLH 等术语。
layout: doc
---

# 后端缩写与术语速查

有些缩写念起来相近，放回日志、配置或源码的上下文，就容易辨认。这里记全称，也记实际在哪类问题里会碰到它。

## Java 与并发

| 术语 | 全称或译名 | 怎么理解 |
| --- | --- | --- |
| API | Application Programming Interface，应用程序编程接口 | 调用方可以使用的操作与约定，例如库的方法或服务的 HTTP 接口。 |
| SPI | Service Provider Interface，服务提供者接口 | 框架声明扩展契约，服务提供者实现它。Java 的 `ServiceLoader` 可发现并加载提供者。 |
| AOP | Aspect-Oriented Programming，面向切面编程 | 把事务、日志等横切逻辑集中组织，Spring AOP 常通过代理把它们作用到方法调用上。 |
| CGLIB | Code Generation Library，代码生成库 | Spring 可以用它生成目标类的子类代理。 |
| AQS | AbstractQueuedSynchronizer，抽象队列同步器 | 为锁和其他同步器提供状态管理与线程排队等基础机制，例子有 `ReentrantLock`。 |
| CLH | Craig–Landin–Hagersten 队列锁 | 一类基于排队的锁。AQS 等待队列借鉴其思想，并为阻塞唤醒等需要修改了队列结构。 |
| COW | Copy-on-Write，写时复制 | `CopyOnWriteArrayList` 修改时复制底层数组，读者可以继续读取已有快照。适合遍历显著多于修改的场景。 |
| DCL | Double-Checked Locking，双重检查锁定 | 延迟初始化时先检查一次，进入互斥区后再检查一次。Java 中常见实现用 `volatile` 安全发布实例引用。 |
| JMM | Java Memory Model，Java 内存模型 | 描述线程间读写的语义，例如一次写入何时保证对另一线程可见。 |
| Monitor | 监视器或管程 | Java 对象关联的同步机制，涉及互斥与等待集。 |
| PECS | Producer Extends, Consumer Super，生产者用 `extends`，消费者用 `super` | 从泛型参数读取 `T` 时常用 `? extends T`，向参数写入 `T` 时常用 `? super T`。 |

## 操作系统、网络与存储

| 术语 | 全称或译名 | 怎么理解 |
| --- | --- | --- |
| OS | Operating System，操作系统 | 管理处理器、内存、设备等资源，向应用提供系统调用等接口。 |
| IPC | Inter-Process Communication，进程间通信 | 进程通过管道、共享内存、Socket 等机制交换数据。 |
| CFS | Completely Fair Scheduler，完全公平调度器 | Linux 曾用于普通任务的调度方案。Linux 自 6.6 开始向 EEVDF 过渡。 |
| ACL | Access Control List，访问控制列表 | 描述主体能否访问某项资源，以及允许的操作。 |
| TLS | Transport Layer Security，传输层安全协议 | 为通信提供加密、完整性和身份认证能力，HTTPS 会用到它。 |
| TTL | Time to Live，生存时间 | Redis 中常指键剩余多久过期。DNS 记录的 TTL 表示缓存时长。 |
| RTT | Round-Trip Time，往返时间 | 一次数据往返所经历的时间，例如 TCP 发送数据后收到确认的测量值。 |
| QPS | Queries Per Second，每秒查询数 | 看指标时应先确认查询的统计范围和采样窗口。 |
| Query Optimizer | 查询优化器 | 为 SQL 选择执行计划。CBO（Cost-Based Optimizer）依据估算成本比较候选计划。 |
| SDS | Simple Dynamic String，简单动态字符串 | Redis 内部使用的字符串表示之一，带有长度等元数据。 |
| UUID | Universally Unique Identifier，通用唯一标识符 | 一种标准化的 128 位标识符，有多种生成方式。 |
| WAL | Write-Ahead Logging，预写日志 | 必要的日志记录先于相应数据页持久化，崩溃后可据日志恢复。 |
| HashDoS | Hash Denial of Service，哈希拒绝服务 | 哈希碰撞过于集中时，数据结构性能退化，服务可能因此耗尽处理资源。 |

看到“缓存 TTL 还剩 30 秒”，说的是过期时间。看到“TLS 握手用了两个 RTT”，说的是协议和网络往返耗时。写排障记录时给缩写带上对象或单位，读起来会更清楚。

## 参考资料

- [JDK 21：ServiceLoader](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ServiceLoader.html)、[OpenJDK：AQS 实现说明](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/concurrent/locks/AbstractQueuedSynchronizer.java)、[Oracle：泛型通配符指南](https://docs.oracle.com/javase/tutorial/java/generics/wildcardGuidelines.html)
- [Linux 内核：EEVDF 调度](https://docs.kernel.org/scheduler/sched-eevdf.html)、[RFC 8446：TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)、[Redis：TTL 命令](https://redis.io/docs/latest/commands/ttl/)
- [RFC 9562：UUID](https://www.rfc-editor.org/rfc/rfc9562)、[PostgreSQL：WAL 原理](https://www.postgresql.org/docs/current/wal-intro.html)
