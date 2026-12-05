---
layout: default
title: "Horizon Summary: 2026-12-05 (EN)"
date: 2026-12-05
lang: en
---

> From 95 items, 7 important content pieces were selected

---

**AI Engineering / Research**
1. [FastPath for Mid-Attack Takeover Detection](#item-ai-tech-1) ⭐️ 8.0/10
2. [Graph-based law enforcement intelligence layer](#item-ai-tech-2) ⭐️ 7.0/10

**Technology News**
1. [Got PQC? Tool Highlights Web and IoT Migration](#item-tech-news-1) ⭐️ 8.0/10
2. [Unsloth v0.1.929-beta adds Qwen4-35B-A3B support and GGUF LoRA training](#item-tech-news-2) ⭐️ 7.0/10
3. [Unsloth v0.1.928-beta adds Qwen4 35B-A3B, new inference engines, and GGUF LoRA training](#item-tech-news-3) ⭐️ 7.0/10
4. [LiteLLM v1.108.25 LTS patch fixes Gemini, Copilot, and cost tracking](#item-tech-news-4) ⭐️ 7.0/10

**Financial News**
1. [China shuts dozens of golf courses in largest crackdown](#item-finance-news-1) ⭐️ 7.0/10

---

## AI Engineering / Research

<a id="item-ai-tech-1"></a>
### [FastPath for Mid-Attack Takeover Detection](https://neo4j.com/blog/graph-data-science/catching-account-takeovers-mid-attack-with-fastpath/) ⭐️ 8.0/10

The post walks through FastPath, a node-embedding algorithm now available in Aura Graph Analytics, applied to catching account takeovers while they are still in progress. It lands in the 模型 layer \(graph sequence embeddings\) with a direct use in the 安全横切 fraud-triage concern. The published evidence is a synthetic retail-banking graph: 2,000 accounts, 48,665 loaded events over a 30-day window, 30 confirmed takeovers as the reference set, 12 live takeovers hidden among 1,970 active accounts, and 300 decoys. With no labeled training data and no model to train, the short and combined runs each placed 10 of the 12 live takeovers in both the top 12 and top 25, with zero decoys in the top 25.

rss · Neo4j Blog · Dec 4, 14:32

**「Method」** FastPath builds one fixed-length 128-dimensional vector per base node by summing event contributions inside a lookback\_horizon, decayed exponentially and bucketed into num\_time\_anchors intervals. Time is measured relative to each node&\#x27;s own observationTime rather than by absolute date, so the 30 confirmed takeovers \(embedded as of just after their last fraudulent event\) are directly comparable to live accounts embedded as of now; each event contributes a categorical eventTypeCode, a numeric features vector, and links to Context nodes \(device, IP, payee\). The author runs it twice over a Cypher projection of 54,993 nodes and 159,002 relationships: a 48-hour pass with decay\_rate 0.1 and a 7-day pass with decay\_rate 0.5, both with num\_time\_anchors 4 and random\_seed 42, selected from a sweep where 3–5 anchors worked; the passes took about 21.4 s and 21.7 s. Scoring uses no classifier: embeddings are unit-normalized so a dot product is cosine similarity, each active account receives the mean of its K=3 closest confirmed-takeover similarities, and the short and long scores are averaged. Explanation is graph-driven — for top-ranked A0572, a Cypher query returns shared context nodes, including an IP address touched by 7 confirmed takeovers and a device touched by 6.

**「Engineering takeaway」** Worth adopting when you have a few dozen confirmed cases but no usable volume of labels; the prerequisites are a graph shaped account→event→context, a per-account observationTime, and an Aura Graph Analytics session \(available on AuraDB Free\). Budget for two embedding passes per run at roughly 21 s each per 2,000 accounts, and treat the output as a prioritized analyst queue rather than a verdict, since 15 of the combined top 25 were ordinary accounts. The operational advantage the author claims is that embeddings are per-node and time-relative, so scheduled runs over only accounts with new events stay comparable with older vectors.

**「Open questions」** The author states there is no formula for lookback\_horizon, decay\_rate, or num\_time\_anchors; they must be swept per dataset according to how fast events occur. All reported numbers come from synthetic data, so behavior on production-scale graphs and real label distributions is untested here.

**Tags**: `#fastpath`, `#graph embeddings`, `#sequence modeling`, `#fraud detection`, `#context nodes`

---

<a id="item-ai-tech-2"></a>
### [Graph-based law enforcement intelligence layer](https://neo4j.com/blog/government/law-enforcement-intelligence-analysis-seeing-beyond-the-individual-case/) ⭐️ 7.0/10

The Neo4j blog post, published 2026-12-04 and authored by kiren kahlon \(Head of GraphAware Solutions, APAC\), describes Neo4j GraphAware Intelligence Analysis, a graph-native knowledge layer that unifies fragmented law-enforcement records from multiple systems and uses entity resolution to merge records referring to the same real-world entity. It supports tactical, operational, and strategic intelligence, and a two-week proof of concept with GraphAware Hume ingested more than 175 million entities and relationships into a single graph, uncovering four suspects \(one linked to a vehicle mentioned in another investigation\) and an overlap between two investigations that had gone undetected. This maps to the data knowledge engineering layer \(knowledge graph, entity resolution\) in the match.md full-stack framework, delivered via Neo4j and GraphAware.

rss · Neo4j Blog · Dec 4, 15:19

**「Method」** Law enforcement analysts previously had to search telecommunications records, ANPR reads, citizen records, intelligence reports, and case files separately, and comparing results could take days. The approach instead brings records, relationships, and source evidence together in a graph-native knowledge layer; entity resolution compares names, dates of birth, phone numbers, addresses, and vehicle registrations to identify records that refer to the same real-world entity even when the recorded details differ. Each connection can be traced back to its source, so a shared address can be distinguished from a meaningful relationship versus outdated information or coincidence. Three intelligence modes are supported: tactical questions during an active investigation \(for example, whether burglaries share people, vehicles, or locations; whether several individuals were in the same location at a given time; whether a suspect&\#x27;s phone is connected to a vehicle from another case\); operational reuse of findings and evidence across teams, with source, date, and case context determining whether a finding remains relevant; and strategic analysis over incident data such as San Francisco Police Department public incident data, heatmaps, and trends. The proof of concept connected a focused selection of relevant records into one graph with GraphAware Hume, and after demonstrating value in active investigations it was expanded to more data sources and users.

**「Graph-native law-enforcement intelligence layer」** Adopt this pattern when law-enforcement records are fragmented across systems \(telecom, ANPR, citizen, case files\) and the same person, vehicle, or address reappears across investigations; the reusable approach is a graph-native knowledge layer that resolves entities by comparing names, dates of birth, phone numbers, addresses, and vehicle registrations, then traces each connection back to source records. A two-week proof of concept at one organization loaded more than 175 million entities and relationships into a single graph via GraphAware Hume and uncovered a previously undetected overlap between investigations, with four suspects identified and one linked to a vehicle mentioned in another investigation; GraphAware Hume powers the Neo4j GraphAware solutions for intelligence analysis and financial crime intelligence, the Senzing partnership was announced for advanced entity resolution, and a demo video covers enterprise data integration with Hume. Costs and pitfalls include multi-day manual comparison of separate systems, a large-scale PoC \(more than 175 million entities and relationships\), and treating shared addresses or links as provisional, since records go stale and a link may be coincidence rather than a real relationship, so source, date, and case context must be kept for each finding.

**「Open Questions」** The source does not specify how entity-resolution accuracy is measured or how the proof of concept scales beyond the described deployment. It also notes that relationships change and records become outdated, leaving the lasting validity of a finding to source, date, and case context.

<details><summary>References</summary>
<ul>
<li><a href="https://neo4j.com/graphaware/hume/">GraphAware Hume | Graph-Powered Intelligence Analysis | Neo 4 j</a></li>
<li><a href="https://graphaware.com/blog/graphawaresenzing_-supercharging-intelligence-analysis-with-advanced-entity-resolution/">Supercharging Intelligence Analysis with Advanced Entity Resolution</a></li>
<li><a href="https://www.youtube.com/watch?v=Tfb1JJwAuRs">Enterprise data integration to Neo 4 j with GraphAware Hume - YouTube</a></li>

</ul>
</details>

**Tags**: `#knowledge graph`, `#entity resolution`, `#Neo4j`, `#graph‑native analytics`, `#law enforcement intelligence`

---

## Technology News

<a id="item-tech-news-1"></a>
### [Got PQC? Tool Highlights Web and IoT Migration](https://www.gotpqc.com/) ⭐️ 8.0/10

A Hacker News discussion about a PQC readiness tool highlights the urgent, complex migration to post-quantum cryptography across web and embedded systems. Participants reference Let’s Encrypt’s crypto-algorithm update, SSL Labs server checks, and Firefox’s Security tab as practical checkpoints. The conversation underscores hardware constraints on IoT devices and differing views on algorithm choices and rollout timelines.

hackernews · owenthejumper · Dec 4, 11:50 · [Discussion](https://news.ycombinator.com/item?id=50759568)

**「Post-Quantum Cryptography Migration Prerequisites」** Post-quantum cryptography migration addresses the future risk of quantum computers breaking widely used public-key algorithms like RSA and ECC, which secure most web traffic and IoT devices. Recent guidance from the NSA and Let&\#x27;s Encrypt has accelerated planning for algorithm transitions, making readiness-checking tools timely for administrators.

**「Impact」** Commenters warn that many IoT devices with limited hardware acceleration may become difficult to upgrade for PQC, raising compatibility concerns for long-term secure communications and suggesting more frequent ECC key rotation as a pragmatic alternative.

**「Community Discussion」** Sanderjd expresses skepticism that the PQC transition may be premature without a quantum computing breakthrough, suggesting the issue is ECC-specific. Mosura reports that IoT devices with limited hardware acceleration face obsolescence and proposes more frequent ECC key rotation as an alternative.

<details><summary>References</summary>
<ul>
<li><a href="https://selfh.st/weekly/2026-12-04/">Self-Host Weekly (4 December 2026 )</a></li>

</ul>
</details>

**Tags**: `#post-quantum-cryptography`, `#security`, `#cryptography`, `#web-security`, `#quantum-computing`

---

<a id="item-tech-news-2"></a>
### [Unsloth v0.1.929-beta adds Qwen4-35B-A3B support and GGUF LoRA training](https://github.com/unslothai/unsloth/releases/tag/v0.1.929-beta) ⭐️ 7.0/10

Unsloth released v0.1.929-beta, adding Qwen4-35B-A3B support \(a 35B MoE model with 3B active parameters, vision, and 1M context\) runnable locally via Dynamic GGUFs starting at ~9.3 GB RAM/VRAM, alongside two new inference engines \(ExLlamaV3 and Strata\) and direct LoRA training on GGUFs. The beta introduces quant performance metrics \(UD-Q4\_K\_XL scoring 95.0% top-1% in evaluation\), FP8 full fine-tuning on L4 and RTX 40 GPUs, and GGUF LoRA adapters that can be loaded atop base models for chat, with platform fixes for Intel Macs, macOS 13 Apple Silicon, and Windows. Additional changes include Docker images with compiled bytecode to avoid Python recompilation on container start, and the \`gguf\_packed = True\` flag now loading diverse GGUF architectures such as DeepSeek-V4.1 and Gemma 3.

github · danielhanchen · Dec 4, 06:30

**「Background」** Unsloth is an open-source toolkit and desktop app for running and fine-tuning open models locally, with integrations around llama.cpp and Hugging Face libraries such as Transformers and TRL. The v0.1.929-beta release extends that local workflow to new model formats, inference engines, and GGUF-based training.

**「Impact」** Developers can train LoRA adapters on GGUF models and load them in chat, with Unsloth saving adapters as llama.cpp LoRA GGUF files; however, GGUF training is not available on macOS, limiting this capability for Apple Silicon users.

<details><summary>References</summary>
<ul>
<li><a href="https://unsloth.ai/">Unsloth - Run and Train Models Locally</a></li>
<li><a href="https://github.com/unslothai/unsloth">GitHub - unslothai/ unsloth : Local UI to run and train LLMs and...</a></li>

</ul>
</details>

**Tags**: `#unsloth`, `#large-language-models`, `#fine-tuning`, `#gguf`, `#qwen4`

---

<a id="item-tech-news-3"></a>
### [Unsloth v0.1.928-beta adds Qwen4 35B-A3B, new inference engines, and GGUF LoRA training](https://github.com/unslothai/unsloth/releases/tag/v0.1.928-beta) ⭐️ 7.0/10

Unsloth v0.1.928-beta, a beta release for local LLM developers, adds support for Qwen4-35B-A3B, a 35B MoE model with 3B active parameters, vision, and 1M-token context, runnable via Dynamic GGUFs starting at about 9.3 GB of RAM/VRAM. It also ships two new inference engines—ExLlamaV3 for EXL3 models and Strata for GGUFs—and enables LoRA training directly on downloaded GGUFs, with finished adapters savable as llama.cpp LoRA GGUFs. Other changes include FP8 full fine-tuning on L4 and RTX 40 GPUs, image and video search in knowledge bases using EmbeddingGemma 2, and backend support for macOS 13 Apple Silicon without MLX. GGUF training is not available in the Mac app, and the release remains beta software.

github · danielhanchen · Dec 4, 04:51

**「New capabilities in Unsloth v0.1.928-beta」** This release enables LoRA training directly on downloaded GGUF files, with adapters saved as quantized chat models. It also adds two new inference engines—ExLlamaV3 for EXL3 and Strata for GGUF—alongside support for Qwen4 35B-A3B, a 35-billion-parameter Mixture-of-Experts model with vision and 1-million-token context.

**「Impact」** Developers can now run Qwen4-35B-A3B — a 35B MoE model with 3B active parameters, vision, and 1M-token context — locally using Unsloth&\#x27;s Dynamic GGUFs starting at ~9.3 GB RAM/VRAM, and train LoRA adapters directly on downloaded GGUFs \(except on macOS\). Two new inference engines, ExLlamaV3 for EXL3 models and Strata for GGUFs, are installable from Settings, and FP8 full fine-tuning now runs on L4 and RTX 40 GPUs with ~8.9% less step time than bf16. Docker images ship precompiled bytecode, eliminating per-start Python recompilation.

<details><summary>References</summary>
<ul>
<li><a href="https://unsloth.ai/docs/models/qwen4">Qwen4 35B-A3B: How to Run Locally | Unsloth Documentation</a></li>
<li>unsloth/unsloth - Docker Image</li>

</ul>
</details>

**Tags**: `#llm-inference`, `#moe-models`, `#gguf`, `#lora-fine-tuning`, `#inference-engines`

---

<a id="item-tech-news-4"></a>
### [LiteLLM v1.108.25 LTS patch fixes Gemini, Copilot, and cost tracking](https://github.com/BerriAI/litellm/releases/tag/v1.108.25) ⭐️ 7.0/10

BerriAI released litellm v1.108.25, an LTS patch containing 13 pull requests with fixes and one action-required change for Vertex AI/Gemini users. The proxy now requires GEMINI\_API\_BASE to be set on the proxy rather than passing api\_base per request to /v1beta/agents, and that endpoint returns HTTP 400 if a request sets the Gemini endpoint in litellm\_params\_template. The release also adds lite credentials connect for linking a GitHub Copilot account from the CLI and fixes GitHub Copilot authentication, ollama\_chat tool-call replay, Responses API errors, and streamed cost reporting.

github · litellm-release\[bot\] · Dec 4, 22:08

**「LiteLLM LTS context」** LiteLLM is a proxy and SDK that routes requests to multiple LLM providers, and its LTS channel is intended to track the latest maintenance patch. This release follows v1.108.24 and is a focused patch rather than a feature release.

**「Impact」** Operators using Vertex AI or Gemini through /v1beta/agents must move api\_base configuration to GEMINI\_API\_BASE before upgrading to avoid 400 responses, while GitHub Copilot and streamed-cost users receive targeted fixes.

**Tags**: `#litellm`, `#LLM`, `#Gemini`, `#Vertex AI`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China shuts dozens of golf courses in largest crackdown](https://www.cnbc.com/2026/12/04/china-golf-course-shutdown.html) ⭐️ 7.0/10

China has closed at least 18 golf courses and may shut 20–30 more in what industry observers call the largest regulatory crackdown on the sport, citing government orders without public explanation.

rss · CNBC Finance · Dec 4, 05:17

**「Background」** A 2025 State Council notice ordered the &quot;cleanup, rectification and standardized management of golf courses,&quot; reflecting Beijing&\#x27;s broader land-use tightening amid a real estate slump and anti-corruption drive targeting displays of wealth.

**「Impact」** Thousands of jobs at clubs and related businesses are at risk, while the closures remove facilities from a market of roughly 720,000 dedicated golfers and 4.8 million recreational players.

**Tags**: `#Golf industry`, `#China`, `#Regulation`, `#Land use`, `#Economic policy`

---