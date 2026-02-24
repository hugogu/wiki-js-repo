---
title: 金融系统中的时间概念
description: 
published: true
date: 2022-05-03T16:09:11.125Z
tags: 
editor: markdown
dateCreated: 2022-05-03T16:09:08.185Z
---

# 时间
每个系统，会定义出不同概念的时间。同一个概念时间，在不同系统中，可能会有不同的称谓。而同一个称谓，在不同系统中，也可能指向实际不同的概念。

## SWIFT

* Entry Date: 交易被记录(book)在账户的日期。一般指用户发起请求的日期。
* Value Date: 交易资金记账生效的日期（the date on which the debit/credit is effective[^1]）。 一般指请求得以处理完成的日期。
* Valuation Date: 估值日期，一般用于不可交付的交易的估值（结算）。
* Trade Date: 交易日期，表示双方达成交易共识的日期（the date the transaction was agreed between party A and party B[^2]）。
* Settlement Date: aka, Delivery Date，指资金或商品的交割日（交付日）。
* Statement Date: 报表(Statement)所体现的数据的基准日（Date/time at which the statement is based (the statement reflects the situation at that date/time).[^3]）。一般用于表示所给出的数据，是基于哪天的数据生成的。
* Fixing Date: 期货交易中，用于计算交割日（Settlement Date）的商品的价格或汇率的日期。一般是交割日之前的一到两个工作日。

# 引用
[^1]: https://www2.swift.com/knowledgecentre/publications/usgf_20210723/3.0?topic=con_sfld_G-jdgNuqEeqF57jgqTEwJQ_1337039538fld.htm
[^2]: https://www2.swift.com/knowledgecentre/publications/usgf_20210723/3.0?topic=con_sfld_G-nuh9uqEeqF57jgqTEwJQ_-1121182199fld.htm
[^3]: https://www2.swift.com/knowledgecentre/publications/usgf_20210723/3.0?topic=con_ifld_HAa0T9uqEeqF57jgqTEwJQ_-1306845064fld.htm


