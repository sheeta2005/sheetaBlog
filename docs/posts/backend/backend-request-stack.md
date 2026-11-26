---
title: 一个后端请求经过哪些组件
date: 2026-11-22
tags: [后端, Tomcat, Spring Boot, MyBatis, MySQL, Redis]
categories: [后端基础]
description: 跟一次订单查询梳理 Tomcat、Spring MVC、连接池、MyBatis、MySQL 和 Redis 的职责。
layout: doc
---

# 一个后端请求经过哪些组件

用户点开订单详情，后端要找到相应订单、判断访问权限，再把结果返回前端。以使用 Spring MVC 和内嵌 Tomcat 的 Java 应用为例，这条链路可以从接收 HTTP 请求一路追到数据库。

## 从 HTTP 请求到 SQL

| 组件 | 在订单查询中负责什么 |
| --- | --- |
| Socket、HTTP | Socket 是通信端点。HTTP 规定客户端如何表达请求、服务端如何返回响应。 |
| Tomcat | 接收连接并处理 HTTP，在 Servlet 容器中把请求交给相应的 Servlet。Spring Boot 的常见 Servlet Web 配置默认选用内嵌 Tomcat，也可以选择其他容器。 |
| Spring MVC | 映射到 `DispatcherServlet` 的请求，由它协调处理器匹配、调用和返回值处理。订单接口通常由 Controller 接收，再交给 Service 判断权限和组织业务。 |
| JDBC 连接池 | 复用到数据库的物理连接。业务从池里借连接，用完归还。这里的 Druid 指阿里巴巴的 JDBC 连接池，也提供监控与 SQL 防护等能力。应用仍应使用参数化 SQL 处理用户输入。 |
| MyBatis | 执行映射好的 SQL，将参数绑定到语句，再把查询结果映射为 Java 对象。MyBatis-Plus 在此基础上提供通用 CRUD、条件构造器和分页等工具。 |
| MySQL、InnoDB | MySQL 接收和处理 SQL。默认存储引擎 InnoDB 管理数据及索引，支持事务、行级锁、MVCC 和崩溃恢复。 |

Redis 可以加在读路径上。例如把常用的服务目录或订单展示信息作为热点数据缓存，命中时可以减少数据库查询。缓存过期或未命中时，还要考虑回源与失效策略，见 [缓存击穿](./中间件相关/redis/缓存问题/缓存击穿)。如果要让服务端主动向客户端推送订单进度，可以使用 WebSocket。传统的 HTTP/1.1 握手升级后，双方可在保持的连接上双向发送消息。

## 框架与构建工具在什么时候工作

**Spring** 用 IoC 容器管理 Bean 与依赖关系。依赖注入是实现 IoC 的一种方式。AOP 可以把事务等横切逻辑放在代理层。以命令式 JDBC 事务为例，Spring 的事务管理器可把连接等事务资源绑定到当前线程，另开线程的代码通常需要自己的事务边界。

**Spring Boot** 用起步依赖和自动配置降低装配成本。自动配置根据类路径、已有 Bean 和配置属性决定是否生效。Spring Boot 2.6 起默认禁止容器尝试解析 Bean 循环引用，升级遇到这个问题时可以先检查相互依赖的职责。

**Maven** 在构建时解析依赖、编译、测试和打包。需要验证 SQL 或 Redis 客户端行为时，可以让 **Testcontainers** 为集成测试启动临时容器，再连接到对应服务。

## MyBatis 的缓存为什么会影响排查

同一个 `SqlSession` 内重复执行匹配的查询时，默认的本地缓存可以复用结果。另一个会话改了数据库，当前会话仍可能读到自己的缓存结果。排查时需要确认查询是否在同一个会话、有没有触发缓存清理，以及数据库事务隔离本身会看到什么。需要把本地缓存限制到单条语句时，可以检查 `localCacheScope`。映射器级的二级缓存是另一项可配置能力。

## 参考资料

- [Spring MVC：DispatcherServlet](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet.html)、[Spring 声明式事务](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-decl-explained.html)、[Spring Boot 2.6 发行说明](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-2.6-Release-Notes)
- [MyBatis：本地缓存](https://mybatis.org/mybatis-3/java-api.html#local-cache)、[MyBatis-Plus：项目介绍](https://baomidou.com/introduce/)、[MySQL：InnoDB 简介](https://dev.mysql.com/doc/refman/8.4/en/innodb-introduction.html)
- [RFC 6455：WebSocket 协议](https://www.rfc-editor.org/rfc/rfc6455)、[Testcontainers for Java](https://java.testcontainers.org/)
