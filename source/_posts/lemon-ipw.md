---
title: 柠檬味 IPW：我糊了个分布式 ipw.cn 替代品
date: 2026-12-27 17:50:00
tags: LemonIPW
categories: 教程
---

ipw.cn 大家都用过，但中心化服务挂了就啥也查不了。  
于是我用 Go + Nuxt 4 写了套开源替代品 **Lemon IPW**，能自己部署，也欢迎大家丢闲置小鸡进来当节点。

在线体验：[nipw.cn](https://nipw.cn)  
拨测控制台：[boce.wsmdn.top](https://boce.wsmdn.top)  
仓库：[github.com/nomdn/ipw-cn](https://github.com/nomdn/ipw-cn)（GPL-3.0）

<img src="/img/lemon-ipw/lemon-ipw-og.png" width="85%">

---

## 整体长啥样

前后端分开，一共三块，想用哪块起哪块：

<img src="/img/lemon-ipw/architecture.jpg" width="95%">

| 目录 | 干嘛的 | 用的啥 |
| --- | --- | --- |
| `src/` | 后端探测节点，支持单/双栈、WS 反向接入、OTA | Go + Fiber v3 |
| `middleware-go/` | 轻量中间件，转发请求、注入 Key、限流 | Go + Fiber v3（API `8091` / WS `8092`） |
| `middleware-plus/` | 带界面的控制台，管节点、改配置、批量下发拨测 | Go + Fiber v3 + SQLite/MySQL/PG + Vue 3 |
| `frontend-ssr/` | 网页端，运行时从 `/nodes` 拉节点池 | Nuxt 4 + Element Plus |
| `serverless/` | 精简边缘函数和取 IP 接口 | EdgeOne / Cloudflare Workers |

---

## 都能查啥

### 本机 IP 和优先级

打开 [nipw.cn](https://nipw.cn) 直接出 IPv4 / IPv6 和是不是 IPv6 优先，不用点按钮：

<img src="/img/lemon-ipw/nipw-01-home.png" width="90%">

终端里懒得开浏览器的话直接 curl：

```bash
curl https://4.wsmdn.top
curl https://6.wsmdn.top
curl https://test.wsmdn.top
```

### IP 归属地（8 个源放一起比）

单个 IP 库经常各说各的，[nipw.cn/location](https://nipw.cn/location) 直接拉 LemonDB、B站、IP2Region、IP2Location、GeoCN、Maxmind、纯真、DB-IP 一起看，底下带地图：

<img src="/img/lemon-ipw/nipw-02-location.png" width="90%">

### ASN 查询

[nipw.cn/asn](https://nipw.cn/asn) 对照 4 套 ASN 库，顺带把 AS 名称、组织和 Abuse 邮箱列出来：

<img src="/img/lemon-ipw/nipw-03-asn.png" width="90%">

### 网站 IPv6 检测

[nipw.cn/ipv6webcheck](https://nipw.cn/ipv6webcheck) 对比 IPv4 / IPv6 的状态码、DNS、TCP、TTFB 和下载速度。  
点开「高级选项」还能**跳过重定向**看原始 3xx，或者填 `resolve` 强制解析提前测新源站：

<img src="/img/lemon-ipw/nipw-04-ipv6webcheck.png" width="90%">

### 多节点 DNS 和 DNSSEC

[nipw.cn/dns](https://nipw.cn/dns) 支持 `A / AAAA / CNAME / MX / NS / TXT / SRV / CAA / PTR` 九种记录多地并发查：

<img src="/img/lemon-ipw/nipw-06-dns.png" width="90%">

[nipw.cn/dnssec](https://nipw.cn/dnssec) 查 `DNSKEY / RRSIG / DS` 和验签结果。偶尔有个别运营商节点显示验证失败，多半是那个节点上游递归 DNS 没开校验，不是域名配错了：

<img src="/img/lemon-ipw/nipw-07-dnssec.png" width="90%">

### SSL 双栈检查

[nipw.cn/ssl](https://nipw.cn/ssl) 同时测 IPv4 和 IPv6 的证书状态、有效期、SAN、签发机构和 HTTP 版本，免得 v4 续好了 v6 还挂着老证书：

<img src="/img/lemon-ipw/nipw-08-ssl.png" width="90%">

### TCPing 和 Whois

服务器禁了 ICMP Ping 就去 [nipw.cn/tcping](https://nipw.cn/tcping)（v6 版在 `/ipv6tcping`），指定端口直接测丢包率和延迟：

<img src="/img/lemon-ipw/nipw-09-tcping.png" width="90%">

域名快到期或者转不出，去 [nipw.cn/whois](https://nipw.cn/whois) 看状态锁、注册商、到期时间和权威 NS（带 `www.` 也能直接查）：

<img src="/img/lemon-ipw/nipw-11-whois.png" width="90%">

---

## 怎么自己部署

**装一个后端节点**（先下再跑，别用管道直接 `| bash`，交互输入会乱）：

```bash
curl -fsSL https://raw.githubusercontent.com/nomdn/ipw-cn/main/install.sh -o install.sh && sudo bash install.sh
```

**把闲置 Linux 鸡贡献成公共节点**：

```bash
curl -fsSL https://raw.githubusercontent.com/nomdn/ipw-cn/main/contribute.sh -o contribute.sh && sudo bash contribute.sh
```

**一条 Docker 命令起控制台（middleware-plus）**：

```bash
docker run -d --name middleware-plus \
  -p 8080:8080 \
  -v middleware-plus-data:/app/data \
  ghcr.io/nomdn/ipw-cn/lemon-ipw-middleware-plus:latest
```

容器自带 Nginx，只露一个 `8080` 端口。浏览器打开按初始化向导走完就能用，节点列表还支持直接拖拽改顺序，前端会自动从 `/nodes` 拉，不用重新打包。

想看完整文档去仓库 `docs/` 目录，有问题直接提 Issue 或者发邮件 `iduhih777@outlook.com`。
