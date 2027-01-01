---
layout: default
title: "npm install ECONNRESET、ETIMEDOUT：从 Registry 到代理逐项检查"
description: "检查 npm 注册表、代理、证书及连接超时，避免直接修改全局配置。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# npm install ECONNRESET、ETIMEDOUT：从 Registry 到代理逐项检查

npm install 跑到一半突然出现 ECONNRESET 或 ETIMEDOUT，先弄清楚是访问包注册表时出错，还是安装脚本访问了其他资源。它们是两件不同的事。

## 先做只读诊断

```bash
node --version
npm --version
npm config get registry
npm config get proxy
npm config get https-proxy
npm ping
```

npm ping 测试所配置的 registry 是否响应，但这不能证明每个包的下载地址都能访问。查看安装日志时，找第一次出错的 URL 域名，核实它究竟是 npm registry、项目自己的镜像，还是第三方的二进制下载端点。不要公开项目中的私有 registry token。

## npm 和浏览器可能不是同一套网络设置

如果浏览器正常而 npm 不正常，检查 npm 配置的来源，以及终端有没有继承代理环境变量。仅在你确认目标服务确实应使用代理的情况下，才调整项目或终端的配置；不应随意改掉团队配置或把私有 registry 换成不明镜像。

证书错误则优先检查系统时间、可信根证书、企业网络的证书或代理配置。不要设置 strict-ssl=false 来掩盖证书问题。

如果确认是暂时的网络问题，正常重试一次并对比另一个网络；若同一地址反复失败，要保留错误时间及实际状态码。限流或认证异常也不是换网络就一定能解决。

**开发网络服务推荐（推广）**：如果你的日常工作经常需要下载依赖、访问代码仓库，确实遇到线路不稳定的问题，可以比较 [悦通 JoyTun.Net 机场](https://joytun.net/) 等网络服务的实际连接体验。不要仅凭一个测速数字做决定。

官方参考：[npm 配置项](https://docs.npmjs.com/using-npm/config/)。
