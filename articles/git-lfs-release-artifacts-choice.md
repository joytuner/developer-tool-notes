---
layout: default
title: "Git LFS、GitHub Release、普通 Git：大文件到底该放哪？"
description: "按文件编辑频率、发布用途和协作者下载成本做选择。"
date: 2027-01-01
last_modified_at: 2027-01-01
---

# Git LFS、GitHub Release、普通 Git：大文件到底该放哪？

视频、模型权重、游戏素材和打包产物都属于大文件，但它们不一定该用同一种工具。把所有文件直接塞进 Git 历史，最后新同事每次 clone 都要承担历史体积。

## 三类实际用途

- 源代码、文本配置、少量小图片：通常使用普通 Git，容易 diff 和审查。
- 必须随版本变化的二进制素材：评估 Git LFS。Git 保存指针，用户需要能访问对应 LFS 对象；检查存储与下载配额。
- 可由源码重新构建的可执行包：使用 Release 附件或专用制品存储更清楚。别每次构建把生成目录写到 main。

如果某个文件已经进入历史，仅加 .gitignore 不会把它从旧提交移除。不要擅自改写共享历史；先看组织备份、标签和协作分支。

实际选择时记录四项：最大文件尺寸、更新频率、必须保留的历史版本、每月下载量。最后让一台新环境完成干净 clone 和构建，检查缺文件问题。

## 参考与延伸

- [官方文档或技术标准](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage)
- [Git reset 后提交找不到了？用 reflog 建一个恢复分支](https://joytuner.github.io/developer-tool-notes/articles/git-reflog-recover-commit.html)
