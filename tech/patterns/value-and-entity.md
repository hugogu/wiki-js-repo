---
title: 值、引用和实体
description: 容易混淆的基本概念（Value Type, Reference Type, Value Object  and Entity）
published: true
date: 2022-03-18T15:56:09.619Z
tags: concepts
editor: markdown
dateCreated: 2022-03-17T02:34:12.649Z
---

# 值与实体
`值`（Value）与`实体`（Entity）用于领域驱动设计（DDD）中，用于对数据本身，以其使用模式与意图，而进行的人为的分类。值与实体在语义上的区别主要在于：

| 区别点 | 值 | 实体 |
| --- | --- | --- |
| 唯一标识 | 无 | 有 |
| 可变（mutable） | 否 | 是 |
| 引用透明 | 是 | 否 |
| 生存期 | 无 | 有 |

## 值还是实体
一个概念到底是值还是实体，常常不仅由这个概念本身的性质决定，也由这个概念被使用的上下文决定。

如以下几个例子：

## {.tabset}
### SWIFT Code
对于使用者而言，SWIFT Code是值，对于其管理机构而言，SWIFT Code是实现。
### 月份
值



## 值的实现
在没有对值的原生支持的语言中，只能模拟值的行为。比如Java中的String类。如果具有值语义，但是没有正确模拟出值的行为，就会产生如AliasingBug[^2]的问题。比如Java中的Date类。

在Kotlin中，有`data class`[^3]可以用来比较容易地模拟值的行为，但是前提是，所有的成员必须是值(`val`)。类似的能力，Java从14开始，通过`record`[^4]提供。

# 值类型与引用类型
在编程语言中，`值类型`（Value Type）与`引用类型`（Reference Type）主要是语言功能和实现方式的划分[^9]。主要差别如下表所示：
| 区别点 | 值类型 | 引用类型 |
| --- | --- | --- |
| 内存分配 | 栈* | 堆 |

*:bell: *不排除某些编程语言会把`值`也分配在栈上。因为很多编程语言的创建者，也并不熟悉这些概念或无视这些概念。*

# 类与结构
类与结构也常常用来被指代引用类型与值类型。但是类和结构的根本区别或设计目标并不是为了实现值与引用类型。类与结构和核心区别如下表所示：

| 核心区别点 | 结构 | 类 |
| --- | --- | --- |
| 传参方式 | 默认值传递 | 默认引用传递 |

# 混淆点

- DDD中的值（Value）与编程语言的值类型（Value Type）[^6]

# 引用 
[^1]: [Values in Object System](https://www.riehle.org/computer-science/research/1998/ubilab-tr-1998-10-1.pdf)
[^2]: [Aliasing Bug](https://www.martinfowler.com/bliki/AliasingBug.html)
[^3]: [Data Class](https://kotlinlang.org/docs/data-classes.html)
[^4]: [Java Records](https://www.amitph.com/java-records/)
[^5]: [Value Object](https://martinfowler.com/bliki/ValueObject.html)
[^6]: [Entity vs Value Object the Ultimate list of Differences](https://enterprisecraftsmanship.com/posts/entity-vs-value-object-the-ultimate-list-of-differences/)
[^7]: [Value Type & Reference Type](https://en.wikipedia.org/wiki/Value_type_and_reference_type)
[^8]: [Value Object](http://wiki.c2.com/?ValueObject)
[^9]: [Differences between Class and Struct](http://net-informations.com/faq/oops/struct.htm)