---
layout: default
title: "Horizon Summary: 2026-11-24 (EN)"
date: 2026-11-24
lang: en
---

> From 90 items, 8 important content pieces were selected

---

**AI Engineering / Research**
1. [vLLM‑ERNIE 5.5 Flash](#item-ai-tech-1) ⭐️ 9.0/10
2. [Ladybird&\#x27;s First Alpha Release](#item-ai-tech-2) ⭐️ 6.0/10

**Technology News**
1. [Meta AI chief warns of arriving superintelligence](#item-tech-news-1) ⭐️ 9.0/10
2. [Nvidia Reinstates Jensen Huang as CEO](#item-tech-news-2) ⭐️ 8.0/10
3. [Unsloth v0.1.923-beta adds Inkling 2 Mini speed, GRPO training, translation features](#item-tech-news-3) ⭐️ 7.0/10
4. [LightRAG v1.5.8 adds configuration storage with embedding baseline enforcement](#item-tech-news-4) ⭐️ 7.0/10
5. [Graphiti MCP v1.1.4 fixes cross-group UUID handling](#item-tech-news-5) ⭐️ 7.0/10

**Financial News**
1. [Fed&\#x27;s Williams Signals More Rate Hikes &\#x27;Over Time&\#x27; to Fight Inflation](#item-finance-news-1) ⭐️ 8.0/10

---

## AI Engineering / Research

<a id="item-ai-tech-1"></a>
### [vLLM‑ERNIE 5.5 Flash](https://vllm.ai/blog/2026-11-24-ernie-5-5-flash-preview) ⭐️ 9.0/10

vLLM releases a day‑0 plugin that enables instant serving of ERNIE 5.5 Flash Preview, a 280 B MoE model, achieving up to 40 % indexing speed‑up, 1.4× prefill throughput gain and &gt;4.0 acceptance length via speculative decoding. The plugin integrates kernel fusion, MXFP4/FP8 quantization and FlashIndexer acceleration without requiring a fork or model‑specific Docker image.

rss · vLLM Blog · Nov 24, 00:00

**「Method」** The vLLM‑ERNIE plugin registers ERNIE architectures through vLLM’s general\_plugins entrypoint; it ships dedicated fused kernels for VHA cross‑head mixing, Multi‑Router Latent MoE routing, the MultiMax output head and gated attention, delivering 1.55×‑6.53× speed‑up over naive implementations. FlashIndexer adds a lightweight head router and threshold pre‑filtering to reduce sparse‑indexer cost, while the default MXFP4 \(W4A8\) routed experts and FP8 KV cache lower memory footprint. A 3‑layer DSpark draft model proposes up to 7 tokens per step, reaching mean acceptance &gt;4.0 on coding and agent workloads. The plugin leverages vLLM’s existing data‑parallel attention, expert parallelism, PD disaggregation and KV‑cache offloading, so ERNIE 5.5 Flash runs on the standard vLLM server with no extra code.

**「Engineering Takeaway」** Developers can get ERNIE 5.5 Flash running on vLLM 0.32.0 by installing the vLLM‑ERNIE plugin alongside the wheel; no model‑specific Docker or nightly wheel is required. The plugin adds no overhead for non‑ERNIE models because model code loads only when a matching config is present. Adoption is worthwhile for long‑context or MoE‑heavy workloads, but users should budget a short fine‑tuning run \(≈1 B tokens\) for FlashIndexer if they want the 40 % indexing speed‑up.

**Tags**: `#vllm`, `#ernie`, `#moe`, `#inference acceleration`, `#plugin`, `#speculative decoding`, `#quantization`, `#FlashIndexer`, `#kernel fusion`

---

<a id="item-ai-tech-2"></a>
### [Ladybird&\#x27;s First Alpha Release](https://simonwillison.net/2026/Nov/23/ladybird/) ⭐️ 6.0/10

The item covers Ladybird&\#x27;s first alpha release, a new browser project that implements much of its stack in Rust and WebAssembly and runs tabs in separate processes. The first alpha was released for macOS and Linux installation, and the author reported that it felt fast and worked on most tested sites. The post also describes the project&\#x27;s AI-assisted October improvements to Web Platform Tests, including 75,650 additional passes and a reported 7x JetStream 3 WebAssembly speedup. The layer most relevant here is AI-assisted software development and delivery rather than the deployed AI application layer.

rss · Simon Willison · Nov 23, 21:46

**「Method」** Ladybird reportedly used AI coding agents to address missing Web Platform Tests functionality, asking them to make small fixes that accumulated into large gains. The team used Claude Code and Codex for a two-week Rust port of part of LibJS from C++ to 25,000 lines of Rust. In October, it reported moving style and layout to its own thread, landing a new JavaScript JIT, and replacing C++ with Cranelift WebAssembly for a 7x JetStream 3 benchmark boost. The October WPT effort reportedly gained 75,650 passes, with about 30,000 in /css and 10,000 in /editing.

**「Engineering Takeaway」** For AI application developers, the useful signal is that coding agents can help improve large test suites through many small fixes, but the evidence is specific to Ladybird&\#x27;s browser project. The approach may be worth adapting when working on complex web-platform or browser code, though the alpha status, crashes, and security caveats mean it is not yet a production-ready model. Practical limits include occasional crashes, some website incompatibilities, and unresolved service worker behavior.

**「Open Questions」** The post leaves open which specific AI models and versions Ladybird used for the large October Web Platform Tests improvement. It also notes that the first alpha may still crash and that some websites may not work, so compatibility and security readiness remain open.

**Tags**: `#browsers`, `#rust`, `#webassembly`, `#coding-agents`, `#security`

---

## Technology News

<a id="item-tech-news-1"></a>
### [Meta AI chief warns of arriving superintelligence](https://thenextweb.com/news/metas-ai-chief-says-superintelligence-is-arriving-and-control-is-at-risk) ⭐️ 9.0/10

Meta AI chief Alexandr Wang wrote on X that superintelligence is no longer a distant possibility and warned that control over such systems is at risk, citing an AI-assisted proof of the Riemann hypothesis as a milestone. The proof involved mathematician Levent Alpöge, reportedly using Anthropic&\#x27;s Claude and checked Saturday through Lean and Mathlib machine verification, though it currently lacks a human-readable version. Wang said the remaining gap between AI and top human experts may be limited to concrete knowledge, engineering integration, and experiments, and he warned that humans may struggle to control systems capable of infinite self-improvement or surpassing humans by 1000 times. He called for urgent investment in safety, alignment, and protective research.

telegram · zaihuapd · Nov 23, 12:49

**「Background」** Alexandr Wang&\#x27;s warning is notable because he is Meta&\#x27;s chief AI officer and head of its superintelligence lab, positions that connect his public statements to Meta&\#x27;s own advanced AI work. The example he uses, a claimed AI-assisted proof of the Riemann hypothesis checked by the Lean and Mathlib community, shows why machine verification is relevant to debates over whether highly capable AI systems can be trusted or controlled.

**「Impact」** The reported warning could add urgency to safety, alignment, and protective research efforts, though it does not establish that superintelligence has arrived or that the Riemann proof is independently verified. It may also increase public and organizational pressure to clarify AI control and governance approaches.

**Tags**: `#Superintelligence`, `#AI safety`, `#Riemann hypothesis`, `#AI research`, `#Tech news`

---

<a id="item-tech-news-2"></a>
### [Nvidia Reinstates Jensen Huang as CEO](https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html) ⭐️ 8.0/10

Nvidia&\#x27;s board reinstated Jensen Huang as CEO on November 23, 2026, after receiving input from senior U.S. government officials and determining that his return posed no national security risk. The unanimous board decision reversed the earlier removal of Huang, which had occurred just weeks prior.

hackernews · jaz · Nov 23, 14:00 · [Discussion](https://news.ycombinator.com/item?id=50611576)

**「Nvidia CEO Reinstatement」** Two weeks earlier, Jensen Huang had resigned as Nvidia’s president and CEO, a decision the board made after consulting senior U.S. government officials. The board then announced its unanimous decision to reinstate him immediately, saying his return poses no national‑security risk.

**「Impact」** The reinstatement removes leadership uncertainty, allowing Nvidia to maintain its AI chip development roadmap and comply with U.S. export regulations without board-related interruptions.

**「Community Discussion」** Commenters note the board&\#x27;s claim of no national security risk after US government input, while others question the unanimity and suggest the decision reflects legal standards rather than evidence of wrongdoing.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html">Jensen Huang reinstated as Nvidia CEO. Stock skyrockets 31%</a></li>
<li><a href="https://www.nbcnews.com/tech/tech-news/nvidia-reinstates-jensen-huang-rcna610864">Jensen Huang reinstated as Nvidia CEO after Trump calls board</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#Jensen Huang`, `#AI hardware`, `#corporate governance`, `#US government`

---

<a id="item-tech-news-3"></a>
### [Unsloth v0.1.923-beta adds Inkling 2 Mini speed, GRPO training, translation features](https://github.com/unslothai/unsloth/releases/tag/v0.1.923-beta) ⭐️ 7.0/10

Unsloth released v0.1.923-beta, delivering up to 1.9x faster Inkling 2 Mini decoding on 8–12 GB GPUs and 2x more diffusion LoRA samples per second on two GPUs. The update adds AsyncGRPO training 29–40% faster per step, Qwen-Image-Flash images about 14x faster than default Qwen-Image, and FastWan video generation up to 3x faster. New features include audio/subtitle/image translation with on-image rendering, a Knowledge page in Settings, and a single Windows installer supporting x64/ARM64.

github · danielhanchen · Nov 23, 15:40

**「Background」** Unsloth is an open-source framework for accelerated fine-tuning and inference of large language models, designed to run and train models on local hardware with 2–5× faster training speeds and 70% lower VRAM usage than standard frameworks. It provides an open-source UI and an OpenAI-compatible API for local model serving.

**「Impact」** Users with 8–12 GB GPUs gain up to 1.9x faster Inkling 2 Mini decoding, and the single Windows installer auto-selects x64/ARM64 while warning on incompatible processors.

<details><summary>References</summary>
<ul>
<li><a href="https://unsloth.ai/docs">Unsloth Docs | Unsloth Documentation</a></li>
<li><a href="https://deepwiki.com/unslothai/unsloth">unslothai/unsloth - DeepWiki</a></li>

</ul>
</details>

**Tags**: `#unsloth`, `#llm-inference`, `#fine-tuning`, `#diffusion`, `#ai-tooling`

---

<a id="item-tech-news-4"></a>
### [LightRAG v1.5.8 adds configuration storage with embedding baseline enforcement](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8) ⭐️ 7.0/10

The HKUDS LightRAG project shipped v1.5.8, whose main addition is a new configuration storage type that records each workspace&\#x27;s embedding baselines — the embedding space its entity, relationship and chunk vectors were written in — and refuses startup if the embedding model is changed on an existing workspace. The store is selected with LIGHTRAG\_CONFIG\_STORAGE and supports JsonKVStorage, PGKVStorage, MongoKVStorage and OpenSearchKVStorage; left unset it follows LIGHTRAG\_KV\_STORAGE, and because RedisKVStorage is not admitted, Redis deployments fall back to JsonKVStorage with a startup warning. A new anchor file, WORKING\_DIR/config\_storage\_anchor.json, binds the deployment on first start to its configuration backend type and container UUID, so a changed backend, a different database or a replaced database volume is refused rather than silently relocating configuration. These are the project&\#x27;s own release-note claims for a tagged release, not independently measured results, and the same release carries breaking changes: Python 3.11 or later is required, the Ollama-compatible /api/\* routes now require LIGHTRAG\_API\_KEY \(HTTP 403 without it\), the WebUI no longer accepts an API key and needs AUTH\_ACCOUNTS plus a strong TOKEN\_SECRET, chunk sizes below 64 tokens are rejected, failed queries raise instead of returning None, and POST /documents/clear\_cache is replaced by DELETE /documents?clear\_llm\_cache=true. The setup wizard also now generates PostgreSQL from the official pgvector/pgvector image with PGTableGraphStorage, while PGGraphStorage \(Apache AGE\) and the Redis KV and doc-status storages are deprecated but still work with a startup warning, and new offline tools lightrag-migrate-config, lightrag-clear-storage, lightrag-repair-chunk-tracking and lightrag-gc-llm-cache accompany the release.

github · danielaskdd · Nov 23, 22:42

**「Background」** LightRAG keeps its runtime settings in a .env file, and the release notes describe configuration storage as the first step toward gradually moving those settings into backend storage and laying the foundation for later account and permission management. The embedding baseline is the specific hazard this addresses: a workspace&\#x27;s vectors for entities, relationships and chunks are only meaningful in the embedding space they were written in, so the store pins that space per vector target and blocks a model switch on an existing workspace.

**「Impact」** Upgrading an existing deployment requires concrete action rather than a drop-in package bump: Python 3.10 must be replaced with 3.11 or later, Redis users should set LIGHTRAG\_CONFIG\_STORAGE explicitly or accept the JsonKVStorage fallback and its warning, and anyone reaching the server through Open WebUI or the WebUI must configure AUTH\_ACCOUNTS and a strong TOKEN\_SECRET, since a server protected by LIGHTRAG\_API\_KEY alone now shows a configuration guidance page instead of the application. Library callers of aquery\(\), query\(\), aquery\_llm\(\) and query\_llm\(\) must catch exceptions instead of testing for None or status == &quot;failure&quot;, and a workspace that needs a different embedding model can no longer be reused in place. Operators should also keep WORKING\_DIR persistent and include the anchor file in backups, because a lost anchor rebinds on the next start with only a warning, and intentional rebinding requires stopping every server and deleting the file. One caveat on completeness: the published notes are cut off mid-sentence while explaining the newly reserved \`$\` workspace prefix, so the full migration instruction for those workspaces is not available in the supplied text.

**Tags**: `#lightrag`, `#configuration-storage`, `#embedding-baselines`, `#vector-storage`, `#kv-backends`

---

<a id="item-tech-news-5"></a>
### [Graphiti MCP v1.1.4 fixes cross-group UUID handling](https://github.com/getzep/graphiti/releases/tag/mcp-v1.1.4) ⭐️ 7.0/10

Graphiti released version 1.1.4 of its MCP server, which requires graphiti-core version 0.32.0 or newer. The release fixes a security-related UUID handling bug by ensuring MCP tools send the selected group to graphiti-core 0.32.0, so a UUID from another group causes an error without reading or changing that group&\#x27;s data. The affected tools include delete\_episode, get\_episode\_entities, get\_entity\_edge, delete\_entity\_edge, and summarize\_saga. The release also updates dependencies and documentation.

github · mehulp93 · Nov 23, 21:44

**「Background」** The fix concerns how the MCP server sends a selected group to graphiti-core for group-scoped operations. MCP server version 1.1.4 requires graphiti-core version 0.32.0, and the Docker images use graphiti-core 0.32.0. The change affects the episode, entity edge, and saga tools that use group-related UUIDs.

**「Impact」** The security fix gives developers using Graphiti&\#x27;s MCP server a concrete reason to upgrade, because MCP server 1.1.4 requires graphiti-core 0.32.0. The practical consequence is that an incorrect UUID from another group causes an error and does not read or change that group&\#x27;s data. Developers must upgrade to MCP server version 1.1.4 and graphiti-core version 0.32.0 or later, while Docker users receive graphiti-core version 0.32.0 through the updated images.

**Tags**: `#graphiti`, `#MCP`, `#security`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed&\#x27;s Williams Signals More Rate Hikes &\#x27;Over Time&\#x27; to Fight Inflation](https://www.cnbc.com/2026/11/23/john-williams-fed-inflation-rate-hikes.html) ⭐️ 8.0/10

New York Fed President John Williams said policymakers have &quot;more work to do&quot; to return inflation to the Fed&\#x27;s 2% target and signaled further rate increases can happen &quot;over time,&quot; saying he is confident inflation will near 2% in 2027 and reach it in 2028. His remarks precede the Dec. 8-9 FOMC meeting, where markets fully price in a quarter-percentage-point rate increase from the current 3.75%-4% target range.

rss · CNBC Finance · Nov 23, 21:02

**「Background」** Williams attributed current price pressures to the Iran conflict, AI-related goods demand, and tariffs—whose effects he said have &quot;largely abated&quot;—and said there is &quot;little evidence&quot; AI will cause more persistent inflation.

**Tags**: `#MonetaryPolicy`, `#Inflation`, `#FederalReserve`, `#InterestRates`, `#Economy`

---