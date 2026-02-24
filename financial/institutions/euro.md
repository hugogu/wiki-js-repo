---
title: 欧洲金融机构
description: 
published: true
date: 2022-04-28T14:06:59.114Z
tags: 
editor: markdown
dateCreated: 2022-04-23T07:54:13.857Z
---

英国支付系统的相关官方资料可以从[这里](https://www.accesstopaymentsystems.co.uk/)获取。

# [BACS](https://www.bacs.co.uk/)

![bacs.png](/financial/bacs.png =200x)

BACS是UK ACH支付系统的运行机构，成立于1968年，2018年被Pay.UK收购。与英国的各大银行合作开展业务。

根据合作银行的不同，BACS的支付可支持取消与撤回，此功能一般会收取额外的功能费。

## 能力
BACS主要提供以下业务能力：
* Direct Credit
* Direct Debit
* Bulk Payment Redirection Service
* Current Account Switch Service

## 准入

合作资质包括：
* 是认证PSP
* 能在BoE交割GBP
* 在欧盟经济区有办事处并开展业务
* 符合Bacs的技术与运营要求

## 使用流程

- 申请SUN开户。分直连与中介两种模式。
- 提交支付申请

Bacs认证的公司与中介机构可以从这里[^8]找到。

## 费用
* 开户费。直连£5,000，中介£500。
* 交易费。£0.5每笔
* 管理费。

# [Faster Payment](https://www.fasterpayments.org.uk/)
![fasterpayments.png](/financial/fasterpayments.png =200x)

## 准入
参与方的技术条件[^9]主要包括：
* 

# CHAPS
![chaps.png](/financial/chaps.png =200x)

CHAPS借助SWIFT网络，与RTGS系统合作完全交易之上[^4]。

由[Bank of England](https://www.bankofengland.co.uk/payment-and-settlement/chaps)监管运营。

大额一工作日到账。一般要求下午3点半之前（in a branch）或5点（在线银行）之前提交。费用比较高（在一些银行，如Barclays的高净值用户可免除[^3]）

## 准入

CHAPS的成员主要是大型银行[^11]。

与CHAPS的直连，需要满足的主要的技术要求包括[^7]：
* BIC或UK Sort Code
* SWIFT 接口并接入VPN
* 使用由银行提供的支付队列与任务管理工具。
* 运营时间一致
* 在银行开立GBP账户，并维持足量余额。

技术因素，并不是主要的。要成为CHAPS的直接成员，主要是需要满足一系列资质要求[^6]，申请流程一般需要一到两年时间。

另一种方式是，与有资质的服务提供商合作，参考[列表](https://www.accesstopaymentsystems.co.uk/access-options-payment-services/indirect-access-sponsored-access)。

## 技术标准

2022年1月，BoE发起了对其RTGS系统的标准化升级[^13]，以符合ISO 20022要求。整个升级预计到2024年初步完成。

# ICS
于2019年开始运营的基于图片的支票清算系统[^10]。


# SEPA

# 比较

| 支付系统 | 支持币种 | 服务范围 | 时效 | 费用 | 限额 | 交易类型 |
| --- | --- | --- | --- | --- | ---  | --- |
| BACS[^1] | GBP | UK | 工作日 3D | Free for P, ~ £0.5 for B | 无 | DD, DC |
| Faster Payment | GBP | UK | 自然日2H内 | Low | £250,000 | Transfer |
| CHAPS | GBP | UK, Banks | 工作日 1D | £25~£30 | 无 | Transfer |
| SEPA | EUR | European | 

# 合作方

Bacs与Faster Payment的合作方可以从[这里](https://www.wearepay.uk/participants-list/)找到。

# 参考
[^1]: https://moneytransfers.com/bank-transfers/bacs-payments
[^2]: https://modulr.readme.io/docs/how-do-i-use-dd-collections
[^3]: https://www.barclays.co.uk/help/payments/payment-information/arrange-chaps/
[^4]: https://www.bankofengland.co.uk/payment-and-settlement/chaps
[^5]: https://www.accesstopaymentsystems.co.uk/
[^6]: https://www.bankofengland.co.uk/-/media/boe/files/payments/chaps/chaps-reference-manual.pdf
[^7]: https://www.bankofengland.co.uk/-/media/boe/files/payments/chaps/chaps-technical-requirements.pdf
[^8]: https://www.wearepay.uk/what-we-do/third-party-assurance/bacs-approved-bureau/bacs-approved-bureaux-directory/
[^9]: https://www.wearepay.uk/what-we-do/payment-systems/faster-payment-system/faster-payment-participation/
[^10]: https://www.wearepay.uk/what-we-do/payment-systems/image-clearing-system/
[^11]: https://www.investopedia.com/terms/c/clearing-house-automated-payments-system-chaps.asp
[^12]: https://www.wearepay.uk/wp-content/uploads/Bacs-Service-Principles.pdf
[^13]: https://www.bankofengland.co.uk/payment-and-settlement/rtgs-renewal-programme/consultation-on-a-new-messaging-standard-for-uk-payments-iso20022