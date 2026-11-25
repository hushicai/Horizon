---
layout: default
title: "Horizon Summary: 2026-11-25 (ZH)"
date: 2026-11-25
lang: zh
---

> 从 79 条内容中筛选出 6 条重要资讯。

---

**AI 技术与实践**
1. [Neo4j 与欧洲合作伙伴构建可信 AI 架构，TraceMap 试点落地食品安全溯源](#item-ai-tech-1) ⭐️ 7.0/10

**科技新闻**
1. [GPT-6.2 用代码生成蛋白设计，OpenAI 称五个靶点检出结合](#item-tech-news-1) ⭐️ 8.0/10
2. [vCenter 9.8 免鉴权漏洞被零日利用](#item-tech-news-2) ⭐️ 8.0/10
3. [Unsloth v0.1.924-beta：Inkling 2 Mini 微调提速 3 倍、显存降低 50%](#item-tech-news-3) ⭐️ 7.0/10
4. [利用 Astra 和 Codex 寻找遥远行星](#item-tech-news-4) ⭐️ 7.0/10

**财经新闻**
1. [Kalshi 永续合约交易量连续两天超越预测市场](#item-finance-news-1) ⭐️ 8.0/10

---

## AI 技术与实践

<a id="item-ai-tech-1"></a>
### [Neo4j 与欧洲合作伙伴构建可信 AI 架构，TraceMap 试点落地食品安全溯源](https://neo4j.com/blog/government/trusted-ai-for-european-institutions/) ⭐️ 7.0/10

Neo4j 与 GraphAware、deepset、Edgeless Systems 在 2026 年 11 月 Graph Day Brussels 上展示面向欧洲公共机构的可信 AI 参考架构：以 Neo4j 知识图谱为核心数据层，GraphAware Intelligence Analysis 提供实体解析与调查工作流，Haystack 负责检索编排，Edgeless Systems 通过机密计算保护推理时数据。欧洲委员会 TraceMap 试点已于 2026 年 3 月向成员国主管部门开放，利用该技术栈关联食品操作员、产品与批次，协助识别并召回受污染婴幼儿配方奶粉。文章属于架构宣传与试点介绍，未提供代码、延迟或吞吐指标。

rss · Neo4j Blog · 11月24日 09:14

**「核心机制与架构」** 架构分四层：① Neo4j 图数据库存储实体与关系，支撑跨系统、跨国的关联查询；② GraphAware Intelligence Analysis 在图之上封装数据集成、可视探索、实体解析（跨源同一实体去重）与调查分析工具，面向分析师而非全自动决策；③ deepset Haystack 作为 RAG 编排层，把文档检索、提示构建、LLM 调用串联；④ Edgeless Systems 以机密计算（TEE）运行 LLM，保证推理过程中的数据不被宿主或云厂商访问。TraceMap 实战中，图层整合现有 EU 系统（RASFF、TRACES 等），实体解析消除供应商名称拼写差异，Haystack 检索非结构化预警文本，机密计算 LLM 在加密内存中生成调查摘要。合作伙伴声称互操作性已验证，但未公开基线对比或消融实验。

**「工程落地要点」** 适用场景：跨部门、跨国的监管/执法/合规调查，需可审计的证据链与数据主权。接入前提：已有结构化/半结构化数据源可建图，团队接受 GraphAware 许可成本与 Haystack 定制开发，且能部署支持 TEE 的硬件或云实例。主要坑点：实体解析准召高度依赖数据质量，需人工复核；机密计算 LLM 吞吐通常低于明文推理，延迟敏感场景需压测；架构为参考设计，非交钥匙交付，集成与运维仍需自行规划。

**「待解问题」** 文章未披露 TraceMap 试点的量化指标（召回率、误报率、端到端延迟），也未说明 GraphAware 实体解析在多语言、缩写、缺失字段下的具体表现；机密计算 LLM 与 Haystack 的集成细节（模型规模、量化、密钥管理）未公开，后续是否开源或提供托管服务不明。

**标签**: `#knowledge-graph`, `#entity-resolution`, `#RAG`, `#confidential-computing`, `#trustworthy-ai`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [GPT-6.2 用代码生成蛋白设计，OpenAI 称五个靶点检出结合](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/) ⭐️ 8.0/10

OpenAI 在博客中称，向 GPT-6.2 提供五个目标蛋白的三维结构并标注期望的 minibinder 结合位置后，它无需专用蛋白 AI 模型就能编写代码、生成候选 minibinder 的三维设计，其实验室测试在这五个靶点上发现了结合证据。这属于厂商自述的实验结果，目前没有独立复现或第三方测量。同一篇说明还指出，要把三维设计变成可进实验室测试的蛋白，仍需借助 SolubleMPNN 等专用模型给出氨基酸序列，并用其他专用模型筛选候选。

hackernews · acossta · 11月24日 21:02 · [社区讨论](https://news.ycombinator.com/item?id=50634658)

**「背景：蛋白质设计与专用 AI 模型」** 蛋白质设计旨在创建能与特定靶标结合的新型蛋白（如微结合蛋白 minibinder）。传统上，这依赖专用深度学习模型：例如 ProteinMPNN 根据三维骨架反推氨基酸序列，SolubleMPNN 则在序列设计中显式优化溶解度与表达产量，以降低包涵体形成风险。这些模型各自承担子任务（结构预测、序列设计、亲和力筛选），研究者需自行编写胶水代码串联流程。

**「影响」** 对从事蛋白设计的团队来说，可操作的依据是：按现有描述，GPT-6.2 更适合充当串联各专用模型的编排层，序列生成和候选筛选仍要依赖 SolubleMPNN 等工具，因此把它当作专用蛋白模型的替代品目前缺乏证据支持。

**「社区讨论」** 评论者 fabian2k 和 plaidfuji 都指出，按文中流程 GPT-6.2 更像连接各专用模型的“胶水层”，而非取代它们，plaidfuji 认为“超越专用模型”的说法为时过早。joe-esquibel 则称其实验生物学对照偏少、计算探索偏多；以上均为评论者的个人判断，未经独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://proteinbase.com/protein-design-skills/solublempnn">solublempnn - Protein Design Skills | Proteinbase</a></li>

</ul>
</details>

**标签**: `#AI`, `#Protein Design`, `#Software Engineering`, `#Machine Learning`, `#Open Source`

---

<a id="item-tech-news-2"></a>
### [vCenter 9.8 免鉴权漏洞被零日利用](https://thehackernews.com/2026/11/vmware-vcenter-hit-by-another-critical.html) ⭐️ 8.0/10

VMware vCenter 的 vmdir 目录服务存在 CVE-2026-123903 免鉴权漏洞，CVSS 9.8，攻击者可在未授权情况下绕过认证直接进入系统。此漏洞已在几天前被零日利用。Broadcom 近期发布了包括该漏洞在内的 23 个补丁。

telegram · zaihuapd · 11月24日 14:50

**「漏洞背景」** 该漏洞位于 VMware vCenter 的目录服务 vmdir，被描述为可绕过认证的严重问题，CVSS 评分为 9.8，只要能访问 vCenter 就可能直接进入系统。公开漏洞库在 2026 年 11 月 23 日收录了 CVE-2026-123903，但页面标注“无已知利用”，与源文所称该漏洞几天前已被零日利用存在信息差异。

**「影响」** 企业必须立即应用 Broadcom 的补丁以防止攻击者利用该漏洞绕过鉴权并获得系统根访问权限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://vulners.com/cve/CVE-2026-123903">CVE-2026-123903 - vulnerability database | Vulners.com</a></li>
<li><a href="https://securityonline.info/cve-watchtower/cve-2026-123903/">CVE-2026-123903: VMware vCenter, CVSS 9.8</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability`, `#vmware`, `#vcenter`, `#authentication-bypass`

---

<a id="item-tech-news-3"></a>
### [Unsloth v0.1.924-beta：Inkling 2 Mini 微调提速 3 倍、显存降低 50%](https://github.com/unslothai/unsloth/releases/tag/v0.1.924-beta) ⭐️ 7.0/10

Unsloth 发布 v0.1.924-beta 版本，使 Inkling 2 Mini 的 LoRA/QLoRA 微调速度提升约 3 倍、显存占用降低 50%，可在 Kaggle 免费的 2 块 T4 上训练（约 26 秒/步），但单块 15 GB T4 仍不够。该版本还加速了小批量下的 adamw\_8bit（每步最多快 12%）和 T4 上的 Z-Image LoRA 训练（1.7 倍），并新增跨 GPU 的张量、流水线与上下文并行。Inkling 2 现支持导出合并 16 位模型和 GGUF，但 merged\_4bit 仍不受支持，GGUF 导出约需 150 GB 可用磁盘空间。

github · danielhanchen · 11月24日 14:38

**「背景」** Unsloth 是一个广泛使用的开源库，专注于通过内核级优化和显存节省技术加速大语言模型（LLM）的微调。此前的 v0.1.923-beta 版本已支持多种模型架构的 LoRA/QLoRA 训练，而本次 v0.1.924-beta 版本在 Inkling 2 Mini 等新模型的适配、优化器效率、多 GPU 并行训练以及聊天模型评估工具上做了进一步增强。

**「影响」** 使用 Inkling 2 Mini 微调的开发者现在可在 Kaggle 免费的 2x T4 实例上训练，单块 15 GB T4 无法运行；导出 17.5 GB q4\_k\_m GGUF 约需 150 GB 空闲磁盘，建议改用 Colab A100。由于 merged\_4bit 导出仍不可用，用户需改用 merged\_16bit 或 GGUF。

**标签**: `#fine-tuning`, `#LLM`, `#optimization`, `#unsloth`, `#Inkling`

---

<a id="item-tech-news-4"></a>
### [利用 Astra 和 Codex 寻找遥远行星](https://openai.com/index/searching-for-distant-planets-with-astra) ⭐️ 7.0/10

两位业余天文学家利用 OpenAI 的 Codex 和 Astra，分析了 NASA Kepler 和 TESS 的公开数据，识别出潜在的新系外行星。该研究使用了 NASA Kepler 和 TESS 卫星提供的公开天文数据作为分析对象。

rss · OpenAI News · 11月24日 11:00

**「OpenAI 的系外行星搜索案例」** 这一案例的前提是，传统上分析 NASA 的 Kepler 和 TESS 等太空望远镜公开数据，往往需要专业天文学知识和机构级计算资源。OpenAI 介绍了两位业余天文学家如何使用 Codex 和 Astra 处理这些数据，以寻找潜在的新系外行星。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/searching-for-distant-planets-with-astra/">Searching for distant planets with Astra - OpenAI</a></li>
<li><a href="https://explainx.ai/blog/openai-astra-codex-exoplanet-kepler-tess-november-2026">OpenAI: Astra + Codex Exoplanet Search (Nov 2026) | explainx ...</a></li>
<li><a href="https://emergent.sh/news/astra-discovers-exoplanets-nasa-kepler-tess">Astra Discovers Exoplanets in NASA Kepler and TESS Data</a></li>

</ul>
</details>

**标签**: `#AI applications`, `#scientific computing`, `#astronomy`, `#Codex`, `#citizen science`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [Kalshi 永续合约交易量连续两天超越预测市场](https://www.cnbc.com/2026/11/24/kalshi-perps-volume-prediction-markets.html) ⭐️ 8.0/10

美国受监管交易所 Kalshi 的永续合约（perps）名义交易量在周四达到 34 亿美元，连续第二天超过其预测市场（事件合约）的 30 亿美元，标志着首个美国批准的永续合约平台交易活跃度快速上升。

rss · CNBC Finance · 11月24日 23:03

**「背景」** Kalshi 于 2026 年 5 月获 CFTC 批准上线加密货币永续合约，随后扩展至金属、原油、股指及个股；离岸永续合约 2025 年名义交易量超 90 万亿美元，CME 集团正就批准决定起诉 CFTC。

**「影响」** 若永续合约持续放量，可能改变美国投资者获取个股杠杆敞口的方式，但成交量远超持仓量的现象引发市场效率担忧，且 Coinbase 与 Hyperliquid 入场将终结 Kalshi 的垄断地位。

**标签**: `#derivatives`, `#regulation`, `#prediction-markets`, `#market-structure`, `#fintech`

---