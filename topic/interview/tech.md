---
title: 面试话题
description: 可以在面试时深入探讨的问题
published: true
date: 2022-02-26T13:25:49.469Z
tags: interview
editor: markdown
dateCreated: 2022-02-26T13:25:46.835Z
---

# 知识应用
## HTTP
1. 在设计Web API时，参数可以从哪些地方传输？如何选择？
可以在query parameter，header和body中传输。query parameter一般用于GET接口的参数。而header一般用于非特定业务相关的通用参数，如Trace ID。而Body一般用于业务数据或请求。

