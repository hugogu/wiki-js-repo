---
title: Docker Command
description: Docker常见命令
published: true
date: 2023-04-26T12:20:29.384Z
tags: docker, manual
editor: markdown
dateCreated: 2022-02-26T14:20:58.493Z
---

# 运行

### {.tabset}

#### 从镜像运行Bash
从Image运行一个Bash。一般可以用于Image内部探查。

```shell
docker run --rm -it --entrypoint bash httpd:2.4.52
```
:bell: --rm: 用后即弃。

#### 从容器运行

```shell
docker exec -it container-name bash
```

# 更新

### {.tabset}

#### 更新Image

```shell
docker-compose pull
```

#### 使用新的Image重新生成Container

```shell
docker-compose up -d
```

#### 重启现有的Container（不更新Image）

```shell
docker-compose restart
```

# 常用应用

### {.tabset}

#### Postgres


```shell
docker run -d \
	--name local-postgres \
  -p 5432:5432 \
  -e POSTGRES_DB=database_name \
	-e POSTGRES_PASSWORD=mysecretpassword \
	postgres:15.1
```


# 文件传输

### {.tabset}
#### 传入容器

:bell: 注意：本命令上传的目标路径一般是Volume。否则数据上传后，容器一但重建，数据即丢失。

```shell
docker cp uploads blog-wordpress:/var/www/html/wp-content
```


