---
title: kubectl 命令
description: 
published: true
date: 2023-02-20T03:10:23.727Z
tags: 
editor: markdown
dateCreated: 2023-02-17T08:57:59.655Z
---

# 环境

## GCP

### Installation

[Install Auth Plugin](https://cloud.google.com/blog/products/containers-kubernetes/kubectl-auth-changes-in-gke).

```bash
gcloud components install gke-gcloud-auth-plugin
gcloud container clusters list
gcloud container clusters get-credentials platform-preprod-sg --zone asia-southeast1
```

```bash
kubectl config get-contexts
```

```bash
kubectl config current-context
```

```bash
kubectl config use-context
```




## Config

## [From Docker-Compose](https://kubernetes.io/zh-cn/docs/tasks/configure-pod-container/translate-compose-kubernetes/)

```bash
curl -L https://github.com/kubernetes/kompose/releases/download/v1.26.0/kompose-darwin-amd64 -o kompose
chmod +x kompose
sudo mv ./kompose /usr/local/bin/kompose
```

## Service

```bash
kubectl get svc
```

 Will get
 ```log
 NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.67.38.1   <none>        443/TCP   2y77d
 ```
 
 
 ### Port forwarding
 
 ```bash
 kubectl -n staging port-forward service/approval-service 9090:9090
 ```
 