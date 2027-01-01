---
layout: default
title: "GitHub Actions 一直 Queued 不运行？先看官方状态和任务队列"
description: "判断持续排队是运行器分配、并发等待还是配置问题，并正确决定是否重试。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# GitHub Actions 一直 Queued 不运行？先看官方状态和任务队列

GitHub Actions 运行几十分钟还是 Queued，构建日志一片空白？先别急着删工作流或反复推空提交。排队可能发生在运行器分配、仓库并发控制或等待审核等不同阶段。

## 第一步先看 GitHub 状态页

2026 年 12 月 30 日 UTC，GitHub 官方 [确认 Actions 运行器启动延迟](https://www.githubstatus.com/incidents/7tc25rmr251l)，称积压影响任务分配；12 月 31 日 00:19 UTC 标记已解决。这个案例说明整个服务的排队问题也会影响 Pages，不应仅凭 Queued 状态判断仓库错误或账号被封。以后遇到类似问题，以当时状态页为准。

## 第二步区分三种情况

- Queued 且还没有产生 job 日志：先检查运行器是否正常分配、平台公告与工作流所需标签。
- Pending 或显示等待其他运行结束：查看 concurrency group 是否已有任务运行。
- In progress 有步骤日志：再定位依赖安装、构建命令、权限或部署错误。

有 GitHub CLI 且已获仓库权限时，可查看任务列表：

```bash
gh run list --limit 5
gh run view RUN_ID
```

替换 RUN_ID 为实际编号。如果官方仍有故障，保留一个代表性任务观察，避免批量取消重试。服务恢复后，若旧任务长期仍无进展，再根据实际状态决定是否重跑。不要用额外账号绕过限流。

参考：[GitHub Actions 故障排查](https://docs.github.com/en/actions/how-tos/troubleshoot-workflows)、[并发控制说明](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency)。
