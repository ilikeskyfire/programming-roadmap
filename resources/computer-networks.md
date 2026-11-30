---
title: 计算机网络
slug: computer-networks
stage: 4
prerequisites: [python, operating-systems]
estimated_weeks: 8
tags: [网络, TCP/IP, HTTP, 协议]
---

# 计算机网络

> 目标：理解数据如何从一台机器到达另一台机器，能看懂协议、抓得了包、写得出 socket 程序。

## 一、学习目标

- 理解 OSI 与 TCP/IP 分层模型，以及每层的职责；
- 掌握 IP 地址、子网、路由、NAT 的基本原理；
- 理解 TCP 三次握手/四次挥手、可靠传输、流量与拥塞控制；
- 理解 HTTP/HTTPS、DNS、CDN 的工作过程；
- 能用 Wireshark 抓包分析，能写 TCP/UDP socket 程序；
- 能排查常见网络问题（DNS、连接超时、证书错误等）。

## 二、推荐学习顺序

| 阶段 | 内容 | 建议产出 |
| --- | --- | --- |
| 1. 体系结构 | 分层模型、封装与解封装、性能指标 | 画出一次网页访问的完整链路 |
| 2. 应用层 | HTTP/HTTPS、DNS、邮件、CDN | 用 curl 观察请求响应头 |
| 3. 传输层 | UDP、TCP 连接管理、可靠传输、拥塞控制 | 手画三次握手/四次挥手 |
| 4. 网络层 | IPv4/IPv6、子网划分、路由、NAT、ICMP | 完成子网划分练习 |
| 5. 链路层与安全 | 以太网、ARP、交换机、TLS、常见攻击 | Wireshark 抓包分析 |
| 6. 编程实践 | Socket 编程、简易 HTTP 服务 | 实现 echo server 与静态文件服务器 |

## 三、核心资源

| 资源 | 类型 | 语言 | 难度 | 费用 | 链接 | 说明 |
| --- | --- | --- | --- | --- | --- | --- |
| 哈工大《计算机网络》（李全龙） | 视频课 | 中文 | 入门→进阶 | 免费 | https://www.icourse163.org/course/HIT-154005 | 国家精品课，体系完整，配有 Socket 编程内容 |
| 《计算机网络：自顶向下方法》（Kurose & Ross） | 教材 | 中文/英文 | 入门→进阶 | 付费 | 各大书店 | 国际经典，从应用层往下讲，最适合自学 |
| 谢希仁《计算机网络（第 8 版）》 | 教材 | 中文 | 入门→进阶 | 付费 | 各大书店 | 国内考研 408 常用，概念严谨 |
| Stanford CS144 | 视频课 + Labs | 英文 | 进阶 | 免费 | https://cs144.github.io/ | 动手实现 TCP，理解最深刻 |
| 《图解 HTTP》（上野宣） | 书籍 | 中文 | 入门 | 付费 | 各大书店 | 快速建立 HTTP 直觉，适合 Web 开发前读 |
| 《图解 TCP/IP》（竹下隆史） | 书籍 | 中文 | 入门 | 付费 | 各大书店 | 图文讲协议，通俗易懂 |
| Beej's Guide to Network Programming | 在线教程 | 英文 | 进阶 | 免费 | https://beej.us/guide/bgnet/ | Socket 编程经典指南，C 语言 |
| 计算机网络微课堂（湖科大教书匠） | 视频课 | 中文 | 入门 | 免费 | https://search.bilibili.com/all?keyword=计算机网络微课堂 | 动画讲解，通俗，适合零基础补概念 |
| Wireshark | 工具 | 中/英 | 实践 | 免费 | https://www.wireshark.org/ | 抓包分析必备，配合任意课程使用 |

## 四、动手实践

- 用 `curl -v` / 浏览器开发者工具观察请求与响应头。
- 用 Wireshark 抓一次 DNS 查询、TCP 握手、HTTP 请求。
- 用 Python `socket` 写 TCP echo server 与客户端。
- 用 Python 写一个返回静态文件的迷你 HTTP 服务器。
- 用 `ping`、`traceroute`、`dig`、`netstat`/`ss` 排查本机网络。

## 五、阶段检验项目

1. **抓包报告**：完整分析一次 HTTPS 访问（DNS → TCP → TLS → HTTP）。
2. **Socket 编程**：实现支持多客户端的 echo 服务（线程或 select）。
3. **迷你 HTTP 服务器**：支持 GET、静态文件、404、简单日志。
4. **子网划分练习**：给定网段完成 10 道子网划分题。
5. **排障清单**：整理「网站打不开」的 10 种原因与排查命令。

## 六、学习建议

- **自顶向下学**：先从 HTTP 这种看得见的东西入手，再往下钻，不容易劝退。
- **抓包验证**：每个协议都抓一次真实流量，比背字段有效得多。
- **结合开发**：学完 HTTP 后回看你用的 Web 框架，理解路由、Header、状态码。
- **先懂流程再记细节**：三次握手、四次挥手要能自己画出状态变化。
