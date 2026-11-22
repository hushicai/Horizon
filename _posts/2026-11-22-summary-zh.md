---
layout: default
title: "Horizon Summary: 2026-11-22 (ZH)"
date: 2026-11-22
lang: zh
---

> 从 65 条内容中筛选出 3 条重要资讯。

---

**AI 技术与实践**
1. [Muru AI 辅助 Rust 服务器](#item-ai-tech-1) ⭐️ 8.0/10

**科技新闻**
1. [GPGME 漏洞影响 2.3.0 之前版本](#item-tech-news-1) ⭐️ 8.0/10
2. [微软发布 Windows RDMA over USB4 开发者预览](#item-tech-news-2) ⭐️ 8.0/10

---

## AI 技术与实践

<a id="item-ai-tech-1"></a>
### [Muru AI 辅助 Rust 服务器](https://simonwillison.net/2026/Nov/21/muru/) ⭐️ 8.0/10

Muru 是一个由 AI 辅助的 Rust 实现的 ASGI/WSGI Python Web 服务器，旨在提供生产级的稳定性、零停机发布、细粒度伸缩和内置可观测性。该项目通过一系列近期技术博文详细阐述了其架构、部署、调试和运维实践，属于交付生态层。

rss · Simon Willison · 11月21日 23:56

**「实现方法」** 作者使用 Rust 编写服务器核心，结合 AI 生成和审查代码，实现零停机发布、基于 worker telemetry 的自动伸缩、容器友好式多租户、内置跟踪栏和 HTTPS 开发支持等关键特性，区别于传统 WSGI/ASGI 服务器的重启或手动扩展方式。

**「工程要点」** 适合需要高性能、零停机、细粒度伸缩和容器化部署的 Python Web 服务；在拥有 Rust 基础并能接受 AI 生成代码质量管理的团队中可尝试，但需注意学习成本和代码审查的额外开销。

**标签**: `#rust`, `#asgi`, `#wsgi`, `#scaling`, `#observability`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [GPGME 漏洞影响 2.3.0 之前版本](https://lists.gnupg.org/pipermail/gnupg-announce/2026q4/000517.html) ⭐️ 8.0/10

Horizon 报告称，GnuPG Made Easy（GPGME）在 2.3.0 之前的所有版本中存在漏洞，并被关联到远程代码执行风险。该漏洞影响 GitLab、Samba、Flatpak 以及许多邮件和 XMPP 客户端。相关人员说，他们在 2026 年 11 月 12 日通知 GitLab，最初计划于 2026 年 11 月 25 日进行协调披露，但由于 GitLab 因 Ruby2Shell 漏洞而提前更新，GPGME 漏洞也于 2026 年 11 月 20 日披露。

hackernews · gdgghhhhh · 11月21日 08:32 · [社区讨论](https://news.ycombinator.com/item?id=50587208)

**「GPGME 安全漏洞影响」** GPGME 版本低于 2.3.0 存在漏洞，第一个修复版本是 GPGME 2.3.1，已于本周发布。

**「影响与处置」** 因此，使用 GPGME 低于 2.3.0 的软件，无论以共享库、DLL 还是静态链接形式出现，都可能受影响。GitLab 支持签名提交，相关路径的代码执行风险因此变得非常严重，GitLab 也进行了紧急补丁。受影响用户和开发者可能需要尽快检查和升级相关软件。

**「社区讨论」** 评论中，有人认为这是双重释放问题而不是真正的 RCE 链，并质疑漏洞报告是否被夸大。也有人表示，既然上游漏掉了 Red Hat 多年前的修补，那么不应该由人类直接用没有 Rust 级工具的 C/C++ 编写这类软件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.phoronix.com/news/GnuPG-GPGME-Critical">GnuPG&#x27;s GPGME Affected By Critical Security Bug In Turn... - Phoronix</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability`, `#gpgme`, `#cryptography`, `#supply-chain`

---

<a id="item-tech-news-2"></a>
### [微软发布 Windows RDMA over USB4 开发者预览](https://videocardz.com/newz/microsoft-brings-rdma-over-usb4-to-windows-allowing-multiple-pcs-to-run-one-local-ai-model) ⭐️ 8.0/10

微软面向 Windows 发布了 RDMA over USB4 开发者预览，使多台 PC 可以通过普通 USB4 连接共享内存和 GPU 算力，从而运行同一个本地 AI 模型，且不需要专用网卡或交换机。该能力目前处于开发者预览阶段，并非广泛可用版本。微软演示了三台 AMD Ryzen AI Max+ 395 系统，以 4-bit 量化运行 Qwen3-235B-A22B 模型，约达到 18.5 token/s，并计划通过 Windows Insider 推送。

telegram · zaihuapd · 11月21日 06:13

**「背景：RDMA 与 USB4 共享」** 背景：RDMA（远程直接内存访问）是一种可让多台计算机之间直接共享内存的技术。微软发布 Windows 的 RDMA over USB4 开发者预览，使普通 USB4 连接也能用于多台 PC 共享内存与 GPU 算力，从而运行同一个本地 AI 模型。这是面向 Windows Insider 的早期预览，说明该能力仍处于开发阶段。

**「对本地多机推理的影响」** 对需要在本地运行超出单机内存容量模型的工作站用户，这一预览允许用普通 USB4 连接多台 PC 共享内存和 GPU 算力，省去专用 RDMA 网卡与交换机；但当前仅通过 Windows Insider 提供开发者预览，需多台支持 USB4 的机器，且三机演示的 235B 模型吞吐约为 18.5 token/s。

**标签**: `#RDMA`, `#USB4`, `#local AI`, `#Windows`, `#distributed inference`

---