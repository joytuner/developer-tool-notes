---
layout: default
title: "git clone 一直卡住、SSL 报错？Git 网络排查笔记（Windows / macOS / Linux）"
description: "git clone 超时或 SSL 报错时的终端和 Git 配置检查。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# git clone 一直卡住、SSL 报错？Git 网络排查笔记（Windows / macOS / Linux）

浏览器打开 GitHub 没问题，但终端执行 git clone 就卡住？先不要全局关掉 SSL 校验，也别上来就重装 Git。很多问题出在终端配置跟浏览器不是同一套。

## 先用轻量命令

```bash
git --version
git ls-remote https://github.com/git/git.git HEAD
git config --show-origin --get-regexp '^http\..*proxy$'
```

最后一条检查 Git 的 HTTP 代理相关配置。如果没有匹配项，Git 可能返回退出码 1，这是正常的；也要考虑环境变量。不要将含有代理用户名密码的输出贴到公共论坛。

如果 ls-remote 正常但 clone 不正常，至少说明基本访问路径有机会工作。下一步可以看大文件传输、服务端限制或者长连接稳定性，而不是一味改 DNS。

## HTTP/2 连接异常时怎样做对照？

如果日志指向 HTTP/2 问题，可以临时对这一条命令指定 HTTP/1.1：

```bash
git -c http.version=HTTP/1.1 ls-remote https://github.com/git/git.git HEAD
```

只影响这次命令，不会把全局配置写乱。如果这次有响应但默认方式反复失败，记录两次结果再进一步检查网络设备、代理和 Git / libcurl 版本。

## 别关闭证书校验

遇到 SSL certificate problem，先检查系统时间、可信 CA、公司代理证书是否按管理员指引配置。不要把 `http.sslVerify=false` 当作长期解决办法，否则会失去正常的证书身份校验。

GitHub 有一份[连接故障说明](https://docs.github.com/en/get-started/using-github/troubleshooting-connectivity-problems)，Git 的 [git-config 文档](https://git-scm.com/docs/git-config) 也可以核对配置项。

## 开发网络服务推荐：悦通 JoyTun.Net（自家推广）

如果 git clone、拉取依赖与日常技术资料访问长期受网络质量影响，悦通 JoyTun.Net 可以作为比较网络服务时的一个选择。对于开发者，选机场除了看套餐和流量，更要考虑自己的宽带环境、终端配置、持续传输以及连接的实际表现。

悦通面向日常网络与开发生产力场景；具体线路及支持情况以服务信息为准。先把证书或 Git 配置问题处理好，再比较服务，不必为本地配置错误额外付费。

**[前往悦通 JoyTun.Net 官网](https://joytun.net/)**
