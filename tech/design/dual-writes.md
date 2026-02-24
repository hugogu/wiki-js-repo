---
title: 双写问题及解决方案
description: 
published: true
date: 2022-03-16T12:16:25.980Z
tags: design, outbox, cdc
editor: markdown
dateCreated: 2022-02-27T13:29:05.502Z
---

# 问题描述
双写问题，指在两个不同的系统，做相关联数据变更时，如何保证数据一致性[^1]。

比如一个用户操作，涉及数据库变更和对外发送事件。如下图所示：

![dual-write.svg](/dual-write.svg)

这两个操作，如何保证要么全做，要么全不做。

## 难点

在数据库和消息系统都正常运行时，这两个操作都是完全可以都做的。所以仅仅配置MQ做消息持久化，并不足以保证消息发送做到至少一次。问题的重点在于，如何在网络中断、MQ宕机、系统断电的情况下，依然保证数据库与消息的一致性。

# 解决方案（DB和MQ）
这个问题的解决难度并不高，但是也没有简单到先发消息再写数据库抑或先写数据库再发消息之间的选择这么简单[^1]。

所以从开源社区到商业化服务提供商都在讨论这个问题的解决方案。包括：
- Cochroach DB[^2]
- Redhat社区[^3]
- InfoQ[^4]
- 支付公司 RazorPay[^5]

这个问题唯一的难点在于：现有的事务实现，一般只能用于一个系统或体系，跨系统的事务性，只能够应用层自己处理。

单就数据库与消息系统间的双写问题，处理思路大体有三个
- Outbox：利用数据自身已有的事务能力，来控制消息发送的事务性。
- DB CDC
- Transactional Event Publication

当涉及多个系统或服务时，可以使用Sagas来解决。或者说，双写问题的解决方案——Outbox模式，就是协同式Sagas，协调两两服务的基本模式。

## Outbox模式

从名字不错看出，这个模式的做法是，引入一张专门用于记录待发消息的表。然后用另一个任务或进程来负责将待发消息发送到消息系统。如下图所示：

![outbox.svg](/outbox.svg)

本质上，是通过把一个有两个跨系统输出的过程，分解成了两个单入单出的过程来解决问题。其主要缺点是，有一定的业务侵入性。在微服务架构体系下，让每个服务都带一个Outbox表，也会增加每个服务的设计复杂度。更多关于Outbox模式的细节，可以参考[Outbox模式](/tech/patterns/outbox)

