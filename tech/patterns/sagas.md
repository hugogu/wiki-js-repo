---
title: Sagas模式
description: Sagas论文的重点内容
published: true
date: 2022-03-14T13:01:02.741Z
tags: design, paper, saga
editor: markdown
dateCreated: 2022-02-27T07:56:49.331Z
---

# 历史
Sagas[^1]最早于1987年发表在ACM期刊。在2000年后，随着微服务架构的兴起而流行起来。既有拥趸分享实践[^2]，同时也有不少质疑和批评的声音[^3]。

无论Sagas模式本身的认可度如何，Sagas模式的核心理念：为了保证服务的可用性和性能，放弃传统分布式事务中，严格要求的ACID。将大事务，分解成可以独立协作执行的小事务，并确保最终一致性。是得到广泛的认同与应用的。

2007年Amazon的研究员Pat Helland发表了《Life beyond Distributed Transactions: an Apostate’s Opinion[^4]》也表达了同样的理念。本文的更新版，也已经刊载于2016年的ACM期刊[^5]之中。

不少以微服务构架为主题的网站，也将Sagas列为微服务模式之一[^6]，作为分布式事务的替代解决方案。

# 评论
相比于2PC，需要使用方做业务层面的改造与适配，所以Sagas模式并不适合商业化（用户接入成本高）。所以一般分布式事务商业化的公司，一般并不推荐Sagas[^7]。

> Sagas were invented for centralised DBMS solutions 30 years ago. They were never really designed for microservices and distribution because they can't cope well with communication failures / timeouts: while they may increase "availability", they do so by allowing dirty reads in between a service invocation and its compensation / undo. So you are never really sure of whether your reads are correct or not, the value you read may still be compensated for later.

# 应用




# 引用

[^1]: [SAGAS](https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf)
[^2]: [Life beyond Distributed Transactions - Sagas](https://jimmybogard.com/life-beyond-distributed-transactions-sagas/)
[^3]: [Limits of Saga Pattern](https://www.ufried.com/blog/limits_of_saga_pattern/)
[^4]: [Life beyond Distributed Transactions: an Apostate’s Opinion](https://www.ics.uci.edu/~cs223/papers/cidr07p15.pdf)
[^5]: [Life beyond Distributed Transactions: an Apostate’s Opinion, Updated Version](https://dl.acm.org/doi/pdf/10.1145/3012426.3025012)
[^6]: [Saga Pattern](https://microservices.io/patterns/data/saga.html)
[^7]: [Sagas vs 2PC vs TCC](https://www.atomikos.com/Documentation/SagasVsTwoPhaseCommitVsTCC)