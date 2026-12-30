---
layout: default
title: "Docker pull 超时，浏览器却能联网：检查 Docker daemon 的代理"
description: "Docker pull 超时与 Docker daemon、CLI、Desktop 代理的区别。"
---

# Docker pull 超时，浏览器却能联网：检查 Docker daemon 的代理

浏览器能访问网站，docker pull 一直超时，这很常见。Docker CLI 和负责拉镜像的 Docker daemon 并不是同一个网络进程，所以只给终端设置代理环境变量不一定有用。

## 先区分问题在哪一层

```bash
docker version
docker context show
docker info
docker pull hello-world
```

先用体积较小的公开镜像测试。如果本地 Docker daemon 连不上，先处理 Docker 服务本身；如果 daemon 正常连接但拉镜像失败，看具体报错是 DNS、TLS、认证、限流，还是超时。

Docker Desktop 用户优先在 Desktop 的 Settings 中检查代理配置。它与 Linux Docker Engine 的设置方式不同。

## Linux Docker Engine

如果确认网络环境需要 HTTP 代理，Docker 官方文档支持在 daemon.json 配置。例如下面是一个示例，地址必须换成你实际可用的代理。127.0.0.1 只有在代理与 daemon 位于同一主机且能访问时才有效。

```json
{
  "proxies": {
    "http-proxy": "http://127.0.0.1:7890",
    "https-proxy": "http://127.0.0.1:7890",
    "no-proxy": "localhost,127.0.0.1"
  }
}
```

不要覆盖已有 daemon.json：备份后把 proxies 字段合并进去。运行 systemd 的常规 Docker Engine，在确认没有关键容器任务进行时重启 Docker 服务：

```bash
sudo systemctl restart docker
docker info
docker pull hello-world
```

Rootless Docker 及 Docker Desktop 的配置方式不同；远程 Docker context 时需要在实际运行 daemon 的机器配置。不要把含密码的代理 URL 提交进代码库或镜像。

官方参考：[Docker daemon proxy](https://docs.docker.com/engine/daemon/proxy/)、[Docker CLI proxy](https://docs.docker.com/engine/cli/proxy/)。
