---
layout: default
title: "Horizon Summary: 2026-11-26 (ZH)"
date: 2026-11-26
lang: zh
---

> 从 81 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [Anthropic 的 GRH Lean 证明大幅压缩](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic 将 Messages API 从 Python 迁至 Rust](#item-tech-news-2) ⭐️ 8.0/10
3. [Hugging Face TRL v1.19.0 支持多教师与智能体蒸馏](#item-tech-news-3) ⭐️ 7.0/10
4. [Unsloth v0.1.925-beta 发布 Inkling 2 Mini 微调优化](#item-tech-news-4) ⭐️ 7.0/10

**财经新闻**
1. [Kalshi 预测市场：OpenAI 在 2027 年中前 IPO 概率降至约 28%](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic 的 GRH Lean 证明大幅压缩](https://github.com/lsernau/grh-lean) ⭐️ 8.0/10

该分析称，Anthropic 的 Lean 形式化验证将 GRH 相关数学工作的证明从 1700 万行压缩到约 76000 行，压缩比例达到 99.56%。此次改进还强调增强可读性、文档，并区分了已知数学和新数学。

hackernews · nb-t · 11月25日 21:48 · [社区讨论](https://news.ycombinator.com/item?id=50648050)

**「背景」** 广义黎曼假设（GRH）是黎曼假设的推广，涉及狄利克雷 L 函数零点的分布，是数论中的核心未解问题。Anthropic 此前曾发布一个基于 Lean 4 的 GRH 相关数学形式化证明，代码量约 1700 万行（约 25 万页），但该版本包含大量冗余且可读性较差。Horizon 此前的摘要曾提及该 1700 万行版本的存在及其可读性问题。

**「社区反应」** 有评论者称赞更易读的证明和“已知数学”与“新数学”分离。也有人质疑这是否只是 LLM 的证明压缩或“golf”行为，以及是否真正解决了大而无用的证明问题。还有评论希望数学家能写出真正理解的核心证明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Riemann_hypothesis">Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://phys.org/news/2026-11-sacred-mathematics-riemann-hypothesis-ai.html">&#x27;The sacred object in mathematics&#x27;: The Riemann hypothesis , AI and...</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/anthropic-mathematician-riemann-proof-joke">Anthropic mathematician says 250,000-page Riemann proof &#x27;was...</a></li>

</ul>
</details>

**标签**: `#formal-verification`, `#lean-theorem-prover`, `#ai-assisted-mathematics`, `#generalized-riemann-hypothesis`, `#proof-engineering`

---

<a id="item-tech-news-2"></a>
### [Anthropic 将 Messages API 从 Python 迁至 Rust](https://aihot.news/daily/2026-11-26) ⭐️ 8.0/10

Anthropic 发布工程复盘，说明其 Messages API 已从 Python 迁移到 Rust，并把生产系统本身作为校验器。Anthropic 称该 API 流量从 2024 年初到 2026 年秋增长约 1800 倍，迁移后每请求 CPU 降低约 70%，首 token 中位时间缩短约 20%，且迁移期间未停服或冻结功能开发。这些性能和迁移结果来自 Anthropic 的复盘，尚未提供独立验证。

rss · AIHOT 日报 · 11月26日 00:00

**「背景」** Messages API 是 Anthropic 面向应用调用模型的接口，将高流量服务从 Python 迁移到 Rust 通常要同时验证性能收益和请求兼容性。把生产系统作为校验器，意味着用真实生产流量检查新旧实现是否一致，而不是只依赖离线测试。

**标签**: `#Rust migration`, `#API engineering`, `#Anthropic`, `#performance optimization`, `#AI infrastructure`

---

<a id="item-tech-news-3"></a>
### [Hugging Face TRL v1.19.0 支持多教师与智能体蒸馏](https://github.com/huggingface/trl/releases/tag/v1.19.0) ⭐️ 7.0/10

Hugging Face 的 TRL 发布 v1.19.0，DistillationTrainer 现在接受教师模型字典，并由样本的 teacher\_id 列选择评分教师，实现 MOPD 的融合阶段；同时新增 environment\_factory，使智能体可在有状态环境中被蒸馏。该版本还修复了 BFD packing 下 SDPA 跨整批注意的问题，官方基准中 H100 上 Qwen3-1.7B 的每步耗时从 2.06 秒降至 1.02 秒，Trainium2 上原本崩溃的配置可运行。另新增 Inkling 2 Mini 支持，示例用单张 H100 做 53 分钟 LoRA SFT，将模拟时钟读取准确率从 0% 提升到 87.0%，但需 transformers&gt;=5.24.0。

github · qgallouedec · 11月25日 17:28

**「背景：多教师蒸馏」** 在 Hugging Face 的 trl 库 v1.19.0 发布之前，DistillationTrainer 的教师蒸馏能力相对有限，而 GRPOTrainer 已经支持通过 environment\_factory 与状态化环境交互。v1.19.0 现在让 DistillationTrainer 能接收 teacher 的字典，并让每个示例通过 teacher\_id 列选择对应的教师进行评分，同时借鉴 GRPOTrainer 的环境合约支持智能体蒸馏。这也引入了 MOPD 的多教师蒸馏融合阶段。

**「升级注意」** 依赖 vLLM 的 AsyncGRPO 用户需将 vLLM 限制在 &gt;=0.23.0,&lt;0.35.0；文档中的 vllm serve 命令现在要加 --gpu-memory-utilization 0.9，因为 0.34 的默认值 1.0 会在首次权重同步时 OOM。升级还需满足 peft&gt;=0.18.0 和 accelerate&gt;=1.12.0。

**标签**: `#trl`, `#distillation`, `#multi-teacher`, `#open-source`

---

<a id="item-tech-news-4"></a>
### [Unsloth v0.1.925-beta 发布 Inkling 2 Mini 微调优化](https://github.com/unslothai/unsloth/releases/tag/v0.1.925-beta) ⭐️ 7.0/10

Unsloth 于 2026 年 11 月 25 日发布了 v0.1.925-beta，该版本面向使用 Unsloth 的机器学习实践者，主要改进了 Inkling 2 Mini 的微调速度和显存使用。发布内容称，使用 LoRA 或 QLoRA 微调 Inkling 2 Mini 现在约快 3.1 倍，显存降低约 50%，并支持导出为 GGUF 或合并后的 16-bit 模型。该版本还新增了 Inkling 2 Mini 的多 GPU tensor、pipeline 和 context parallel 训练支持，并带来更快的 adamw\_8bit、Z-Image LoRA 训练和推理修复。

github · danielhanchen · 11月25日 14:13

**「背景」** Unsloth 的微调工具通常围绕 LoRA 或 QLoRA 降低显存需求，并支持 GGUF 或 16-bit 模型导出。此前，Inkling 2 Mini 的微调支持也伴随着 LoRA、QLoRA、Kaggle 2x T4 等资源限制。

**「影响」** 对受影响用户来说，该版本可能带来更快的 Inkling 2 Mini 微调和推理，但 Kaggle 2x T4 仅支持约每步 26 秒的 LoRA 或 QLoRA 训练，单块 15 GB T4 不可用，Inkling 2 Small 仍需约 290 GB 显存，且 merged\_4bit 仍未支持。开发者需要确认目标硬件和导出方式是否兼容。

**标签**: `#fine-tuning`, `#Unsloth`, `#LLM`, `#quantization`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [Kalshi 预测市场：OpenAI 在 2027 年中前 IPO 概率降至约 28%](https://www.cnbc.com/2026/11/25/openai-ipo-odds-2027-prediction-markets.html) ⭐️ 7.0/10

预测市场平台 Kalshi 的合约显示，OpenAI 在 2027 年 6 月前正式宣布首次公开募股（IPO）的概率约为 28%，低于本月早些时候的逾 50%。

rss · CNBC Finance · 11月25日 17:08

**「背景」** OpenAI 最近一轮融资的估值为 1.25 万亿美元，并在 10 月底将融资目标从 300 亿美元下调至 200 亿美元；其 CEO 奥尔特曼 9 月接受《财富》采访时已排除 2026 年上市。竞争对手 Anthropic 上周上市后股价跌破 83 美元的发行价，较首日峰值下跌近 30%，同期科技股遭遇抛售。

**标签**: `#OpenAI IPO`, `#Prediction markets`, `#Tech valuation`, `#Funding round`, `#Anthropic`

---