这个模式的实现非常简单，也不难找到[现成的开源实现](https://www.libhunt.com/search?query=outbox)。

## DB CDC

![cdc.svg](/cdc.svg)

CDC(Change Data Capture)本质上是对Outbox模式的泛化实现，能在不侵入业务逻辑的前提下，达成和Outbox同样的效果。但是其主要问题在于：

- 泄露了Order服务的实体结构。当然，我们可以在发布消息前，进行格式转换，但是这样，其整体复杂度是更高的。
- 并不是所有的事件，都会有数据变更。每个数据变更，也并不一定由一个事件引起。本质上，领域事件是业务对象，而CDC采集的是存储层数据。想要让其发布的事件真正符合领域模型，本质上是要做一次ORM的逆运算。
- CDC可以屏蔽下游依赖。但是并不是所有的依赖都应该被屏蔽掉。比如针对，Order和Payment，这是一个业务强依赖，我们并不一定希望要用如此松的模式，把本来可以存在的依赖强行消解掉。

CDC会依赖于数据库本身的能力，所以可以处理的场景会受到限制。比如，PostgreSQL的Logical Replication可以被用来实现CDC，但是会受制于PostgreSQL本身的约束[^6]。如：
- 只支持普通表生效，不支持序列、视图、物化视图、外部表、分区表和大对象
- 只支持普通表的DML(INSERT、UPDATE、DELETE)操作,不支持truncate、DDL操作
- 需要同步的表必须设置REPLICA IDENTITY 不能为noting(默认值是default)，同时表中必须包含主键


已经有开源的CDC实现可供直接集成使用。
- [Debezium](https://debezium.io/)

## 结合Outbox与CDC

Outbox模式的缺点和CDC的优点正好互补。所以不难得出一个集合二者优点的方案。即：用Outbox存放对外的领域事件，然后利用CDC将Outbox中的数据发送到消息系统中。

这样，使用方就只需要定义领域事件的结构，同时避免对外暴露内部数据对象的存储模型。同时，又不必麻烦编写额外的代码去负责把Outbox中的新增数据发送到消息系统。

其基本设计如下图所示：

![outbox_with_cdc.svg](/outbox_with_cdc.svg)

关于这个实现方案的更多细节，可以参考[这篇文章](https://medium.com/codex/outbox-pattern-for-reliable-data-exchange-between-microservices-9c938e8158d9)。

## 支持事务的消息系统

如果消息中间件，把自己模拟成数据库，并支持了数据库的XA分布式事务协议。便可以让消息与数据库变更事务化。但是并不是所有的消息中间件都支持消息事务。已知支持某种XA协议的消息中间件有：
- RocketMQ[^7]
- [endurox](https://github.com/endurox-dev/endurox)

更常见的消息中间件，如RabbitMQ, ActiveMQ及Kafka，均不支持事务。原因也很简单：影响性能[^8]。

## 事件溯源
Martin Fowler在他的《Event Sourcing[^9]》一文中这样讲：

> The official system of record can either be the event logs or
the current application state. If the current application state is
held in a database, then the event logs may only be there for audit
and special processing. Alternatively the event logs can be the
official record and databases can be built from them whenever
needed.

如果不以数据库为系统的中心，而将事件本身做为数据的中心，那么不难得出这样的方案：

![event-sourcing.svg](/event-sourcing.svg)

如果对于事件自产自消的行为有顾虑，也可以把消费事件持久化数据到数据库的过程放在独立的节点来执行：

![event-sourcing-2.svg](/event-sourcing-2.svg)

:bell: 事件溯源作为一种系统架构风格，是关系整个系统设计的重大决策，一般并不会为“解决双写问题”而引入事件溯源。这里只是为了解决方案的完整性将其列出。在实际项目中，需要有更好的理由来引入事件溯源。

## 其它方案

以上方案都是应用层方案。应用层方案时常只能基于现有技术栈的能力来解决问题。但是双写问题之所以产生，有两种主要问题，一种是服务自己出错，还有一种，也是更主要的原因是网络问题等系统及硬件问题。如果能通过自定义网卡驱动对TCP协议本身进行强化，让连接本身做持久化，断掉之后能自动重连并且自动续传。然后所有应用层再基于这个加强版TCP协议，去做应用层协议。也可以避免双写问题产生。

但是这种做法的成本极高，需要从底层协议栈到所有中间件应用全部自研才能实现。没有现成的开源实现可以参考。

# 引用
[^1]: [Dual Writes - The Unknown Cause of Data Inconsistencies](https://thorben-janssen.com/dual-writes)
[^2]: [Message Queuing and the Database: Solving the Dual Write Problem](https://www.cockroachlabs.com/blog/message-queuing-database-kafka/)
[^3]: [Avoiding dual writes in event-driven applications](https://developers.redhat.com/articles/2021/07/30/avoiding-dual-writes-event-driven-applications)
[^4]: [Saga Orchestration for Microservices Using the Outbox Pattern](https://www.infoq.com/articles/saga-orchestration-outbox/)
[^5]: [Achieving reliable dual writes in distributed systems](https://engineering.razorpay.com/achieving-reliable-dual-writes-in-distributed-systems-cb9ff3b9bfc1)
[^6]: [PostgreSQL Logical Replication](https://developer.aliyun.com/article/585446)
[^7]: [RocketMQ事务消息](https://github.com/apache/rocketmq/blob/develop/docs/cn/features.md#7-%E4%BA%8B%E5%8A%A1%E6%B6%88%E6%81%AF)
[^8]: [Should I use XA](https://activemq.apache.org/should-i-use-xa)
[^9]: [Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html)
[^10]: [Event Sourcing vs CDC](https://debezium.io/blog/2020/02/10/event-sourcing-vs-cdc/)