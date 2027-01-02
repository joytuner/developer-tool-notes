---
layout: default
title: "GitHub HTTPS clone 正常，SSH clone 超时？它们不走同一连接"
description: "核对 Git remote URL、SSH 与 HTTPS 的监听和应用代理差异。"
date: 2027-01-02
last_modified_at: 2027-01-02
---

# GitHub HTTPS clone 正常，SSH clone 超时？它们不走同一连接

同一个 GitHub 仓库，HTTPS 可拉取而 SSH 卡住并不稀奇。它们通常使用不同协议、端口、认证方式和代理配置。

## 查看自己仓库的远端

```bash
git remote get-url origin
ssh -T -o ConnectTimeout=10 git@github.com
```

第一条只读显示现有 remote（可能含凭据，禁止原样公开）。第二条通过 GitHub 官方 SSH 测试确认连接与认证；它可能以非零退出码结束，但也可能明确显示身份认证成功且不提供 shell。第一次遇到主机密钥提示，应从 GitHub 官方指纹文档独立核实。

如果 HTTPS 正常但 SSH 连接超时，先确认所在网络是否允许该连接，而不是改 SSH 密钥。若提示 Permission denied (publickey)，则进入身份验证层。办公网络由管理员决定允许的协议，不规避既有政策。

需要切换方式时先保证有权限、符合组织规则、且记下旧 remote。参考 [GitHub 测试 SSH 连接](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection) 与 [SSH 公钥失败](https://docs.joytun.net/cloud-vps-guide/articles/ssh-permission-denied-publickey.html)。
