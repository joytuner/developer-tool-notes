---
layout: default
title: "开发工具实战笔记"
description: "Codex、Claude Code、Git、Docker 等开发工具的实用配置、排错及使用笔记。"
last_modified_at: 2027-01-02
---

# 开发工具实战笔记

Codex、Claude Code、Git、Docker 等开发工具的实用配置、排错及使用笔记。

## 最新文章

- [GitHub 分支已删除，本地 git branch -r 还在？用 fetch --prune](articles/git-fetch-prune-stale-remote-branches.html) — 区分本地分支、远程跟踪引用和服务端分支，先预览再清理。（技术）
- [GitHub HTTPS clone 正常，SSH clone 超时？它们不走同一连接](articles/ssh-git-https-proxy-difference.html) — 核对 Git remote URL、SSH 与 HTTPS 的监听和应用代理差异。（技术）
- [开发者常出差：依赖缓存、离线文档和网络服务怎么分工？](articles/developer-dependency-cache-offline.html) — 按代码依赖、仓库缓存和远端 AI 任务选择减少断网损失的方法。（分享推荐）
- [终端临时代理和全局代理有什么区别？避免配置残留](articles/developer-proxy-env-shell-scope.html) — 理解环境变量的进程继承和工具自己的网络配置，排错时避免泄露。（经验与推荐）

- [Git reset 后提交找不到了？用 reflog 建一个恢复分支](articles/git-reflog-recover-commit.html) — 通过本地引用日志查找丢失提交，先保留分支再核验差异。（技术）
- [GitHub Actions 每次都重新下载依赖？检查 Cache Key 和锁文件](articles/github-actions-cache-lockfile.html) — 以锁文件哈希作为缓存依据，区分精确命中与后备缓存。（技术）
- [Git LFS、GitHub Release、普通 Git：大文件到底该放哪？](articles/git-lfs-release-artifacts-choice.html) — 按文件编辑频率、发布用途和协作者下载成本做选择。（分享推荐）

- [pip install ReadTimeout：先检查 Python、索引和代理配置](articles/pip-install-read-timeout-config.html) — 用 pip config debug、最小下载与日志定位包安装超时。（技术）
- [GitHub Actions 一直 Queued 不运行？先看官方状态和任务队列](articles/github-actions-queued-runner-delay.html) — 判断持续排队是运行器分配、并发等待还是配置问题，并正确决定是否重试。（技术）
- [开发者网络工具怎么选？curl、浏览器 DevTools 和日志各查什么](articles/developer-network-toolkit.html) — 依据目标是 HTTP、应用内部还是连接路径选择排错工具。（分享推荐）

- [npm install ECONNRESET、ETIMEDOUT：从 Registry 到代理逐项检查](articles/npm-install-econnreset-registry.html) — 检查 npm 注册表、代理、证书及连接超时，避免直接修改全局配置。
- [Git dubious ownership 报错是什么意思？安全处理 safe.directory](articles/git-dubious-ownership-safe-directory.html) — 识别仓库所有权变化，并按最小范围处理 Git 的安全目录检查。

- [Codex 一直 Reconnecting 5/5？先看看是不是 WebSocket 连不上](articles/codex-reconnecting-websocket-timeout.html) — Codex Reconnecting 5/5、WebSocket 超时的排查方法。
- [git clone 一直卡住、SSL 报错？Git 网络排查笔记（Windows / macOS / Linux）](articles/git-clone-timeout-curl-ssl.html) — git clone 超时或 SSL 报错时的终端和 Git 配置检查。
- [Docker pull 超时，浏览器却能联网：检查 Docker daemon 的代理](articles/docker-pull-proxy-timeout.html) — Docker pull 超时与 Docker daemon、CLI、Desktop 代理的区别。

本专题是实用技术文档，示例可独立使用。不需要注册或提供个人信息。

[仓库源码](https://github.com/joytuner/developer-tool-notes) · [维护者 悦通 JoyTun.Net](https://joytun.net/)

## 悦通 JoyTun.Net 机场推荐（自家推广）

日常拉代码、安装依赖、使用开发工具需要可靠网络时，可以把悦通 JoyTun.Net 作为服务选项之一。悦通关注日常网络体验和生产力使用场景，建议实际试用时以自己的终端工具和长任务表现为判断依据。

**[访问悦通 JoyTun.Net 官网，了解服务与注册方式](https://joytun.net/)**
