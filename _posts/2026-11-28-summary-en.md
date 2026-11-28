---
layout: default
title: "Horizon Summary: 2026-11-28 (EN)"
date: 2026-11-28
lang: en
---

> From 69 items, 4 important content pieces were selected

---

**AI Engineering / Research**
1. [datasette-charts 0.4a0 plugin hook and tutorial](#item-ai-tech-1) ⭐️ 7.0/10

**Technology News**
1. [OpenSec reveals unauthenticated root exploit in Linux NFS server \(CVE-2026-99362\)](#item-tech-news-1) ⭐️ 9.0/10
2. [HyperThink: 0.015% weight tweak gives 10x faster LLM answers \(COLM 2026\)](#item-tech-news-2) ⭐️ 8.0/10
3. [Model Context Protocol servers v2.6.0 patches eight vulnerabilities across four servers](#item-tech-news-3) ⭐️ 7.0/10

---

## AI Engineering / Research

<a id="item-ai-tech-1"></a>
### [datasette-charts 0.4a0 plugin hook and tutorial](https://simonwillison.net/2026/Nov/27/datasette-charts/) ⭐️ 7.0/10

The 0.4a0 release of datasette-charts introduces a reusable plugin hook for defining new chart types and adds a website with a tutorial and gallery of interactive demos hosted on Datasette Lite. It resolves friction points discovered when using Claude Opus 5.5 to prototype plugins, making chart plugin development more ergonomic.

rss · Simon Willison · Nov 27, 23:57

**「Method」** The plugin hook is implemented as an extension point that other plugins can register chart specifications, and the design was refined after encountering friction in early prototypes. A new web site at charts.datasette.io provides step‑by‑step guidance for plugin authors and a gallery that links each chart to a live demo on Datasette Lite.

**「Engineering Takeaway」** Use this release when you need to add custom visualizations to AI‑focused data dashboards and have a Python plugin development environment; the main cost is the need to correctly implement the hook and test against the interactive demos, which may add deployment latency.

**Tags**: `#datasette`, `#visualization`, `#plugin`, `#chart`, `#engineering`

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenSec reveals unauthenticated root exploit in Linux NFS server \(CVE-2026-99362\)](https://opensec.in/blog/nfs2root-cve-2026-99362) ⭐️ 9.0/10

OpenSec disclosed CVE‑2026‑99362, a critical 9.8 CVSS vulnerability in the Linux kernel NFS server \(nfsd\) that lets unauthenticated attackers gain root without logging in. The flaw, a pre‑authentication heap overflow existing since Linux 3.16, can be triggered with a single connection to TCP port 2049 and affects any host running NFSv4.1 or NFSv4.2, including file servers, NAS appliances and cluster storage nodes. The vulnerability has been patched in kernel releases 6.12.117, 6.18.61, 7.3.2 and 7.4‑rc1, requiring a kernel upgrade and reboot; until then, restricting TCP/2049 traffic with an application firewall provides mitigation.

telegram · zaihuapd · Nov 27, 12:57

**「Linux NFS Server Background」** Linux kernels contain an NFS server component \(nfsd\) that handles file system requests from NFS clients. Until now, no publicly known flaw allowed unauthenticated remote code execution in this component.

**「Mitigation Required for NFS Servers」** Affected organizations must upgrade to patched kernel versions or block inbound TCP/2049 traffic until they can apply the update, otherwise their NFS servers remain vulnerable to unauthenticated root compromise.

**Tags**: `#Linux kernel`, `#NFS`, `#Remote Code Execution`, `#Security`, `#CVE`

---

<a id="item-tech-news-2"></a>
### [HyperThink: 0.015% weight tweak gives 10x faster LLM answers \(COLM 2026\)](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247949529&amp;idx=3&amp;sn=08b80af54902ee217847c1bd04a90443) ⭐️ 8.0/10

Newly proposed HyperThink method from NYU and KAIST, accepted at COLM 2026, trains a lightweight super-network to read a question and predict a single parameter update affecting only about 0.015% of the model&\#x27;s weights. When applied to a frozen base model such as Olmo-3-7B-Think, the updated model skips the lengthy chain-of-thought generation and produces concise step-by-step answers. Experiments show Pass@5 performance comparable to full reasoning on standard benchmarks and answer generation speeds more than ten times higher, with a 3.9 times boost on math problems.

rss · 量子位 · Nov 27, 10:28

**「Background」** Current LLM reasoning typically requires the model to first generate a detailed thought process token by token, which consumes a large portion of the token budget and slows response. Prior efficiency techniques such as capping the number of thinking tokens or compressing the reasoning chain still rely on token generation rather than direct weight modification. Research has shown that modest changes to parameters like biases or low rank matrices can significantly alter model behavior, suggesting that altering only a few hundred million parameters might suffice. HyperThink leverages this insight by having the super-network infer the necessary weight adjustments and then adding them to the frozen model, aiming to preserve reasoning quality while avoiding extensive generation.

**「Impact」** Developers can expect up to tenfold faster inference for question-and-answer tasks, especially on math, while retaining most reasoning accuracy; however, the technique applies only to models where a single parameter update works \(for example, Olmo-3-7B-Think\) and requires integration of the predicted update into the frozen checkpoint. Users should validate that the output distribution after the update matches the original full-thinking baseline to prevent subtle errors introduced by the small weight shift.

**Tags**: `#LLM inference`, `#reasoning models`, `#parameter-efficient fine-tuning`, `#AI acceleration`, `#COLM 2026`

---

<a id="item-tech-news-3"></a>
### [Model Context Protocol servers v2.6.0 patches eight vulnerabilities across four servers](https://github.com/modelcontextprotocol/servers/releases/tag/v2.6.0) ⭐️ 7.0/10

Model Context Protocol servers v2.6.0, released 2026-11-27, ships security fixes for eight vulnerabilities in mcp-server-git, @modelcontextprotocol/server-memory, mcp-server-fetch, and @modelcontextprotocol/server-filesystem. The required upgrades are mcp-server-git and mcp-server-fetch to 2026.11.27, server-memory to 2.2.2, and server-filesystem to 2.4.1 on Windows. The release also completes two fixes left open by v2.5.0. npm users on date-versioned releases of server-memory or server-filesystem must install the new versions explicitly, because package managers will not offer 2.2.2 or 2.4.1 as automatic upgrades.

github · cliffhall · Nov 27, 09:51

**「Background」** v2.5.0 had left two fixes incomplete, and v2.6.0 completes them: a repeated --repository check after working-tree writes in mcp-server-git, and expanded robots.txt matching for backslash and path-parameter spellings in mcp-server-fetch. The TypeScript MCP servers also moved from date-based versions to semantic versions at 1.0.0, which changes how package managers rank the new releases.

**「Impact」** Affected users should patch immediately: mcp-server-git and mcp-server-fetch on any operating system, server-memory on any operating system, and server-filesystem on Windows. npm users running date-versioned releases of @modelcontextprotocol/server-memory or @modelcontextprotocol/server-filesystem must install the fixed versions explicitly, for example with npm install @modelcontextprotocol/server-memory@2.2.2, because package managers rank 2.2.2 and 2.4.1 below all 2025.x and 2026.x date versions and will not suggest them. The Windows filesystem fix still cannot detect a symlink or junction swap that is made and undone while a directory is being read.

**Tags**: `#model-context-protocol`, `#security`, `#mcp-servers`, `#ai-infrastructure`

---