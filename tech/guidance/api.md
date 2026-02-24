---
title: REST API设计规范
description: 设计良好的API需要的考量点
published: true
date: 2023-04-11T11:37:13.096Z
tags: api, design
editor: markdown
dateCreated: 2022-03-14T06:30:09.641Z
---

# 设计原则
## 行为约定

### 设计一致
#### 实体的划分原则及粒度一致
比如，以下设计考量点，并没有哪种更好，但是需要事先统一约定。
* 资源（实体）的层级限制：是否最多一层或N层。
* 资源（实体）的粒度。什么样的数据可以独立成自己的资源。
* 权限控制的粒度与资源的粒度是否保持一致。

#### 同类接口间风格与理念保持一致
* 数据结构是否平坦化。
* 数据结构本身是否支持资源导航。
* 业务动作的表达机制。使用HTTP Method还是URL上的动词。
* API行为是否包括自动化决策。还是所求即所得。
* 什么情况下复制数据，什么情况下使用ID关联。

#### 行为确定性

* 在确定的输入及上下文中，保证执行结果的可预测性。特殊情形除外。
   * 账户关闭。（从法律上讲，关户前确定的交易，依然有履约责任）

### 宽进严出

#### 宽进

#### 严出
* 返回给用户的数据，应当具有明确的用途。没有明确用途的数据不要出现在响应体当中。
* 同类同语义数据的格式化方式，在全公司范围内保持一致。如避免同时存在`2023-03-23T00:00:00.000Z`和`2023-03-23T00:00:00.000+0000`两种格式不同，但是含义相同的序列化方式。
* 对外接口的所有字段的命名风格，在全公司保持一致。


## 编码规范
### URL格式
* 全部小写
* 当需要使用连字符的时候，使用`-`，而非`_`[^1]


## 基于Spring框架

### 具体优于宽泛

### {.tabset}
#### 宽泛的类型

```kotlin
fun call(@PathVariable("date") dateStr: String): ResponseEntity<String> {
    val formatter = SimpleDateFormat("yyyyMMdd")
    val date = formatter.parse(dateStr)
    return ResponseEntity(date.toString(), HttpStatus.OK)
}
```
#### 具体的类型

```kotlin
fun call(@PathVariable @DateTimeFormat(pattern = "yyyyMMdd") date: LocalDate): String {
    return date.toString()
}
```


# 引用
[^1]: https://magenticians.com/dash-or-underscore-preferred-in-urls
