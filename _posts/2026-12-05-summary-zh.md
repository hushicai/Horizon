---
layout: default
title: "Horizon Summary: 2026-12-05 (ZH)"
date: 2026-12-05
lang: zh
---

> 从 95 条内容中筛选出 7 条重要资讯。

---

**AI 技术与实践**
1. [FastPath 账户劫持实时检测卡片](#item-ai-tech-1) ⭐️ 8.0/10
2. [执法情报图知识层](#item-ai-tech-2) ⭐️ 7.0/10

**科技新闻**
1. [Got PQC? 网站引发后量子加密迁移讨论](#item-tech-news-1) ⭐️ 8.0/10
2. [Unsloth v0.1.929-beta 支持 Qwen4-35B-A3B](#item-tech-news-2) ⭐️ 7.0/10
3. [Unsloth v0.1.928-beta 支持 Qwen4 与 GGUF LoRA](#item-tech-news-3) ⭐️ 7.0/10
4. [litellm v1.108.25 LTS 修复 Gemini 配置与 Copilot 登录](#item-tech-news-4) ⭐️ 7.0/10

**财经新闻**
1. [中国多地高尔夫球场突然关闭，业者称规模空前](#item-finance-news-1) ⭐️ 7.0/10

---

## AI 技术与实践

<a id="item-ai-tech-1"></a>
### [FastPath 账户劫持实时检测卡片](https://neo4j.com/blog/graph-data-science/catching-account-takeovers-mid-attack-with-fastpath/) ⭐️ 8.0/10

FastPath 是 Neo4j 图数据科学推出的基于序列的节点嵌入算法，可用于中途检测账户劫持。它利用时间相对的序列嵌入，通过指数衰减权重、观测时间快照以及上下文节点（设备、IP、收款人）让近期事件贡献更大，从而在无大量标签的情况下对比活跃账户与已确认的劫持案例，并通过相似度排序筛选疑似账户。

rss · Neo4j Blog · 12月4日 14:32

**「核心机制」** FastPath 在 Aura Graph Analytics 会话中对每个账户的事件序列生成固定长度向量。关键参数包括 lookback\_horizon（回溯窗口，短配置 48 小时、长配置 7 天）、decay\_rate（衰减率，短 0.1、长 0.5）和 num\_time\_anchors（时间锚点桶数，取 4）。先后两次运行 FastPath，分别得到 fastPathShort 与 fastPathLong 嵌入，随后对每个活跃账户计算其与 30 个已确认劫持账户的余弦相似度的均值，得到 short、long 与 combined 三个得分。通过 top‑K（K=3）最近邻平均相似度进行评分，并按 combined 分数降序排列，即可得到最高分的账户。实验在合成数据集（2000 个账户、48665 条事件、30 个已确认劫持、12 个存活劫持、300 个诱饵）上得到：combined 方案 top12 中捕获 10 个真实存活劫持，top25 中 10 个，零诱饵误报，说明方法在优先列表中有效。最后，图查询可以列出该账户与已确认劫持共享的设备、IP 或收款人，提供可操作的解释。

**「工程要点」** 若项目需要在有限标签情况下实时检测账户劫持，FastPath 可直接在 Neo4j Aura Graph Analytics 中部署，无需大规模训练模型；关键是根据业务攻击速率选取合理的 lookback\_horizon 与 decay\_rate，并适当设置 num\_time\_anchors（3‑5）以平衡细粒度与模糊度。建议定时调度 FastPath 仅对新增事件的账户重新嵌入，因嵌入随观测时间快照而变，仍可与历史向量比较；实验表明可在 top25 的优先列表中将真实劫持捕获率提升至约 83% 且几乎无诱饵误报，适合作为安全分析员的优先审查名单。

**标签**: `#fastpath`, `#graph embeddings`, `#sequence modeling`, `#fraud detection`, `#context nodes`

---

<a id="item-ai-tech-2"></a>
### [执法情报图知识层](https://neo4j.com/blog/government/law-enforcement-intelligence-analysis-seeing-beyond-the-individual-case/) ⭐️ 7.0/10

Neo4j 官方博客介绍 GraphAware Intelligence Analysis：以图原生知识层统一分散的执法记录、做实体消解，支撑战术、运营、战略三层情报，属全栈体系的数据知识工程层。唯一量化案例是某执法机构两周概念验证：用 GraphAware Hume 把逾 1.75 亿个实体与关系导入单图，分析员发现 4 名嫌疑人，其中一人关联到另一起调查中提及的车辆。以上为厂商博文对单一 PoC 的描述，无独立验证或准确率数据。

rss · Neo4j Blog · 12月4日 15:19

**「做法与取舍」** 做法是把电信记录、ANPR 车牌识别读数、公民记录、情报报告与案卷汇入同一张图，用实体消解比对姓名、出生日期、电话、地址与车牌，把指向同一现实实体的记录归并；每条关系保留来源、日期与案件背景，分析员可回溯原始记录，以区分真实关联与过期信息或巧合。战术层支持案件进行中的提问，运营层沉淀可复用的发现，战略层跨案件看模式，文中以旧金山警局公开事件数据说明热力图与时间对比，但未给出结果。建设上主张先连最相关的数据源、验证价值后再扩展。接入前提是自建数据管道与图模型，实体消解误合并会制造错误关联，文中未给准确率、延迟与成本。

**「情报场景图数据库应用要点」** 图数据库与实体解析层可将碎片化执法记录统一为可查询知识图，经 1.75 亿实体的 PoC 验证后可跨案发现隐连接，直接支撑战术、运营、战略三层情报需求。在多源情报关联场景中值得采用，前提是具备可解析的实体属性（姓名、电话、地址、车牌）并愿意进行图建模与实体解析管道建设，可从单一案件挑战起步并逐步扩展数据源与用户。

**「未解问题」** 实体消解的匹配阈值与准确率如何评估、1.75 亿实体图的查询性能与部署成本如何，文中均未说明；作者仅表示验证后会扩大数据源与用户，未给出具体计划。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://neo4j.com/graphaware/hume/">GraphAware Hume | Graph-Powered Intelligence Analysis | Neo 4 j</a></li>

</ul>
</details>

**标签**: `#knowledge graph`, `#entity resolution`, `#Neo4j`, `#graph‑native analytics`, `#law enforcement intelligence`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Got PQC? 网站引发后量子加密迁移讨论](https://www.gotpqc.com/) ⭐️ 8.0/10

Hacker News 上出现了 Got PQC?（gotpqc.com），一个用于检查 PQC 就绪情况的网站，面向需要评估后量子密码迁移的 Web 运维和嵌入式团队。相关讨论很快转向落地难点：有评论者认为 Web 服务可以等待 Let&\#x27;s Encrypt 支持，而大量 IoT 设备受限于现有硬件加速器和低算力 CPU。评论还给出了其他检查入口，包括 Qualys SSL Labs 和 Firefox 开发者工具的安全面板。

hackernews · owenthejumper · 12月4日 11:50 · [社区讨论](https://news.ycombinator.com/item?id=50759568)

**「背景」** 后量子密码学（PQC）是指能抵抗量子计算机攻击的加密算法，美国国家安全局（NSA）已敦促组织尽快采用后量子加密。Let&\#x27;s Encrypt 于 2026 年 12 月 3 日发布了其加密算法更新计划，标志着 Web PKI 基础设施正式开始向 PQC 迁移。

**「影响」** 对 Web 运维者，Got PQC? 可作为迁移前的自检入口；对嵌入式团队，评论强调现有硬件加速器和低算力 CPU 会限制算法选择，迁移前需要确认设备端支持情况。

**「社区讨论」** 评论者对问题定性存在分歧：mosura 认为 Web 端相对容易、IoT 硬件才是难点，并猜测更频繁地轮换 ECC 密钥可能是现实答案；sanderjd 则担心把当前迁移笼统称为 PQC 会混淆问题，认为更可能是 ECC 自身的问题。另有评论者补充了 ismywebsitepostquantum、Qualys SSL Labs 和 Firefox 开发者工具等检查方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://selfh.st/weekly/2026-12-04/">Self-Host Weekly (4 December 2026 )</a></li>
<li><a href="https://pqc101.com/">Post - Quantum Cryptography , Explained</a></li>

</ul>
</details>

**标签**: `#post-quantum-cryptography`, `#security`, `#cryptography`, `#web-security`, `#quantum-computing`

---

<a id="item-tech-news-2"></a>
### [Unsloth v0.1.929-beta 支持 Qwen4-35B-A3B](https://github.com/unslothai/unsloth/releases/tag/v0.1.929-beta) ⭐️ 7.0/10

Unsloth 发布 v0.1.929-beta，面向 AI/ML 工程师新增 Qwen4-35B-A3B 支持、ExLlamaV3 与 Strata 两个推理引擎，以及直接在 GGUF 上训练 LoRA 的能力。该版本是 beta 点版本，并非独立验证的突破性成果；发布说明称 Qwen4-35B-A3B 是 35B MoE、3B 活跃参数，带视觉和 1M 上下文，最小量化约需 9.3 GB 内存/显存，4-bit UD-Q4\_K\_XL 约 35.6 GB 并可在单张 32 GB RTX 5090 上运行。发布说明还称其 4-bit GGUF 在 Unsloth 自家量化评估中得到 95.0% top-1，而 BF16 为 95.3%，这些数字来自官方材料而非独立测量。

github · danielhanchen · 12月4日 06:30

**「背景」** Unsloth 是一个开源的无代码桌面 UI，用于在本地硬件上训练和运行开放模型。v0.1.929-beta 版本在此平台上首次引入了 Qwen4-35B-A3B 支持、GGUF LoRA 训练以及 ExLlamaV3 和 Strata 两种新推理引擎，这些功能的实现依赖于 Unsloth 对模型加载、量化和适配的底层优化。

**「影响」** 现有 Unsloth 用户可在 Windows、macOS 和 Linux 的 Unsloth Desktop 或最新 llama.cpp 中尝试该 35B MoE 模型，并可在非 Mac 的应用中对下载的 GGUF 训练 LoRA 后加载适配器；但应用内 GGUF 训练暂不支持 Mac。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://unsloth.ai/">Unsloth - Run and Train Models Locally</a></li>

</ul>
</details>

**标签**: `#unsloth`, `#large-language-models`, `#fine-tuning`, `#gguf`, `#qwen4`

---

<a id="item-tech-news-3"></a>
### [Unsloth v0.1.928-beta 支持 Qwen4 与 GGUF LoRA](https://github.com/unslothai/unsloth/releases/tag/v0.1.928-beta) ⭐️ 7.0/10

Unsloth 发布 v0.1.928-beta，新增对 Qwen4 35B-A3B 的本地运行支持；该模型为 35B MoE、3B 激活参数、具备视觉能力和 100 万 token 上下文，可通过 Dynamic GGUF 在 Unsloth Desktop 或 llama.cpp 中使用，官方称最小量化约需 9.3 GB RAM/VRAM，4-bit 量化约需 24.1 GB。该版本还加入 ExLlamaV3 与 Strata 两个推理引擎，并允许直接在已下载的 GGUF 上训练 LoRA、保存为 llama.cpp LoRA GGUF 后再与基础 GGUF 一起加载，但 GGUF 训练在 Mac 应用端不可用。训练功能方面，新增约 1.06 字节/元素 AdamW 状态的 \`adamw\_4bit\_unsloth\`、Muon 优化器，以及在 L4 和 RTX 40 系列 GPU 上运行的 FP8 全量微调；这些能力仍处于 beta 阶段。

github · danielhanchen · 12月4日 04:51

**「先决条件与前期发展」** Before this release, Unsloth only provided static GGUF inference and did not support LoRA fine‑tuning on GGUF files. The v0.1.928‑beta adds support for the 35 B‑parameter Qwen4‑35B‑A3B model with vision and a 1 million‑token context, and introduces LoRA training on GGUFs along with the Strata inference engine.

**「GGUFLoRA 训练与 macOS 限制」** v0.1.928-beta 引入了在下载的 GGUF 模型上训练 LoRA 并导出为 llama.cpp LoRA GGUF 的功能，使开发者可在本地硬件上实现便携式微调。然而，应用内的 GGUF 训练在 macOS 上不可用，限制了 Apple Silicon 用户使用该功能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://unsloth.ai/docs/models/qwen4">Qwen4 35B-A3B: How to Run Locally | Unsloth Documentation</a></li>
<li><a href="https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF">unsloth / Qwen 4 - 35 B - A 3 B -GGUF · Hugging Face</a></li>
<li><a href="https://github.com/Niko1221/Strata">GitHub - Niko1221/ Strata : Qwen3.8-Flash-Next on any consumer...</a></li>
<li>unsloth/unsloth - Docker Image</li>

</ul>
</details>

**标签**: `#llm-inference`, `#moe-models`, `#gguf`, `#lora-fine-tuning`, `#inference-engines`

---

<a id="item-tech-news-4"></a>
### [litellm v1.108.25 LTS 修复 Gemini 配置与 Copilot 登录](https://github.com/BerriAI/litellm/releases/tag/v1.108.25) ⭐️ 7.0/10

litellm 发布 LTS 补丁 v1.108.25，共包含 13 个 PR，其中 1 项需要用户操作。使用 Vertex AI/Gemini 的代理部署需改为在代理上设置 GEMINI\_API\_BASE，不能再在 /v1beta/agents 请求中逐次传入 api\_base；若在 litellm\_params\_template 中设置 Gemini 端点，该接口将返回 400（\#56322）。此版本还新增 \`lite credentials connect\` 供开发者在 CLI 关联自己的 GitHub Copilot 账户，并修复 Copilot 自定义 GitHub App/客户端 ID、GHE.com 租户登录、ollama\_chat 工具调用、Responses API 500 及流式 SDK 成本记为 0.0 等问题。

github · litellm-release\[bot\] · 12月4日 22:08

**「litellm v1.108.25 LTS 更新背景」** litellm v1.108.25 是 LitellM 的 LTS 版本，发布于 2026 年 12 月 4 日，包含 13 个 PR，其中 1 项新增、6 项修复和 1 项变更。关键改动包括为 Vertex AI 和 Gemini 调整 /v1beta/agents 接口的 API 基址（GEMINI\_API\_BASE）设置，并引入了 lite credentials connect 功能让用户可在 CLI 中连接 GitHub Copilot 账户，同时修复了 GitHub Copilot 共享登录、单用户连接及 GHE.com 租户问题以及 Ollama 工具调用错误。

**「影响」** 使用 \`ghcr.io/berriai/litellm:lts\` 的部署会随标签更新获得该补丁；升级前应检查 \`/v1beta/agents\` 调用是否仍按请求传入 \`api\_base\`，并迁移到 \`GEMINI\_API\_BASE\`，否则相关请求会被拒绝。

**标签**: `#litellm`, `#LLM`, `#Gemini`, `#Vertex AI`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国多地高尔夫球场突然关闭，业者称规模空前](https://www.cnbc.com/2026/12/04/china-golf-course-shutdown.html) ⭐️ 7.0/10

中国多地高尔夫球场在短时间内突然关闭，亚洲高尔夫行业联合会发言人罗宾逊称已听说 18 家关闭，预计还将有 20 至 30 家停业。多家球场在闭店通知中称依据政府通知，但官方未公开说明哪些球场必须关闭、哪些可以继续运营。

rss · CNBC Finance · 12月4日 05:17

**「背景」** 中国此前已多次整顿高尔夫球场；据中国高尔夫球协会网站引用，国务院 2025 年发出关于球场“清理、整治和规范管理”的通知，但文件本身未公开。

**「影响」** 多家球场只提前数天通知会员，罗宾逊估计数千个工作岗位可能受波及。

**标签**: `#Golf industry`, `#China`, `#Regulation`, `#Land use`, `#Economic policy`

---