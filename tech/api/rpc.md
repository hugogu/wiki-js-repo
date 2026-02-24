---
title: RPC
description: 
published: true
date: 2022-03-05T15:22:56.599Z
tags: rpc
editor: markdown
dateCreated: 2022-03-05T15:20:17.305Z
---

# 含义
RPC是一种进程间通信协议，旨在允许一个程序，可以使用在另一台主机上的服务、方法，而不需要了解彼此之间的网络协议。让远程方法调用，如同本地方法调用一样。

## 实现
RPC的理念是通用的，巨头们都有自己的理解和定义。如：
- Sun有ONC(Open Network Computing) RPC
- 微软有MSPRC[^1]，是DCE/RPC的衍生版，这也是微软COM和DCOM的基础。
- Google有[gRPC](https://www.grpc.io/)

# RPC的历史
RPC这个概念出现得很早。

1974年12月，[RFC674](https://datatracker.ietf.org/doc/html/rfc674)中定义了Procedure Call Protocol。
1975年4月，[RFC684](https://datatracker.ietf.org/doc/html/rfc684)对Procedure Call Protocol作出了回应。可以看出，RPC的理念，是否是一个合理的方向，是有一定争议的。

## ONC RPC的历史
1988年4月和6月由Sun公司提出的[RFC1050](https://datatracker.ietf.org/doc/html/rfc1050)和[RFC1057](https://datatracker.ietf.org/doc/html/rfc1057)定义了RPC（Remote Procedure Call）。
1989年3月，Sub公司又发布了[RFC1094](https://datatracker.ietf.org/doc/html/rfc1094)，在RPC的基础上定义了NFS(Network File System)。

然后Sun公司在做NFS的时候，项目越做越大，并提出了ONC[^2](Open Network Computing)，这里包括了一整套技术概念、服务与工具[^3]，如XDR(External Data Representation)，NIS naming service和TI(transport-independent)-RPC。

然后，1995年，Sun又重写了原来RPC的RFC，把ONC的概念加了进来，放在了[RFC1831](https://datatracker.ietf.org/doc/html/rfc1831)中。

RPC的RFC中，并没有对调用过程的授权方式给出方案。于是1999年，Sun又制定了[Authentication Mechanisms for ONC RPC](https://datatracker.ietf.org/doc/html/rfc2695),

最后，2009年5月，Orcale收购Sun之后一个月，RFC1831被[RFC5531](https://datatracker.ietf.org/doc/html/rfc5531)替代。RFC5531中新加入了版权声明。

## ONC RPC的应用
20世纪90年代间，Sun如日中天，他们创造的ONC及RPC的概念也得到广泛的使用。很多API的定义，都以RPC为基础。如：
- 1993年9月发布的GSS API的[V1](https://datatracker.ietf.org/doc/html/rfc1508)，及其97年的[V2](https://datatracker.ietf.org/doc/html/rfc2078)，及2000年的[V2.1](https://datatracker.ietf.org/doc/html/rfc2743)
- 为了通过RPC访问GSS的协议，于97年发布的[V1](https://datatracker.ietf.org/doc/html/rfc2203)，2009年发布了[V2](https://datatracker.ietf.org/doc/html/rfc5403)，最新的是2016年发布的[V3](https://datatracker.ietf.org/doc/html/rfc7861)


# 对RPC的批评

# 引用
[^1] [Microsoft RPC](https://en.wikipedia.org/wiki/Microsoft_RPC)
[^2] [ONC](https://en.wikipedia.org/wiki/Sun_RPC)
[^3] [ONC+ Developer's Guide](https://docs.oracle.com/cd/E19683-01/816-1435/index.html)