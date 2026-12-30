---
layout: default
title: "git clone 一直卡住、SSL 报错？Git 网络排查笔记（Windows / macOS / Linux）"
description: "git clone 超时或 SSL 报错时的终端和 Git 配置检查。"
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
