---
layout: default
title: "Horizon Summary: 2026-11-25 (EN)"
date: 2026-11-25
lang: en
---

> From 79 items, 6 important content pieces were selected

---

**AI Engineering / Research**
1. [Trusted AI for European Institutions](#item-ai-tech-1) ⭐️ 7.0/10

**Technology News**
1. [GPT-6.2 Shows Intrinsic Protein Design via Code Generation](#item-tech-news-1) ⭐️ 8.0/10
2. [VMware vCenter vmdir authentication bypass CVE-2026-123903 zero-day exploited](#item-tech-news-2) ⭐️ 8.0/10
3. [Unsloth v0.1.924-beta speeds Inkling 2 Mini fine-tuning 3x with 50% less VRAM](#item-tech-news-3) ⭐️ 7.0/10
4. [Amateur astronomers use Codex and Astra to find exoplanet candidates](#item-tech-news-4) ⭐️ 7.0/10

**Financial News**
1. [Kalshi perpetual futures volume tops prediction markets](#item-finance-news-1) ⭐️ 8.0/10

---

## AI Engineering / Research

<a id="item-ai-tech-1"></a>
### [Trusted AI for European Institutions](https://neo4j.com/blog/government/trusted-ai-for-european-institutions/) ⭐️ 7.0/10

The November 2026 Neo4j post describes a high-level overview of using Neo4j graph technology and partner tools to build connected, trustworthy AI for European public institutions. It highlights the European Commission’s TraceMap initiative, which uses Neo4j GraphAware Intelligence Analysis for food-safety and fraud investigations, and an illustrative Graph Day European Institutions architecture that combines Neo4j, deepset Haystack, and Edgeless Systems confidential-computing LLM technology. The central idea is that fragmented public-sector data must become connected knowledge before AI can reason reliably over sources, relationships, and evidence.

rss · Neo4j Blog · Nov 24, 09:14

**「Method」** The method described is knowledge-graph-based investigative intelligence rather than direct model deployment. Neo4j provides the knowledge layer for connecting and querying relationships, while GraphAware adds data integration, visual exploration, entity resolution, and investigative analysis. TraceMap drew on existing EU systems to help identify relationships among food operators, products, and consignments, and a pilot contributed to identifying and recalling infant formula linked to contaminated ARA oil. Entity resolution helps identify records that may refer to the same real-world entity despite differing details, but expert judgement remains essential and investigative judgement should not be automated.

**「Engineering Takeaway」** For application developers, the practical takeaway is that graph-connected RAG or investigative AI may be relevant when public institutions need source-aware, relationship-aware, and confidential AI. The approach may fit scenarios such as food safety, customs, anti-fraud, and multi-system investigations, but it requires data quality, governance, and expert oversight. The architecture was described as illustrative and not necessarily the TraceMap implementation, and the post lacks code or deep performance data, so teams should not treat it as a turnkey production blueprint.

**「Open Questions」** The source leaves open how governance and implementation decisions will be made for such systems, and what deeper technical and performance validation will follow the conceptual-level description.

**Tags**: `#knowledge-graph`, `#entity-resolution`, `#RAG`, `#confidential-computing`, `#trustworthy-ai`

---

## Technology News

<a id="item-tech-news-1"></a>
### [GPT-6.2 Shows Intrinsic Protein Design via Code Generation](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/) ⭐️ 8.0/10

Hacker News reported that GPT‑6.2 can write code to produce three‑dimensional protein designs without using specialized protein AI models, and laboratory tests showed the generated designs bind across five target proteins. This demonstrates that a general-purpose language model can directly support biotech workflows by generating functional code for protein engineering.

hackernews · acossta · Nov 24, 21:02 · [Discussion](https://news.ycombinator.com/item?id=50634658)

**「Prerequisite protein‑design tools」** Protein design traditionally relies on specialized AI models such as SolubleMPNN, which generate amino‑acid sequences that fold into target structures and optimize solubility and expression. Recent work shows that GPT‑6.2 can produce three‑dimensional protein designs and corresponding code, integrating with tools like SolubleMPNN to suggest sequences without dedicated protein‑only models.

**「Impact」** Researchers can accelerate protein engineering pipelines by using GPT‑6.2 to code designs, reducing reliance on multiple specialized AI tools.

**「Community Discussion」** Commentators note that GPT‑6.2 functions as a glue layer linking specialized protein AI tools rather than replacing them outright.

<details><summary>References</summary>
<ul>
<li><a href="https://proteinbase.com/protein-design-skills/solublempnn">solublempnn - Protein Design Skills | Proteinbase</a></li>
<li><a href="https://proteiniq.io/app/soluble-mpnn">SolubleMPNN Online - ProteinIQ</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Protein Design`, `#Software Engineering`, `#Machine Learning`, `#Open Source`

---

<a id="item-tech-news-2"></a>
### [VMware vCenter vmdir authentication bypass CVE-2026-123903 zero-day exploited](https://thehackernews.com/2026/11/vmware-vcenter-hit-by-another-critical.html) ⭐️ 8.0/10

Broadcom released patches for 23 vulnerabilities in VMware products, including a critical 9.8 CVSS authentication bypass flaw \(CVE-2026-123903\) in the vCenter directory service \(vmdir\). The vulnerability was actively exploited as a zero-day before patching, allowing attackers with vCenter access to bypass authentication and gain system-level entry. Patches are now available, but unpatched systems remain vulnerable to the authentication bypass.

telegram · zaihuapd · Nov 24, 14:50

**「Background」** VMware vCenter&\#x27;s vmdir \(VMware Directory Service\) handles authentication and identity management for the platform. CVE-2026-123903 was publicly reported on 23 November 2026 as a critical authentication bypass in this service, allowing unauthenticated attackers with network access to vCenter to compromise the system. Vulnerability databases initially listed no known exploit, though the source reports active zero-day exploitation prior to Broadcom&\#x27;s patch release covering 23 flaws.

**「Impact」** Unpatched VMware vCenter Server instances accessible over the network can be remotely compromised through CVE-2026-123903, allowing attackers to bypass authentication and gain unauthorized system access.

<details><summary>References</summary>
<ul>
<li><a href="https://vulners.com/cve/CVE-2026-123903">CVE-2026-123903 - vulnerability database | Vulners.com</a></li>
<li><a href="https://securityonline.info/cve-watchtower/cve-2026-123903/">CVE-2026-123903: VMware vCenter, CVSS 9.8</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#vmware`, `#vcenter`, `#authentication-bypass`

---

<a id="item-tech-news-3"></a>
### [Unsloth v0.1.924-beta speeds Inkling 2 Mini fine-tuning 3x with 50% less VRAM](https://github.com/unslothai/unsloth/releases/tag/v0.1.924-beta) ⭐️ 7.0/10

Unsloth v0.1.924-beta introduces major speed and memory improvements for fine-tuning Inkling 2 Mini, achieving 1.8–3.1× faster training with 50% less VRAM using LoRA or QLoRA, enabling runs on Kaggle&\#x27;s free 2×T4 GPUs. The release adds multi-GPU tensor, pipeline, and context parallelism, speeds up adamw\_8bit optimizer steps by up to 12% on small batches, accelerates Z-Image LoRA training on T4 by 1.7×, and fixes chat-model evaluation so \`unsloth eval\` scores custom datasets in the model&\#x27;s native chat format. Exports to merged 16-bit and GGUF \(q4\_k\_m ≈ 17.5 GB\) now work for Inkling 2, though merged 4-bit remains unsupported.

github · danielhanchen · Nov 24, 14:38

**「Previous Unsloth releases」** Previous Unsloth releases enabled LoRA and QLoRA fine‑tuning of Inkling 2 Mini on consumer GPUs, but did not achieve the reported 3× speedup or 50 % VRAM reduction. This beta expands the library’s capabilities by adding tensor, pipeline and context parallelism, faster AdamW‑8bit optimizer steps, and improved evaluation, building directly on the earlier v0.1.923‑beta release.

**「Impact」** Developers can now fine-tune Inkling 2 Mini on consumer-grade dual-T4 setups instead of requiring A100-class GPUs, cutting hardware cost and wait time; the faster adamw\_8bit and native FSDP2 improvements also reduce per-step latency for general LoRA/QLoRA and full fine-tuning workloads on Ampere+ GPUs.

**Tags**: `#fine-tuning`, `#LLM`, `#optimization`, `#unsloth`, `#Inkling`

---

<a id="item-tech-news-4"></a>
### [Amateur astronomers use Codex and Astra to find exoplanet candidates](https://openai.com/index/searching-for-distant-planets-with-astra) ⭐️ 7.0/10

Two amateur astronomers used OpenAI&\#x27;s Codex coding agent and Astra platform to analyze public data from NASA&\#x27;s Kepler and TESS space telescopes, identifying potential new exoplanets. The case study demonstrates how AI coding assistants can enable citizen scientists to conduct computational analysis of large astronomical datasets without professional programming expertise.

rss · OpenAI News · Nov 24, 11:00

**「Prerequisite Context」** Public data from NASA’s Kepler and TESS space telescopes has been made available for analysis by researchers beyond the original missions, as described in the case study. OpenAI&\#x27;s Codex and Astra are coding assistants that automate complex data workflows, lowering the technical barrier for such analysis. Two amateur astronomers recently used these tools to flag potential exoplanet transits, demonstrating AI&\#x27;s role in extending scientific discovery.

**「Impact」** This workflow lowers the barrier for non-professional researchers to contribute to exoplanet discovery by automating data processing and analysis code generation, potentially expanding the pool of people who can participate in scientific discovery using public space telescope data.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/searching-for-distant-planets-with-astra/">Searching for distant planets with Astra - OpenAI</a></li>
<li><a href="https://emergent.sh/news/astra-discovers-exoplanets-nasa-kepler-tess">Astra Discovers Exoplanets in NASA Kepler and TESS Data</a></li>

</ul>
</details>

**Tags**: `#AI applications`, `#scientific computing`, `#astronomy`, `#Codex`, `#citizen science`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Kalshi perpetual futures volume tops prediction markets](https://www.cnbc.com/2026/11/24/kalshi-perps-volume-prediction-markets.html) ⭐️ 8.0/10

Kalshi&\#x27;s perpetual futures daily notional volume of $3.4 billion exceeded its prediction market volume of about $3 billion for two consecutive days, marking the first U.S.-regulated perps venue to surpass its event contracts.

rss · CNBC Finance · Nov 24, 23:03

**「Background」** Kalshi launched the first U.S.-regulated perpetual futures in May after CFTC approval, and its perps volume has been rising rapidly, outpacing its earlier prediction market volume and exceeding the $90 trillion offshore perps market.

**「Impact」** The surge signals growing demand for U.S.-regulated leveraged single‑stock exposure, potentially reshaping how investors hedge or speculate and pressuring traditional futures exchanges like CME.

**Tags**: `#derivatives`, `#regulation`, `#prediction-markets`, `#market-structure`, `#fintech`

---