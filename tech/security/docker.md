---
title: Docker使用安全基线
description: 
published: true
date: 2025-06-10T15:32:02.963Z
tags: security
editor: markdown
dateCreated: 2025-06-10T15:22:42.500Z
---

# Docker使用安全基线

## 主机配置

- 将`/var/lib/docker`挂载到独立的逻辑磁盘。
```shell
grep /var/lib/docker /etc/fstab
```
- Docker的守护进程需要root特权，需要确认加入到docker组的人员是受控的。
```shell
getent group docker
```

## Docker容器配置
- 确认日志级别为`info`
```shell
ps -ef | grep docker
```
- 确认Docker守护进程启用了TLS
```shell
ps -ef | grep docker
```
确认是否存在以下参数：
```shell
--tlsverify
--tlscacert
--tlscert
--tlskey
```
- 确认live restore已经启用（在守护进程终止时可以保持容器运行）
```
dockerd --live-restore
```
- 禁用临时申请特权
```
dockerd --no-new-privileges
```
- 禁用v1registry
```
dockerd --disable-legacy-registry
```
- 禁用Userland Proxy（当hairpin NAT可用时）
```
dockerd --userland-proxy=false
```
- 实验性功能不得在生产环境使用
```shell
docker version --format '{{ .Server.Experimental }}'
```

## 容器镜像与构建文件

- 使用容器专属的用户
```dockerfile
RUN useradd -d /home/username -m -s /bin/bash username
USER username
```
- 清理不需要的包
- 使用COPY而非ADD添加文件


## 容器运行时

- 使用AppArmor启动Dcoker服务
```shell
docker run --interactive --tty --security-opt="apparmor:PROFILENAME" centos 
/bin/bash
```
- 避免使用特权模式（会使cgroup控制器失效）
```shell
docker ps --quiet --all | xargs docker inspect --format '{{ .Id }}: Privileged={{ .HostConfig.Privileged }}'
```
- 禁止Mount主机的敏感目录
- 禁止运行ssh服务器（使用docker exec或docker attach与容器交互）
```shell
docker exec $INSTANCE_ID ps -el
```
- 禁止使用host网络
```shell
docker ps --quiet --all | xargs docker inspect --format '{{ .Id }}: NetworkMode={{ .HostConfig.NetworkMode }}'
```
- 限制内存使用量
```shell
docker ps --quiet --all | xargs docker inspect --format '{{ .Id }}: Memory={{ .HostConfig.Memory }}'
```
- 根文件系统只读化（使用--tmpfs设置可临时写的目录）
```shell
docker ps --quiet --all | xargs docker inspect --format '{{ .Id }}: ReadonlyRootfs={{ .HostConfig.ReadonlyRootfs }}'
```
推荐使用：
```shell
docker run --interactive --tty --read-only --tmpfs "/run" --tmpfs "/tmp" 
centos /bin/bash
```
- 【适用时】入口网络流量限定主机
```shell
docker ps --quiet | xargs docker inspect --format '{{ .Id }}: Ports={{ .NetworkSettings.Ports }}'
```
- 禁止与主机共享进程ID空间
```shell
docker ps --quiet --all | xargs docker inspect --format '{{ .Id }}: PidMode={{ .HostConfig.PidMode }}'
```
- 运行docker exec时，禁止附加 `--user` 参数

- 最大重试5次
```shell
docker run --detach --restart=on-failure:5 nginx
```
