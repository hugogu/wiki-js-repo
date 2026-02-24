---
title: 支付方式的账户体系
description: 
published: true
date: 2023-03-04T03:43:08.697Z
tags: 
editor: markdown
dateCreated: 2023-03-04T03:21:50.995Z
---

# AU

## Local Bank Transfer

| 数据项 | 示例值 | 必填 |
| -- | -- | -- |
| BSB Coce | 802985 | 是|
| Account Number | 0212443545 |是|
| Account Name | Hugo Gu |是|
| Account Name | Hugo Gu |否|

BSB(Bank State Branch) Code是用于澳大利亚本地支付的支行级别的代码，由6位数字组成。

## [BPAY](https://bpay.com.au/)

CRN由Biller生成，有相应生成工具支持。[参考](https://bpay.com.au/BPay/media/Miscellaneous/BPAY-CRN-Generator-Tool.pdf)。

| 数据项 | 示例值 | 必填 |
| -- | -- | -- |
| Biller Code | 12345 | 是 |
| CRN (Customer Reference Number) | 是 |


# HK

## FPS/ACH

| 数据项 | 示例值 | 必填 |
| -- | -- | -- |
| Account Name | Hugo Gu | 是 |
| Account Number | 005-231289-112 | 是 |
| Bank Code | 307 | 是 |

其中，前3位的005表示支行代码（branch code）。但是在当地的习惯中，普遍将其视为账号的一部分，而不单独采集。

## RTGS

| 数据项 | 示例值 | 必填 |
| -- | -- | -- |
| Account Name | Hugo Gu | 是 |
| Account Number | 12750852 | 是 |
| SWIFT Code | CTBAAU2S | 是 |

# JP

## Local

| 数据项 | 示例值 | 必填 |
| -- | -- | -- |
| Account Name | Hugo Gu | 是 |
| Account Number | 89231289 | 是 |
| Account Type | Current | 否 |
| Bank Code | 3074 | 是 |
| Brach Code | 3047 | 是 |

Bank Code和Branch Code也合称`zengin_code`. 在本地的线上习惯中，人们习惯将同这两个值分开填写。


# Canada

## Local (EFT)

| 数据项 | 示例值 | 必填 |
| -- | -- | -- |
| Account Name | Hugo Gu | 是 |
| Account Number | 1234567 | 是 |
| Account Type | Current | 否 |
| Institution Number | 006 | 是 |
| Transit Number | 04841 | 是 |

## Bill Pay

| 数据项 | 示例值 | 必填 |
| -- | -- | -- |
| Account Name | Hugo Gu | 是 |
| Account Number | 1234567 | 是 |
| Biller Id | 006 | 是 |

