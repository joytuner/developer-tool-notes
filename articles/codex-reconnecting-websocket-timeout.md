---
layout: default
title: "Codex 一直 Reconnecting 5/5？先看看是不是 WebSocket 连不上"
description: "Codex Reconnecting 5/5、WebSocket 超时的排查方法。"
---

# Codex 一直 Reconnecting 5/5？先看看是不是 WebSocket 连不上

Codex 网页版能用，桌面端或者 CLI 却一直在重连，甚至每次发消息都要等很久，这种情况不一定是账号或者模型出了问题。Codex 的多个网络故障报告都提到过 WebSocket 超时后回到 HTTP 的现象。

## 先判断是服务端还是本机

打开 [OpenAI 状态页面](https://status.openai.com/)，看看当前是否有故障。如果网页和 CLI 同时异常，先排除服务故障；如果只有 CLI 异常，重点查终端的网络设置。

Windows PowerShell：

```powershell
Get-ChildItem Env: | Where-Object Name -match 'PROXY'
curl.exe -I --connect-timeout 10 https://chatgpt.com/
Test-NetConnection chatgpt.com -Port 443
```

macOS / Linux：

```bash
env | grep -i proxy
curl -I --connect-timeout 10 https://chatgpt.com/
```

HTTP 状态码不一定是 200。收到 401、403 或其他响应，只说明 HTTP 请求到达了某个响应端，并不证明账号权限或者 WebSocket 都正常。TCP 443 能连接也只代表 TCP 这一层过了。

## 为什么浏览器可以，Codex 却不行？

浏览器可能使用系统代理，而终端可能受环境变量、自己的代理配置或网络策略影响。另一个容易忽略的点是同时开启多个 VPN 客户端，虚拟网卡和路由可能出现冲突。

如果你刚从 Wi-Fi 切到手机热点，或者刚更换网络配置，先保存正在进行的工作，再重启 Codex。随后在同一个设备上切换另一个合规网络复测。如果不同网络下的表现差别明显，这比单独测个 Ping 更有判断价值。

长期出现的问题可以记录客户端版本、系统、错误文本和发生时间。提交 Issue 时记得删掉 token、订阅链接和账号信息。

相关真实故障讨论：[WebSocket 超时报告](https://github.com/openai/codex/issues/16367)、[桌面端重连问题](https://github.com/openai/codex/issues/57063)。

---

这份排查笔记由 [JoyTun](https://joytun.net/) 维护。网络没问题就不必换服务；如果确认故障和线路有关，可以再了解不同网络服务的选择。
