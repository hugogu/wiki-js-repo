---
title: JDK安装与使用
description: 
published: true
date: 2025-06-18T14:05:14.244Z
tags: java
editor: markdown
dateCreated: 2023-07-28T08:07:27.281Z
---

# JDK配置

## MacOS

* 查询已经安装的JDK

```shell
/usr/libexec/java_home -V
```

* 控制使用哪个JDK

安装及配置jenv
```shell
brew install jenv
eval "$(jenv init -)"
jenv add "$(/usr/libexec/java_home)"
jenv enable-plugin export
```

其中`eval "$(jenv init -)"`需要放在Shell的配置文件中。

使用jenv
```shell

jenv local 1.8
echo ${JAVA_HOME}
```