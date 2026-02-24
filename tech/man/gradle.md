---
title: Gradle使用参考
description: 
published: true
date: 2022-06-11T07:56:43.981Z
tags: gradle
editor: markdown
dateCreated: 2022-06-11T07:56:40.312Z
---

# Kotlin DSL

## JVM参数

有两种配置模式：

### {.tabset}
#### 按Task

```kotlin
    tasks {
        compileKotlin {
            kotlinOptions.jvmTarget = "11"
        }
        compileTestKotlin {
            kotlinOptions.jvmTarget = "11"
        }
    }
```
#### 按Task类型
考虑到`compileKotlin`和`compileTestKotlin`，都是`KotlinCompile`类型的Task，可以合并成：
```kotlin
    tasks.withType<KotlinCompile> {
        kotlinOptions {
            jvmTarget = "11"
        }
    }
```


