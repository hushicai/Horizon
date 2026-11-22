---
layout: default
title: "Horizon Summary: 2026-11-22 (EN)"
date: 2026-11-22
lang: en
---

> From 65 items, 3 important content pieces were selected

---

**AI Engineering / Research**
1. [Muru: AI‑assisted Rust ASGI/WSGI server](#item-ai-tech-1) ⭐️ 8.0/10

**Technology News**
1. [RCE Vulnerability in GPGME Affects GitLab, Samba, Flatpak](#item-tech-news-1) ⭐️ 8.0/10
2. [Microsoft previews RDMA over USB4 for multi-PC local AI](#item-tech-news-2) ⭐️ 8.0/10

---

## AI Engineering / Research

<a id="item-ai-tech-1"></a>
### [Muru: AI‑assisted Rust ASGI/WSGI server](https://simonwillison.net/2026/Nov/21/muru/) ⭐️ 8.0/10

Muru is an AI‑assisted Rust server for running ASGI and WSGI Python web applications in both development and production. Graham Dumpleton published a 22‑post series \(2026‑11‑04 to 2026‑11‑21\) detailing the project&\#x27;s architecture, worker design, import‑once fork‑many pattern, zero‑downtime releases, canary deployments without a service mesh, scaling to zero, schedule‑based overlays, and a per‑page toolbar with tracing. The posts collectively present practical engineering patterns for stability, scaling, and observability, positioning Muru within the delivery‑ecosystem layer of a full‑stack AI application.

rss · Simon Willison · Nov 21, 23:56

**「Method」** The core mechanism of Muru combines a Rust‑based ASGI/WSGI server with AI‑assisted development workflows. Key steps include: \(1\) a worker model that uses import‑once fork‑many to share immutable modules across processes, reducing memory overhead; \(2\) HTTPS support in development via local certificates; \(3\) unified WSGI/ASGI handling within a single process; \(4\) canary releases triggered by container labels rather than a service mesh; \(5\) scaling to zero based on worker‑reported load metrics; \(6\) schedule‑based overlays for incremental feature rollout; and \(7\) a per‑page toolbar that exposes request‑level tracing data. These steps are documented across the post series and represent the project&\#x27;s design choices for stability and observability.

**「Engineering takeaway」** Muru is worth adopting when a project needs a high‑performance Python server with AI‑assisted development, zero‑downtime releases, and automatic scaling to zero. Primary prerequisites are comfort with Rust \(or willingness to follow the detailed posts\) and a need for the specific patterns \(import‑once fork‑many, label‑based canaries, toolbar tracing\). Potential costs include a learning curve for Rust‑level integration, added complexity in configuring the import‑once model, and reliance on the author&\#x27;s ongoing polishing effort; the series provides concrete evidence of these trade‑offs.

**Tags**: `#rust`, `#asgi`, `#wsgi`, `#scaling`, `#observability`

---

## Technology News

<a id="item-tech-news-1"></a>
### [RCE Vulnerability in GPGME Affects GitLab, Samba, Flatpak](https://lists.gnupg.org/pipermail/gnupg-announce/2026q4/000517.html) ⭐️ 8.0/10

GPGME versions prior to 2.3.0 contain a double‑free bug that can be triggered for remote code execution, impacting GitLab’s signed‑commit path, Samba, Flatpak, and many mail and XMPP clients. The vulnerability was disclosed on 2026‑11‑20 after GitLab moved up its coordinated disclosure due to a related Ruby2Shell exploit, and Red Hat had previously patched it in its own builds.

hackernews · gdgghhhhh · Nov 21, 08:32 · [Discussion](https://news.ycombinator.com/item?id=50587208)

**「Background on GPGME vulnerability」** The GPGME \(GnuPG Made Easy\) library suffers a double‑free bug in two internal functions that read status lines and key listings from gpg, which can allow attackers controlling input to execute arbitrary code. Tool‑1‑1 announced the advisory, stating the bug was originally targeted for 2026‑11‑25 but was moved up to 2026‑11‑20 because GitLab’s new Ruby2Shell issue forced an earlier patch, and the first public fix is GPGME 2.3.1 released that week while version 2.3.0 never appeared publicly. Tool‑1‑3 identifies affected products as shared libraries, DLLs, or statically linked binaries such as Gpg4win, GnuPG Desktop, Samba, Flatpak, and many mail and XMPP clients, including GitLab which relies on GPGME for signed commits.

**「Impact」** Users and developers must upgrade to GPGME 2.3.0 or later to prevent remote code execution in the affected applications.

**「Community Discussion」** Some community members argue the bug is merely a double‑free issue rather than a true RCE chain, questioning the severity, while others stress its wide deployment and urgent patches from GitLab.

<details><summary>References</summary>
<ul>
<li><a href="https://lists.gnupg.org/pipermail/gnupg-announce/2026q4/000517.html">[Announce] GnuPG Security Advisory for GPGME ...</a></li>
<li><a href="https://thehackernews.com/2026/11/gnupg-warns-critical-gpgme-flaw-could.html">GnuPG Warns Critical GPGME Flaw Could Expose App Data via...</a></li>
<li><a href="https://www.phoronix.com/news/GnuPG-GPGME-Critical">GnuPG&#x27;s GPGME Affected By Critical Security Bug In Turn... - Phoronix</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#gpgme`, `#cryptography`, `#supply-chain`

---

<a id="item-tech-news-2"></a>
### [Microsoft previews RDMA over USB4 for multi-PC local AI](https://videocardz.com/newz/microsoft-brings-rdma-over-usb4-to-windows-allowing-multiple-pcs-to-run-one-local-ai-model) ⭐️ 8.0/10

Microsoft has released a Windows developer preview of RDMA over USB4, allowing multiple PCs connected by ordinary USB4 cables to share memory and GPU resources for a single local AI model without dedicated network adapters or switches. In a demonstration, three AMD Ryzen AI Max+ 395 systems ran a 4-bit quantized Qwen3-235B-A22B model at about 18.5 tokens per second. The capability is being distributed through Windows Insider and remains a developer preview rather than a generally available feature.

telegram · zaihuapd · Nov 21, 06:13

**「RDMA and USB4 prerequisites」** RDMA \(Remote Direct Memory Access\) lets one computer read or write another computer&\#x27;s memory directly, bypassing the operating system&\#x27;s network stack, and is normally confined to data-center networks using specialized hardware such as InfiniBand or RoCE adapters. USB4 is a high-speed cable interconnect based on Thunderbolt 3, commonly used for storage, displays, and peripherals rather than system-to-system memory sharing. Microsoft&\#x27;s preview brings RDMA-style direct memory access over ordinary USB4 connections between Windows PCs.

**「Local AI inference across several PCs via USB4 RDMA」** A Windows insider preview introduces RDMA over USB4, enabling three AMD Ryzen AI Max+ 395 systems to jointly run the 235B‑parameter Qwen3‑A22B model at roughly 18.5 tokens per second using only ordinary USB4 links. The shared memory and GPU compute allow the machines to pool resources without dedicated networking hardware, cutting infrastructure cost and simplifying local inference. The capability is currently available as a Windows Insider build and requires Windows Insider access.

<details><summary>References</summary>
<ul>
<li><a href="https://gagadget.com/ru/artificial-intelligence/735249-resursyi-neskolkih-pk-dlya-zapuska-tyazhelogo-ii-nauchilas-obedinyat-microsoft-cherez-usb4/">Microsoft реализовала RDMA через USB 4 для ИИ-кластеров</a></li>
<li><a href="https://localaimaster.com/blog/distributed-inference-local-ai">Distributed Inference : Run One LLM Across Many Machines</a></li>

</ul>
</details>

**Tags**: `#RDMA`, `#USB4`, `#local AI`, `#Windows`, `#distributed inference`

---