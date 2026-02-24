---
title: Docker
description: 解决的问题与模式
published: true
date: 2022-02-26T12:53:00.987Z
tags: docker
editor: markdown
dateCreated: 2022-02-23T01:18:55.402Z
---

# 环境
# 网络
# 存储
Docker的Named Volume并不支持自定义存储位置。早在2016年，就有人提出过这个问题[^1]，但是被驳回了，其中一个[回复](https://github.com/moby/moby/issues/19990#issuecomment-442846650)解释得比较详细：
> The "storage location" of the volume should be considered an implementation detail, and although that location is not a secret (it's in /var/lib/docker/volumes/\<name-of-volume>), these paths are not a "public API", and thus can change in future. Interacting with those files directly from the host "works", but doing so could potentially interfere with the docker daemon (e.g. lead to a "filesystem in use" if another process is using those files, which can cause docker failing to remove a volume).

## FAQ

1. **在一个系统上生成的Docker Volume，能直接在另一个系统上用吗？** 
可以。

1. **Dokcerfile中的Image版本号可以直接升级吗？**
如果Image本身是无状态的，而且数据是兼容的。一般是可以直接升级的。

1. **Image和Container的本质区别是么？**
Container是Image的实例。Image的每次运行就是一个Container。

1. **在Container中可以修改Image中的文件吗？**
可以，但是重启就没了，不会回写到Image上。这也是为什么需要Volume。另外，先想一想你为什么要在Container中修改Image中的文件？

1. **Container需要备份吗？**
不需要。需要把需要备份的数据放在Volume里。以便Container可以被随时创建与销毁而不需要担心数据丢失或破坏。

1. **Container应该有状态吗？**
好问题。可以参考这篇 [Stateless vs Stateful Containers: What's the Difference and Why Does It Matter?](https://www.contino.io/insights/stateless-vs-stateful-containers-whats-the-difference-and-why-does-it-matter)


[^1]: [[feature] Allow for named volumes to specify host mount point](https://github.com/moby/moby/issues/19990#)