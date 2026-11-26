---
layout: default
title: "Horizon Summary: 2026-11-26 (EN)"
date: 2026-11-26
lang: en
---

> From 81 items, 5 important content pieces were selected

---

**Technology News**
1. [Anthropic&\#x27;s GRH Lean verification reduced 99.56%](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic migrates Messages API from Python to Rust](#item-tech-news-2) ⭐️ 8.0/10
3. [Hugging Face TRL v1.19.0 adds multi-teacher distillation](#item-tech-news-3) ⭐️ 7.0/10
4. [Unsloth v0.1.925‑beta: performance and bug fixes](#item-tech-news-4) ⭐️ 7.0/10

**Financial News**
1. [OpenAI IPO Odds Shift to 2027](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anthropic&\#x27;s GRH Lean verification reduced 99.56%](https://github.com/lsernau/grh-lean) ⭐️ 8.0/10

Anthropic reports a Lean formalization of GRH-related mathematics achieving a 99.56% proof size reduction from 17 million to 76,000 lines, with enhanced readability and documentation. The work introduces a clear separation between known and new mathematics, aiming to improve the digestibility of the formal verification artifact.

hackernews · nb-t · Nov 25, 21:48 · [Discussion](https://news.ycombinator.com/item?id=50648050)

**「Background」** The shorter Lean artifact follows an earlier AI-assisted formalization of the generalized Riemann hypothesis that was claimed to exceed 17 million lines and remains unconfirmed. Anthropic mathematician Levent Alpöge also said the viral 250,000-page figure for the proof was a joke and acknowledged unnecessary material in the formal submission.

**「Impact」** The 99.56% proof size reduction from 17 million to 76,000 lines directly reduces the time and expertise needed to examine the GRH formal proof, enabling faster iteration by Lean users and researchers.

**「Community Discussion」** Community member spootydooty reports that the proof&\#x27;s clear &\#x27;known math&\#x27; versus &\#x27;new math&\#x27; split and extensive human-readable documentation greatly improve digestibility.

<details><summary>References</summary>
<ul>
<li><a href="https://phys.org/news/2026-11-sacred-mathematics-riemann-hypothesis-ai.html">&#x27;The sacred object in mathematics&#x27;: The Riemann hypothesis , AI and...</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/anthropic-mathematician-riemann-proof-joke">Anthropic mathematician says 250,000-page Riemann proof &#x27;was...</a></li>

</ul>
</details>

**Tags**: `#formal-verification`, `#lean-theorem-prover`, `#ai-assisted-mathematics`, `#generalized-riemann-hypothesis`, `#proof-engineering`

---

<a id="item-tech-news-2"></a>
### [Anthropic migrates Messages API from Python to Rust](https://aihot.news/daily/2026-11-26) ⭐️ 8.0/10

Anthropic migrated its Messages API from Python to Rust, using the production system itself as a validator. Traffic grew from roughly 2024 to late 2026 about 1800×. After migration, per-request CPU usage dropped approximately 70%, first-token median latency decreased about 20%, with no service downtime or frozen feature development.

rss · AIHOT 日报 · Nov 26, 00:00

**「Background」** Anthropic&\#x27;s Messages API handles user-facing AI interactions at scale, serving as the primary interface for model requests.

**「Impact」** The Rust migration lowered per-request CPU usage by approximately 70%, reducing compute costs for Anthropic&\#x27;s API consumers while keeping service continuously available.

**Tags**: `#Rust migration`, `#API engineering`, `#Anthropic`, `#performance optimization`, `#AI infrastructure`

---

<a id="item-tech-news-3"></a>
### [Hugging Face TRL v1.19.0 adds multi-teacher distillation](https://github.com/huggingface/trl/releases/tag/v1.19.0) ⭐️ 7.0/10

Hugging Face released version 1.19.0 of its TRL library, adding multi-teacher distillation and agent support to DistillationTrainer for developers training teacher-based models. The trainer accepts a dictionary of teacher models and uses each example&\#x27;s teacher\_id column to choose the teacher that scores its completion, with the fusion stage from MOPD, and it can use environment\_factory with the same contract as GRPOTrainer for stateful environments. The release also added Inkling 2 Mini support, faster AsyncGRPO packing and packed SFT, and fixes for stop tokens and chat templates, while some features require newer dependencies such as transformers&gt;=5.24.0.

github · qgallouedec · Nov 25, 17:28

**「Background: Key Changes in trl v1.19.0」** Version 1.19.0 of Hugging Face&\#x27;s trl library adds multi‑teacher distillation and agent support via a new DistillationTrainer that reads a teacher\_id column and accepts an environment\_factory, implementing MOPD for the fusion stage. It also introduces faster AsyncGRPO packing using array operations, supports Inkling 2 Mini, raises minimum dependency versions, and fixes issues such as fine‑tuned models stopping at the end‑of‑turn token and pathological long answers.

**「Impact」** For developers using TRL, the concrete consequence is that multi-teacher distillation and stateful agent distillation are now available through DistillationTrainer, though datasets need a teacher\_id column and integration work may be needed. The release also reports faster packed SFT and AsyncGRPO packing, including improved tokens per step on tested hardware, so teams should check compatibility with required dependency versions such as peft&gt;=0.18.0 and accelerate&gt;=1.12.0.

**Tags**: `#trl`, `#distillation`, `#multi-teacher`, `#open-source`

---

<a id="item-tech-news-4"></a>
### [Unsloth v0.1.925‑beta: performance and bug fixes](https://github.com/unslothai/unsloth/releases/tag/v0.1.925-beta) ⭐️ 7.0/10

Unsloth v0.1.925‑beta announces major performance improvements for fine‑tuning Inkling 2 Mini: fine‑tuning is up to 3× faster, VRAM usage drops by about 50% with LoRA or QLoRA, and new parallel training options \(tensor, pipeline, context\) across GPUs. It also adds faster AdamW steps \(≈12% less per step on L4\), Z‑Image LoRA acceleration \(1.7× per step on T4\), and native FSDP2/Full fine‑tuning reductions \(17–21% less per step on 2×T4\). These changes help ML practitioners build larger or more efficient models while fixing bugs and improving chat stability.

github · danielhanchen · Nov 25, 14:13

**「Technical Background」** Unsloth is a fine‑tuning library for LLMs that applies LoRA/QLoRA adapters and leverages distributed training tools like FSDP and FlexAttention. Earlier beta versions were slower, consumed more VRAM, and lacked proper GPU parallelism; this release incorporates optimized attention kernels, multi‑GPU tensor/pipeline/context training, and bug fixes for Inkling 2 Mini finetuning.

**「User Impact」** With v0.1.925‑beta, training on Ampere or newer GPUs benefits from FlexAttention, delivering about 15% faster per step on L4. On 2× T4, native FSDP2 cuts fine‑tuning time by 17–21%; Z‑Image LoRA training on T4 is 1.7× faster per step; and AdamW steps reduce by up to 12%. Consequently, Inkling 2 Mini can be trained 3× faster with 50% less VRAM, enabling runs on laptops with 8 GB VRAM and improving chat reliability. Users must confirm their compute backend is supported—e.g., Linux X11 with NVIDIA drivers 590+—or the setting will be greyed out with an explanation of why it cannot run.

**Tags**: `#fine-tuning`, `#Unsloth`, `#LLM`, `#quantization`

---

## Financial News

<a id="item-finance-news-1"></a>
### [OpenAI IPO Odds Shift to 2027](https://www.cnbc.com/2026/11/25/openai-ipo-odds-2027-prediction-markets.html) ⭐️ 7.0/10

Prediction markets now estimate a roughly 28% chance OpenAI will IPO by June 2027, down from over 50% earlier, as OpenAI reportedly pursued a $1.25 trillion valuation and pared its funding goal to $20 billion.

rss · CNBC Finance · Nov 25, 17:08

**「Background」** OpenAI reportedly filed confidentially for an IPO in June and then said in September that it would not pursue a 2026 public debut, while its rival Anthropic has struggled since its recent market debut.

**Tags**: `#OpenAI IPO`, `#Prediction markets`, `#Tech valuation`, `#Funding round`, `#Anthropic`

---