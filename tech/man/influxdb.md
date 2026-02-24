---
title: InfluxDB
description: 
published: true
date: 2022-06-19T13:30:33.525Z
tags: handbook
editor: markdown
dateCreated: 2022-06-19T03:32:40.824Z
---

# 基本信息

## V1与V2
V1和V2存在比较大的差别，很多开源框架，如K6[^4]【也有第三方的对V2的支持[^3]】, Prometheus[^2]等，目前只支持1.x版本的InfluxDB。

V2加入了Organization及全新设计的V2版的API，加强了权限管理，并提供了更加方便的UI，整体而言更适合企业应用。但是遗憾的是，InfluxDB的Cluster支持的部分并不开源，只有商业版支持。

V1.8开始，InfluxDB支持Flux查询。


# 基本概念
## Orgnaization 与 Busket
Busket大体相当于数据库，同一个Busket里的所有数据，要求在留存时间配置上是一致的。

## Tags与Fields

Tag和Field的区别在于：
* Tag有索引，而Field没有[^1]。
* 每个独立的Tag的Value，都会产生独立的时序数据。所以离散度过高的Tag值，会严重影响性能。

## Series与Serial Key

Measurement，所有Tag的所有的值的每种组合，与每种Field的名字，一起构成了时序键（Serial Key）

## Point与Record

Point = (Serial Key, Field Value, Timestamp)

# 基本使用

## 环境准备

首先启动服务。之后就可以通过 http://localhost:8086/ 访问。

### {.tabset}
#### Docker Compose

```yml
version: '3'
services:
  influxdb:
    image: influxdb:2.2
    ports:
      - "8086:8086"
    environment:
      - INFLUXDB_DB=k6
      - DOCKER_INFLUXDB_INIT_MODE=setup
      - DOCKER_INFLUXDB_INIT_USERNAME=root
      - DOCKER_INFLUXDB_INIT_PASSWORD=password
      - DOCKER_INFLUXDB_INIT_ORG=hugo
      - DOCKER_INFLUXDB_INIT_BUCKET=bucket
      - DOCKER_INFLUXDB_INIT_ADMIN_TOKEN=secret_token
      - DOCKER_INFLUXD_SESSION_LENGTH=1440
    volumes:
      - ./tmp/influxdb:/var/lib/influxdb
```
#### Kube

可以参考：https://docs.influxdata.com/influxdb/v2.2/install/?t=Kubernetes

###

Influx自带的数据查询器并不十分便捷，可以同时搭建Grafana用于数据查询。

### {.tabset}
#### Docker Compose

```yml
version: '3'
services:
  grafana:
    image: grafana/grafana
    ports:
      - "3000:3000"
    environment:
      - GF_AUTH_ANONYMOUS_ORG_ROLE=Admin
      - GF_AUTH_ANONYMOUS_ENABLED=true
      - GF_AUTH_BASIC_ENABLED=false
      - INFLUXDB_API_TOKEN=#<generate token in influxDB and replace this>
      - INFLUXDB_ORG=hugo
      - INFLUXDB_DEFAULT_BUCKET=bucket
    volumes:
      - ./grafana/datasource.yaml:/etc/grafana/provisioning/datasources/datasource.yaml
```

#### Datasource配置
./grafana/datasource.yaml的内容[^5]是：
```yml
apiVersion: 1
datasources:
  - name: InfluxDB
    type: influxdb
    access: proxy
    url: http://influxdb:8086
    secureJsonData:
      token:  $INFLUXDB_API_TOKEN
    jsonData:
      version: Flux
      organization: $INFLUXDB_ORG
      defaultBucket: $INFLUXDB_DEFAULT_BUCKET
      tlsSkipVerify: true
```

## 参数配置

InfluxDB的UI需要登录，而默认的会话时间非常短。可以通过这个环境变量[^6]延长：

```shell
export INFLUXD_SESSION_LENGTH=60
```

## 插入数据

InfluxDB通过HTTP接口来插入数据。其官方提供的各种Library，也是通过HTTP接口来发送数据的。基本调用形式如下：

```bash
curl --request POST "http://localhost:8086/api/v2/write?org=hugo&bucket=git&precision=s" \
 --header "Authorization: Token <TOKEN>" \
 --data-raw "git_commit,author=hugo,project=reco files=1i,added=8i 1556896326"
```

其中，`git_commit`是measurement的名字，`author=hugo`和`project=reco`都是tag, `files=1i`和`added=8i`都是field。 最后的`1556896326`是时间戳。


# 引用
[^1]: https://docs.influxdata.com/influxdb/cloud/reference/key-concepts/data-elements/
[^2]: https://prometheus.io/docs/operating/integrations/#remote-endpoints-and-storage
[^3]: https://github.com/grafana/xk6-output-influxdb
[^4]: https://k6.io/docs/results-visualization/influxdb-+-grafana/
[^5]: https://grafana.com/docs/grafana/latest/datasources/influxdb/provision-influxdb/
[^6]: https://docs.influxdata.com/influxdb/v2.2/reference/config-options/#session-length
