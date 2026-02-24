---
title: Gitlab API
description: 
published: true
date: 2023-03-06T02:24:54.497Z
tags: 
editor: markdown
dateCreated: 2023-03-05T11:17:56.329Z
---

# Gitlab

## 数据解析

列出一个组内所有的代码地址

```shell
curl --header "PRIVATE-TOKEN: <TOKEN>" https://gitlab.awx.im/api/v4/groups/gtpn | jq '.projects[] | .http_url_to_repo'
```

当需要包括子组内的代码时：

```shell
curl --header "PRIVATE-TOKEN: <TOKEN>" "https://gitlab.awx.im/api/v4/groups/financial_platform/projects?include_subgroups=true" | jq '.[] | .http_url_to_repo'
```


