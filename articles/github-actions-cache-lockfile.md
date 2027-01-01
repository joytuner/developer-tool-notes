---
layout: default
title: "GitHub Actions 每次都重新下载依赖？检查 Cache Key 和锁文件"
description: "以锁文件哈希作为缓存依据，区分精确命中与后备缓存。"
date: 2027-01-01
last_modified_at: 2027-01-01
---

# GitHub Actions 每次都重新下载依赖？检查 Cache Key 和锁文件

CI 日志每次显示下载数百个包，首先确认慢的是安装环节，而不是测试本身。GitHub Actions 的缓存需要同时满足范围和键；命中缓存也不意味着可跳过依赖校验。

## 检查缓存键

对于 npm 项目，缓存下载目录比直接缓存 node_modules 通常更容易适配不同环境。使用 setup-node 提供的 npm 缓存时，可按它的文档指定工作区锁文件；使用通用缓存步骤时，核心键可以包含 runner.os、Node 版本和 hashFiles('package-lock.json')。Monorepo 要使用实际锁文件路径。

## 检查日志与安装

在 action 日志找 cache hit、恢复键与保存记录。即使只命中旧的前缀缓存，仍执行 npm ci，确保最终依赖符合锁文件。首次成功运行之后再次执行，比较下载和安装耗时。没有锁文件的项目先决定包管理器和锁定策略。

不要将 .npmrc 中的 token 或任何凭据放入缓存路径；可访问仓库的用户可能获得某些缓存内容。

类似的安装耗时与缓存命中疑问见 [GitHub Community 的公开讨论](https://github.com/orgs/community/discussions/206346)。结论仍以自己的日志和官方缓存规则为准。

## 参考与延伸

- [官方文档或技术标准](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching)
- [Git LFS、GitHub Release、普通 Git：大文件到底该放哪？](https://joytuner.github.io/developer-tool-notes/articles/git-lfs-release-artifacts-choice.html)
