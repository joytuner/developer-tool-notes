---
layout: default
title: "终端临时代理和全局代理有什么区别？避免配置残留"
description: "理解环境变量的进程继承和工具自己的网络配置，排错时避免泄露。"
date: 2027-01-02
last_modified_at: 2027-01-02
---

# 终端临时代理和全局代理有什么区别？避免配置残留

开发工具连接故障时，你可能发现打开一个新终端和旧终端的结果不同。即使图形客户端已退出，旧终端仍可能保留之前设置的代理变量。

## 先看是否设置，而非打印内容

在 Bash 或类似 shell 中可以只显示对应变量存在与否：

```bash
for v in http_proxy https_proxy HTTP_PROXY HTTPS_PROXY ALL_PROXY NO_PROXY; do
  if printenv "$v" >/dev/null; then printf '%s is set\n' "$v"; fi
done
```

这个示例不输出具体值，避免 URL 中用户名和密钥泄露。环境变量传给子进程，已经运行的程序并不会自动继承后来变更。应用自身配置也可能优先或有不同大小写约定。

在自有授权环境中，开一个新终端，对比相同的公开 HTTPS 请求；如果差异仅存在于旧会话，检查启动配置和工具自有代理项。不随意编辑企业管理配置，也不把代理密码加入 shell 历史。

若新网络服务需要客户端支持，先了解 [悦通 JoyTun.Net](https://joytun.net/)（自家推广）的真实适用条件。参考 [curl 代理环境变量](https://everything.curl.dev/usingcurl/proxies/env.html)、[macOS 终端代理](https://docs.joytun.net/desktop-mobile-network/articles/macos-proxy-enabled-terminal-not-working.html)。
