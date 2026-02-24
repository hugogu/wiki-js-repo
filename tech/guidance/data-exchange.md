---
title: Message Broker使用规范
description: 
published: true
date: 2022-08-29T03:20:55.618Z
tags: 
editor: markdown
dateCreated: 2022-08-29T02:46:30.175Z
---

# 选择协议

Message Broker本身作为一个消息的通道，可以支持各种类型的通信协议。协议的选择会对消息通道的使用方式产生影响。 在确认通信协议的基本框架之后，再谈论Message Broker的合理使用才是有意义的。

# 选择工具的定位

Message Broker是作为纯粹数据的数据流转中心，还是也作为长期的数据存储? 监管层面，会对数据的存储和传输，有不同的数据主权与数据管理上的要求。

# 基本设计原则

## 发布方、消费方无感


