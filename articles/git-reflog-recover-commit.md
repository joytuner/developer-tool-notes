---
layout: default
title: "Git reset 后提交找不到了？用 reflog 建一个恢复分支"
description: "通过本地引用日志查找丢失提交，先保留分支再核验差异。"
date: 2027-01-01
last_modified_at: 2027-01-01
---

# Git reset 后提交找不到了？用 reflog 建一个恢复分支

误操作 reset 或切换分支之后，git log 里突然看不到刚才的提交，不等于对象已经删除。如果之前确实提交过，可以尝试本地 reflog。

## 找到误操作之前的提交

```bash
git status
git reflog --date=local
git show --stat HEAD@{2}
```

HEAD@{2}只是示例，实际位置看 reflog 的日期、动作说明及提交消息。不要照抄数字。找到可疑提交后，用 git show 预览，不先重置当前分支。

## 保留一个安全指针

```bash
git branch rescue-before-reset 你的提交SHA
git log --oneline rescue-before-reset -5
git diff --stat HEAD rescue-before-reset
```

替换“你的提交SHA”再执行。创建分支不改变当前工作区；确认内容后可以决定合并或挑选提交。如果改动从未 commit，reflog 不保证找得到。若已执行清理或对象过期，也可能恢复不了。先备份当前工作区，不要执行 git gc 或再次 hard reset。

## 参考与延伸

- [官方文档或技术标准](https://git-scm.com/docs/git-reflog)
- [GitHub Actions 每次都重新下载依赖？检查 Cache Key 和锁文件](https://joytuner.github.io/developer-tool-notes/articles/github-actions-cache-lockfile.html)
