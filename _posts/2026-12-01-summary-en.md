---
layout: default
title: "Horizon Summary: 2026-12-01 (EN)"
date: 2026-12-01
lang: en
---

> From 85 items, 5 important content pieces were selected

---

**AI Engineering / Research**
1. [Granite Docling V2](#item-ai-tech-1) ⭐️ 6.0/10

**Technology News**
1. [Anthropic reports theoretical quantum shortcut against structured lattices](#item-tech-news-1) ⭐️ 8.0/10
2. [Linux Kernel TCP Throttling Traced to cgroup Memory Pressure](#item-tech-news-2) ⭐️ 8.0/10
3. [Langfuse v4.90.0 adds billable-units metrics and Bedrock IAM auth](#item-tech-news-3) ⭐️ 7.0/10

**Financial News**
1. [China restricts humanoid robot exports](#item-finance-news-1) ⭐️ 7.0/10

---

## AI Engineering / Research

<a id="item-ai-tech-1"></a>
### [Granite Docling V2](https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models) ⭐️ 6.0/10

IBM Granite Docling V2 is announced as compact vision-language models for end-to-end document conversion, published on the Hugging Face Blog. The supplied material contains only metadata; the full article, model cards, benchmarks, and licensing terms are unavailable, so implementation details and performance claims cannot be verified. It belongs to the data knowledge engineering layer \(document ingestion and preprocessing\) in the match.md stack. Treat this as an announcement, not a verified engineering report.

rss · Hugging Face Blog · Nov 30, 15:10

**「Granite Docling V2 compact vision-language models」** The blog post by IBM Granite announces the Granite Docling V2 family of compact vision‑language models for document conversion. The family includes 500M, 2B, 4B, and 748M parameter models trained as image‑text‑to‑text systems that can directly convert document pages into text. These models are hosted on Hugging Face and can be accessed through standard Transformers libraries for integration into document ingestion pipelines. They provide a smaller memory footprint than larger vision‑language models, enabling end‑to‑end document processing with lower resource demands.

**「Engineering Takeaway」** Engineering teams should monitor this release but not integrate it yet without reviewing the full article and model documentation. Before adoption, confirm model size, supported input/output formats, license, latency, and accuracy on your document types. No cost, latency, or compatibility trade-offs can be confirmed from the metadata alone.

**「Open Questions」** What are the model sizes, parameter counts, and supported document formats? Which benchmarks and datasets were used, and what are the measured accuracy and latency results? Is the release available under open weights or a restricted license?

<details><summary>References</summary>
<ul>
<li><a href="https://research.ibm.com/blog/new-granite-models-help-agents-put-enterprise-documents-to-work">New Granite models help agents put documents to work - IBM ...</a></li>

</ul>
</details>

**Tags**: `#document-conversion`, `#vision-language-model`, `#vlm`, `#docling`, `#granite`

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anthropic reports theoretical quantum shortcut against structured lattices](https://cirg.org/statements/1/) ⭐️ 8.0/10

Anthropic published four lattice-cryptography papers, including one describing a quantum algorithm that would solve some mathematical problems underlying the ML-KEM and ML-DSA post-quantum standards with faster asymptotic scaling. The advantage holds only for key lengths far beyond practical use; at real-world sizes the algorithm is much slower than existing methods, and Anthropic says it could not extend it into a practical threat. Anthropic says the findings reduce its long-term confidence in structured lattices while the other three papers increase confidence in unstructured lattices, and it reports no real-world consequences for today&\#x27;s security systems. The work was done with an unreleased Claude model and reviewed by outside cryptographers and the U.S. government, according to the source.

hackernews · nwcs · Nov 30, 22:55 · [Discussion](https://news.ycombinator.com/item?id=50707834)

**「Background」** Lattice-based cryptography is a leading approach to public-key encryption and signatures designed to resist quantum attacks; ML-KEM and ML-DSA are NIST&\#x27;s standardized lattice schemes. Structured lattices use algebraic structure to make keys and operations more efficient, while unstructured lattices avoid that structure at higher cost. The security of both rests on assumptions about the hardness of certain lattice problems, including under quantum attack.

**「Impact」** For organizations planning post-quantum migration, the practical takeaway is to keep deploying ML-KEM and ML-DSA while favoring hybrid and crypto-agile designs, as Anthropic recommends; the reported asymptotic result does not by itself justify replacing current deployments.

**「Community discussion」** Commenters stressed that the result is a &quot;galactic algorithm&quot; requiring key sizes and a quantum computer far beyond anything available, and one noted that no NIST security target is broken even theoretically because the claimed complexity exceeds a 2^128 classical search. Another commenter highlighted Anthropic&\#x27;s statement that classical attacks and quantum attacks on unstructured lattices showed no improvement, while others said the initial panic was overblown.

**Tags**: `#post-quantum cryptography`, `#lattice cryptography`, `#quantum computing`, `#cryptography research`, `#Anthropic`

---

<a id="item-tech-news-2"></a>
### [Linux Kernel TCP Throttling Traced to cgroup Memory Pressure](https://www.cdn77.com/blog/debugging-nginx-linux-contribution) ⭐️ 8.0/10

A debugging write-up describes how cgroup memory pressure can silently throttle TCP sockets in the Linux kernel, with a concrete Nginx and systemd setup. According to the account, once a cgroup has scanned roughly 2 MB of pages, the kernel computes a reclaim ratio; freeing less than about 40% of scanned pages counts as memory pressure and throttles every socket in that cgroup for one second, regardless of total free host memory. Commenters point to the boot parameter cgroup.memory=nosocket as a current workaround, at the cost of not counting socket memory toward the cgroup limit.

hackernews · josefinaspidlen · Nov 30, 13:15 · [Discussion](https://news.ycombinator.com/item?id=50699391)

**「Background」** In Linux, cgroup memory controllers account and limit memory per cgroup, and systemd places each service in its own cgroup with default controllers. The memory controller also charges page cache and tmpfs usage, and socket memory can be counted toward the cgroup limit.

**「Impact」** Operators running Nginx under systemd may see unexplained one-second socket throttling during memory reclaim pressure; they can test the cgroup.memory=nosocket boot parameter, but must accept that socket memory no longer counts toward the cgroup limit.

**「Community Discussion」** Commenters welcomed the write-up, and rid suggested the cgroup.memory=nosocket boot parameter as a workaround when socket memory is usually negligible. InsidiousWombat warned that the cgroup memory controller has broader traps, such as charging filesystem caches and tmpfs to the cgroup, while basilikum questioned why pressure detection ignores total free host memory.

**Tags**: `#linux-kernel`, `#tcp`, `#cgroups`, `#nginx`, `#debugging`

---

<a id="item-tech-news-3"></a>
### [Langfuse v4.90.0 adds billable-units metrics and Bedrock IAM auth](https://github.com/langfuse/langfuse/releases/tag/v4.90.0) ⭐️ 7.0/10

Langfuse released v4.90.0, adding a billable-units view across dashboards, Metrics API v2, MCP, and monitors, plus a user spend budget indicator in the AI-gateway overview header. Topic filters now store stable topic IDs while displaying live names, and beta users with topics:read can access the Topics transcript. The release also adds AWS IAM role authentication for Bedrock connections and guardrails, along with ClickHouse migration and worker OTEL measurement fixes.

github · langfuse-platform-release\[bot\] · Nov 30, 17:43

**「Background」** LangFuse is an open-source observability platform for LLM applications that provides tracing, metrics, evaluations, and prompt management. Version 4.90.0 continues the project&\#x27;s regular release cadence, adding a billable-units dashboard view and Metrics API v2 for cost tracking, a user spend budget indicator in the AI Gateway, stable topic ID handling, and AWS IAM role authentication for Bedrock connections.

**「Impact」** Organizations using Langfuse&\#x27;s AI gateway with Amazon Bedrock can now authenticate Bedrock connections and guardrails with an AWS IAM role, providing an AWS-native authentication option; they should confirm the role&\#x27;s permissions before relying on it in production.

**Tags**: `#metrics`, `#ai-gateway`, `#open-source`, `#cloud-security`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China restricts humanoid robot exports](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 7.0/10

China announced that starting Dec. 29 it will restrict exports of humanoid robots with legs or wheels for mobility that weigh at least 80 kilograms with a battery, or 65 kilograms without, along with related software and training technology, citing national security, and that companies must apply for a license.

rss · CNBC Finance · Dec 1, 02:56

**「Background」** The restrictions were announced by China&\#x27;s Commerce Ministry and Customs Agency and follow earlier Chinese tech-export controls, while the U.S. Federal Communications Commission has also restricted imports of advanced humanoid robots.

**「Impact」** Unitree and UBTech shares fell after the announcement, though the report notes the 80 kilogram threshold may exclude many current models and the declines occurred amid broader China market moves.

**Tags**: `#export controls`, `#humanoid robotics`, `#China trade policy`, `#dual-use technology`, `#stock market reaction`

---