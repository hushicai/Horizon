---
layout: default
title: "Horizon Summary: 2026-11-24 (ZH)"
date: 2026-11-24
lang: zh
---

> 从 90 条内容中筛选出 8 条重要资讯。

---

**AI 技术与实践**
1. [vLLM 支持 ERNIE 5.5 Flash](#item-ai-tech-1) ⭐️ 9.0/10
2. [Ladybird 首个 Alpha 发布](#item-ai-tech-2) ⭐️ 6.0/10

**科技新闻**
1. [Meta AI 负责人警告超级智能控制权风险](#item-tech-news-1) ⭐️ 9.0/10
2. [英伟达恢复黄仁勋 CEO 职务](#item-tech-news-2) ⭐️ 8.0/10
3. [unsloth v0.1.923-beta 发布 – 加速推理与新功能](#item-tech-news-3) ⭐️ 7.0/10
4. [LightRAG v1.5.8 增加配置存储层并强制嵌入模型一致性](#item-tech-news-4) ⭐️ 7.0/10
5. [Graphiti MCP v1.1.4 发布：修复跨组 UUID 安全问题并更新依赖](#item-tech-news-5) ⭐️ 7.0/10

**财经新闻**
1. [美联储主席 John Williams 预测未来加息可能持续](#item-finance-news-1) ⭐️ 8.0/10

---

## AI 技术与实践

<a id="item-ai-tech-1"></a>
### [vLLM 支持 ERNIE 5.5 Flash](https://vllm.ai/blog/2026-11-24-ernie-5-5-flash-preview) ⭐️ 9.0/10

这篇 vLLM 博客介绍了与百度 ERNIE 团队合作后的 Day-0 插件支持，使 vLLM 在官方 vllm 0.32.0 wheel 发布当天即可服务 ERNIE 5.5 Flash Preview。该模型是稀疏混合专家模型，总参数 280B、激活参数 14B，支持 1M 上下文、思考后回答和工具调用长程 Agent 任务。vLLM 通过独立 vLLM-ERNIE 插件实现，博客报告称其带来 40% 索引加速、1.4 倍 prefill 吞吐和大于 4.0 的平均接受长度等收益。

rss · vLLM Blog · 11月24日 00:00

**「方法」** 核心做法是将 ERNIE 模型代码与内核优化放入 vLLM-ERNIE 插件，通过 vllm.general\_plugins entrypoint 自动发现。插件 register 函数在 API server、engine core 和 worker 中注册架构，使架构以 module path 注册而不是导入类，仅当模型 config.json 命名目标架构时才导入模型代码。内核层面，针对 VHA 交叉头混合、Multi-Router Latent MoE、MultiMax 输出头、门控注意力和其它融合实现了专用内核，部分比朴素实现快 1.55 到 6.53 倍。

**「工程启示」** 对工程落地有直接参考价值：可安装 vllm 0.32.0 和 vLLM-ERNIE 插件，无需 fork、模型专属镜像或 nightly wheel。官方 wheel 即开即用，已有 vLLM 能力如 prefix caching、CUDA graph、投机解码、PD 等可复用。采用前提是项目运行环境使用该官方 wheel 和插件，且其他模型不受影响；可通过 VLLM\_PLUGINS 设为空字符串关闭。收益主要来自长上下文 prefill、索引、量化和投机解码，但仍需按实际 workload 验证。

**标签**: `#vllm`, `#ernie`, `#moe`, `#inference acceleration`, `#plugin`, `#speculative decoding`, `#quantization`, `#FlashIndexer`, `#kernel fusion`

---

<a id="item-ai-tech-2"></a>
### [Ladybird 首个 Alpha 发布](https://simonwillison.net/2026/Nov/23/ladybird/) ⭐️ 6.0/10

Ladybird 发布首个 Alpha 版浏览器，基于进程隔离的 Rust/WebAssembly 架构，实现了 HTML/CSS/JS/大部分 Web 组件。文章报道了项目在 2026 年秋季利用 AI 编码代理修复 Web-platform-tests，使 WPT 通过数提升 75,650 例，并在 JetStream 3 WASM 基准测试中获得 7 倍性能提升。

rss · Simon Willison · 11月23日 21:46

**「核心机制」** Ladybird 的核心是用 Rust 重写浏览器引擎，关键组件（HTML 解析、CSS、布局、JavaScript、WebAssembly）均在内存中进程隔离运行，减少崩溃风险。项目在 2026 年秋季大规模使用 Claude Code、Codex 等 AI 编码代理对 Web-platform-tests 进行自动化修复，填补了大量缺失的 Web API 实现，使子测试通过率从 2.12M 提升至 2.18M。此外，更换 Cranelift WebAssembly 后端并引入新的 JIT，使 JetStream 3 得分提升 7 倍。这些改进是通过每日提交的大量小型修复累积而成的。

**「工程要点」** AI 团队可以借鉴将编码代理应用于测试套件自动修复的做法，以快速提升对新 Web API 的覆盖面，但需注意服务工作者等浏览器特性的实现差异可能导致兼容性问题。Ladybird 的进程隔离架构展示了 Rust/WASM 在浏览器重写中的可行性，但 alpha 版仍存在崩溃和安全风险，不建议用于处理敏感账户。接入前提是具备 Rust 环境和对 Web-platform-tests 结构的了解。

**「未解问题」** 文中未公开具体使用的 AI 模型版本，社区尚不清楚是 Claude Opus 5.5、Codex 还是其他版本；此外，ServiceWorker 实现留有 FIXME，表明对 service worker 的支持仍不完整。

**标签**: `#browsers`, `#rust`, `#webassembly`, `#coding-agents`, `#security`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Meta AI 负责人警告超级智能控制权风险](https://thenextweb.com/news/metas-ai-chief-says-superintelligence-is-arriving-and-control-is-at-risk) ⭐️ 9.0/10

Meta 首席 AI 官、超级智能实验室负责人 Alexandr Wang 在 X 发文称，超级智能已不再是遥远议题，并警告人类可能难以掌控可无限自我改进或智力远超人类的系统。他以数学家 Levent Alpöge 借助 Anthropic 的 Claude 完成、并经 Lean 与 Mathlib 社区机器校验的黎曼猜想证明为例，认为 AI 与顶尖人类的差距主要剩在具体知识、工程整合与实验三方面。该证明目前尚无人类可读版本，Wang 的超级智能判断属于其个人警告而非已证实事实。

telegram · zaihuapd · 11月23日 12:49

**「背景」** 超级智能是指在几乎所有领域都超越人类智能的假设性实体，其到来的时间线和可控性一直是人工智能安全研究的核心议题。近年来，随着 AI 在复杂推理任务上不断取得突破，如大语言模型辅助完成数学难题的证明，关于人类能否有效控制乃至对齐超级智能的担忧已从学术讨论演变为行业内的紧迫呼吁。

**「影响」** 这一表态将超级智能的安全、对齐与防护问题推向 Meta 及更广泛 AI 行业的紧迫议程，可能促使研究机构更加重视可验证证明、安全评测和对高能力系统的治理投入。

**标签**: `#Superintelligence`, `#AI safety`, `#Riemann hypothesis`, `#AI research`, `#Tech news`

---

<a id="item-tech-news-2"></a>
### [英伟达恢复黄仁勋 CEO 职务](https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html) ⭐️ 8.0/10

英伟达董事会恢复黄仁勋担任 CEO。评论中引用的董事会声明称，董事会在作出决定过程中收到美国政府高层意见，并基于该意见认为黄仁勋复职不构成国家安全风险。现有材料主要确认这一人事决定及声明内容，未提供更多调查或监管细节。

hackernews · jaz · 11月23日 14:00 · [社区讨论](https://news.ycombinator.com/item?id=50611576)

**「背景」** 据多方报道，黄仁勋在两周前突然辞去 Nvidia CEO 一职（约 2026 年 11 月初），董事会曾迅速推动其离任。此次复职是董事会在征求美国政府高层意见后，以“国家安全无风险”为由一致通过的 180 度大转弯。

**「影响」** 这一决定把国家安全评估明确纳入英伟达高层人事判断，投资者和客户需关注后续是否出现出口管制、合规或政府审查条件。

**「社区讨论」** 评论者围绕政府介入展开争论：有人认为董事会声明和司法部不起诉会降低董事个人责任，也有人质疑公司治理只是形式，并批评美国对英伟达与外国芯片企业的出口管制执行不一致。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html">Jensen Huang reinstated as Nvidia CEO. Stock skyrockets 31%</a></li>
<li><a href="https://www.nbcnews.com/tech/tech-news/nvidia-reinstates-jensen-huang-rcna610864">Jensen Huang reinstated as Nvidia CEO after Trump calls board</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#Jensen Huang`, `#AI hardware`, `#corporate governance`, `#US government`

---

<a id="item-tech-news-3"></a>
### [unsloth v0.1.923-beta 发布 – 加速推理与新功能](https://github.com/unslothai/unsloth/releases/tag/v0.1.923-beta) ⭐️ 7.0/10

unslothai/unsloth 于 2026 年 11 月 23 日发布 v0.1.923-beta 预览版本，带来 Inkling 2 Mini 解码速度提升至 8–12 GB GPU 上最高 1.9 倍，以及更快的 GRPO/AsyncGRPO 训练、Qwen‑Image‑Flash 和 FastWan 图像生成等新功能。 同时，新增了知识库管理界面、语音/视频翻译、Auto 首发欢迎页以及跨平台安装优化（如 Windows 自动选择 x64/ARM64），并修复了部分上下文压缩和内存溢出问题。 这些改进旨在让本地推理更快、更省资源，同时扩展多模型连接和翻译能力。

github · danielhanchen · 11月23日 15:40

**「v0.1.923-beta 预览版发布背景」** Unsloth 是开源的本地 LLM 推理与训练框架，提供开源界面和 OpenAI 兼容 API；早期版本已实现 2-5 倍训练加速和约 70% 的 VRAM 节省（DeepWiki 报告）。v0.1.923-beta 预览版在 Inkling 2 Mini 解码上提升至 8-12 GB GPU 上 1.9 倍，并加入更快的 GRPO/AsyncGRPO 训练、Qwen-Image-Flash/FastWan 图像/视频生成以及音频、字幕和图片翻译等新特性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://unsloth.ai/docs">Unsloth Docs | Unsloth Documentation</a></li>
<li><a href="https://unsloth.ai/">Unsloth - Run and Train Models Locally</a></li>
<li><a href="https://deepwiki.com/unslothai/unsloth">unslothai/unsloth - DeepWiki</a></li>

</ul>
</details>

**标签**: `#unsloth`, `#llm-inference`, `#fine-tuning`, `#diffusion`, `#ai-tooling`

---

<a id="item-tech-news-4"></a>
### [LightRAG v1.5.8 增加配置存储层并强制嵌入模型一致性](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8) ⭐️ 7.0/10

LightRAG v1.5.8 引入配置存储层，将每个工作区的嵌入基线（entities、relationships、chunks 的向量空间）写入后端存储，并在检测到现有工作区更换嵌入模型时拒绝启动。支持的后端包括 JsonKVStorage、PGKVStorage、MongoKVStorage 和 OpenSearchKVStorage，通过 LIGHTRAG\_CONFIG\_STORAGE 选择，未设置时跟随 LIGHTRAG\_KV\_STORAGE，Redis 不被接纳并回退到 JsonKVStorage 并警告。此外，PostgreSQL 成为安装向导默认，PGGraphStorage（AGE）与 Redis 存储被弃用；图写入与文档删除获得并发与中断恢复保护；Ollama 路由和 WebUI 登录也进行了安全加固。

github · danielaskdd · 11月23日 22:42

**「背景」** LightRAG 此前将关键配置主要保存在 .env 文件中，嵌入模型更换不会在启动时被阻止，可能导致已写入的向量与新模型的向量空间不一致。v1.5.8 的配置存储层旨在逐步将设置从 .env 迁移至后端存储，并为后续账号与权限管理奠定基础。

**「影响」** 已有工作区的嵌入模型一旦在 v1.5.8 首次启动后被锁定，再更换模型会导致服务器启动被拒绝，运维人员必须先重建向量或使用 lightrag-migrate-config 迁移配置；部署在 Redis 上的配置存储不被接纳，会回退到 JsonKVStorage 并输出启动警告。

**标签**: `#lightrag`, `#configuration-storage`, `#embedding-baselines`, `#vector-storage`, `#kv-backends`

---

<a id="item-tech-news-5"></a>
### [Graphiti MCP v1.1.4 发布：修复跨组 UUID 安全问题并更新依赖](https://github.com/getzep/graphiti/releases/tag/mcp-v1.1.4) ⭐️ 7.0/10

Graphiti MCP 服务器发布 v1.1.4 版本，要求 graphiti-core &gt;=0.32.0，并修复了一个跨组 UUID 处理的安全问题：当工具接收到属于其他组的 UUID 时会报错，而不会读取或修改该组的数据，影响 delete\_episode、get\_episode\_entities、get\_entity\_edge、delete\_entity\_edge 和 summarize\_saga 等工具。同时更新了 Pillow、aiohttp、OpenTelemetry、setuptools 和 nbconvert 等依赖以解决 Dependabot 警报，并修正了 --temperature 帮助文本及 FalkorDB 指南中的 Compose 文件名和端口绑定示例。Docker 镜像已同步使用 graphiti-core 0.32.0。

github · mehulp93 · 11月23日 21:44

**「背景」** Graphiti 是一个用于构建时序知识图谱的 Python 库，MCP（Model Context Protocol）服务器为大语言模型提供标准化的工具调用接口。此版本为补丁级发布，继 mcp-v1.1.3 之后，主要解决安全修复和依赖更新，文档同步补充了分组检查说明并更新了 Anthropic 模型表至 Claude 5 系列。

**「影响」** 使用 Graphiti MCP 服务器的开发者必须将 graphiti-core 升级至 0.32.0 或更高版本才能兼容此版本；安全修复确保了分组间的数据隔离，防止因错误传入他组 UUID 导致的意外数据访问。

**标签**: `#graphiti`, `#MCP`, `#security`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储主席 John Williams 预测未来加息可能持续](https://www.cnbc.com/2026/11/23/john-williams-fed-inflation-rate-hikes.html) ⭐️ 8.0/10

2026 年 11 月 23 日，美联储新约克州主席 John Williams 表示，为控制通胀还需更多努力，但未来加息可以延续并在未来进行；他预测通胀将在 2027 年前接近 2%的目标，并指出 AI 和关税等因素已减缓压力。市场已将 12 月 8-9 日 FOMC 会议的利率上调量化为当前目标区间 3.75%-4%的四分之一个百分点（约 0.25%）的提升。

rss · CNBC Finance · 11月23日 21:02

**「背景」** 美联储设定 2%长期通胀目标，目前通胀仍高于目标；经济保持强劲，失业率下降。此前 FOMC 在 10 月后发布声明称数据显示经济强劲且通胀过高，暗示会收集更多信息决定路径。Williams 主张谨慎加息，认为 AI、伊朗冲突和关税曾推高价格但已大幅减弱，他强调 2027 年前通胀将靠近 2%目标，需要长期行动。

**「影响」** 市场已将 12 月会议的加息量化为当前目标区间 3.75%-4%的 0.25%额外上调，这可能导致利率上升引发的债务服务成本上升，对消费者和中小企业产生负面压力，并使股市和债券收益率短期波动。Williams 强调长期而渐进的加息有助于防止通胀失控。

**标签**: `#MonetaryPolicy`, `#Inflation`, `#FederalReserve`, `#InterestRates`, `#Economy`

---