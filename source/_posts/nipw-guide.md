---
title: nipw.cn 主站怎么用：常用功能速查
date: 2026-12-27 17:52:00
tags: LemonIPW
categories: 教程
---

上篇聊了项目本身，这篇只讲怎么用 [nipw.cn](https://nipw.cn) 主站。不用注册，打开就能查。

---

## 先看你打算查啥

| 想干嘛 | 直接点 |
| --- | --- |
| 看看自己 IP 是啥、走 v4 还是 v6 | [首页](https://nipw.cn/) |
| 查某个 IP 在哪、哪个运营商 | [IPv6/IPv4 地址查询](https://nipw.cn/location) |
| 查 IP 的 ASN、组织、Abuse 邮箱 | [ASN 查询](https://nipw.cn/asn) |
| 测网站支不支持 IPv6 | [IPv6 网站检测](https://nipw.cn/ipv6webcheck) |
| 多地区测网站 IPv6 / IPv4 速度 | [IPv6 网站测速](https://nipw.cn/ipv6speedtest) / [IPv4 测速](https://nipw.cn/speedtest) |
| 看域名解析全国各地生没生效 | [DNS 解析](https://nipw.cn/dns) |
| 查 DNSSEC 验签通没通 | [DNSSEC 查询](https://nipw.cn/dnssec) |
| 查 SSL 证书过期没、SAN 全不全 | [SSL 检查](https://nipw.cn/ssl) |
| 禁 Ping 了想测端口通不通 | [IPv4 TCPing](https://nipw.cn/tcping) / [IPv6 TCPing](https://nipw.cn/ipv6tcping) |
| 查域名注册商、到期时间、状态锁 | [Whois 查询](https://nipw.cn/whois) |
| 网页远程截个图 | [网站截图](https://nipw.cn/screenshot) |

顶栏放了最常用的 6 个，剩下的在「更多」下拉菜单里，右上角能切深浅色。

---

## 常用页面怎么操作

### 1. 查自己 IP / 命令行 curl

打开首页自动出当前出口 IPv4、IPv6 和优先级提示，点 IP 旁边的「查询归属地」直接跳转：

<img src="/img/lemon-ipw/nipw-01-home.png" width="90%">

在服务器上用 curl 更省事：

```bash
curl https://4.wsmdn.top     # 只拿 IPv4
curl https://6.wsmdn.top     # 只拿 IPv6
curl https://test.wsmdn.top  # 看访问优先级
```

### 2. 查 IP 归属地（别只信一个库）

去 `/location` 输入 IPv4 或 IPv6 点「查询」。也可以直接拼 URL，比如 `https://nipw.cn/location?ip=223.5.5.5`。

8 个库放一起对照，哪个结果占多数一般哪个更靠谱，下面还有地图能大概看位置：

<img src="/img/lemon-ipw/nipw-02-location.png" width="90%">

### 3. 测网站 IPv6 和多地测速

先去 `/ipv6webcheck` 填域名点「开始测试」。重点看 IPv4 和 IPv6 两列的 **HTTP/HTTPS 状态码**和**分段耗时**，最后会给结论和能挂页脚的 SVG 徽标代码：

<img src="/img/lemon-ipw/nipw-04-ipv6webcheck.png" width="90%">

通了再去 `/ipv6speedtest` 看不同省份、运营商的真实打开速度。如果表格右边「网页大小 / 下载速度」在窄屏被挡住，往右滑一下就行：

<img src="/img/lemon-ipw/nipw-05-ipv6speedtest.png" width="90%">

> 偶尔有单个节点一直转圈或者报 `network is unreachable`，基本是那个节点线路问题，看其他同运营商节点就行。

### 4. 查 DNS 解析和 SSL 证书

改完解析去 `/dns`，下拉框选记录类型（A / AAAA / CNAME / MX / NS / TXT / SRV / CAA / PTR），能一次看十几个节点的解析值和剩余 TTL：

<img src="/img/lemon-ipw/nipw-06-dns.png" width="90%">

证书续签完去 `/ssl`，IPv4 和 IPv6 放一起查，防止只给 v4 换了证书、v6 还在用老的：

<img src="/img/lemon-ipw/nipw-08-ssl.png" width="90%">

### 5. 测端口连通性和查 Whois

服务器禁 ICMP Ping 时用 `/tcping` 或 `/ipv6tcping`，填域名/IP 和端口（不填默认 `80`），看丢包率和平均延迟：

<img src="/img/lemon-ipw/nipw-10-ipv6tcping.png" width="90%">

查域名到期时间和转移锁去 `/whois`，带 `www.` 的域名也能直接输，程序会自动裁成根域再查：

<img src="/img/lemon-ipw/nipw-11-whois.png" width="90%">

---

## 「高级选项」三个好用开关

网站检测、测速、SSL、DNS、TCPing、Whois 输入框底下都有一个 **`▸ 高级选项`**，平常用不着，排障的时候很管用：

<img src="/img/lemon-ipw/nipw-advanced-options.png" width="90%">

1. **跳过重定向**：勾上后停在原始 `3xx` 响应，查跳转死循环、看 `Location` 跳哪去了。
2. **自定义 DNS（`dns` / `dns4` / `dns6`）**：填 `1.1.1.1:53` 或 `doh.pub` 之类（逗号隔开），绕开默认缓存看刚改的解析。
3. **强制解析（`resolve` / `resolve4` / `resolve6`）**：按 `example.com:1.2.3.4` 写法填，**不用动线上 DNS**，直接拿新源站测页面和证书。

> 红虚线框里的 `IPv4` / `IPv6` 两列用来单独覆盖某一栈的 DNS 或强制解析，不填就用上面的通用项。

---

## 几个常见问题

- **为什么不同 IP 库定位的城市不一样？**  
  各家更新周期不一样，Anycast IP 尤其容易漂。看国家/运营商和 `/asn` 一般比看具体哪个区准。
- **TCPing 通了，网页还是打不开？**  
  TCPing 只管端口通不通。接着去 `/ssl` 或 `/ipv6webcheck` 看 HTTP 状态码和证书。
- **Whois 里注册人和邮箱是空的？**  
  现在大部分域名都默认开了隐私保护，到期时间、状态锁和 NS 正常能看到就行。
