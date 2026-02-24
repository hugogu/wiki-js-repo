---
title: Grafana面板定制指引
description: 
published: true
date: 2024-02-28T01:23:51.401Z
tags: 
editor: markdown
dateCreated: 2024-02-28T01:20:34.033Z
---

# 内置查询

## 时间范围 {.tabset}

### Timestream DB

```
WHERE (time BETWEEN from_milliseconds($__timeFrom) AND from_milliseconds($__timeTo))
```
