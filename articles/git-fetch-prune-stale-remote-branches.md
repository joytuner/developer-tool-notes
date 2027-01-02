---
layout: default
title: "GitHub 分支已删除，本地 git branch -r 还在？用 fetch --prune"
description: "区分本地分支、远程跟踪引用和服务端分支，先预览再清理。"
date: 2027-01-02
last_modified_at: 2027-01-02
---

# GitHub 分支已删除，本地 git branch -r 还在？用 fetch --prune

在 GitHub 删除了某个分支，本地 `git branch -r` 仍显示 origin/feature-old。它是 Git 本地保存的远程跟踪引用，不是实时服务器列表。

```bash
git remote -v
git branch -r
git fetch --dry-run --prune origin
```

先确认 origin 指向正确仓库，dry-run 预览将更新或清理的引用。若确认是在自己的正常工作区，只执行：

```bash
git fetch --prune origin
git branch -r
```

它会按配置的 fetch refspec 对远程跟踪引用进行清理，不等同于删除自己的本地分支。若设置了特殊 tag refspec，prune 范围也可能包含标签，事先读配置 `git config --get-all remote.origin.fetch`。

如果本地分支已经没有 upstream，`git branch -vv` 会帮助确认状态。不要因为显示 gone 就强制删除未合并工作。先检查 diff、提交关系和备份。

参考 [Git fetch 文档](https://git-scm.com/docs/git-fetch)，以及 [reflog 恢复提交](https://docs.joytun.net/developer-tool-notes/articles/git-reflog-recover-commit.html)。
