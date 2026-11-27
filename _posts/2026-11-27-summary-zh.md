---
layout: default
title: "Horizon Summary: 2026-11-27 (ZH)"
date: 2026-11-27
lang: zh
---

> 从 85 条内容中筛选出 6 条重要资讯。

---

**AI 技术与实践**
1. [sqlite3\_rsync: Remote Database Copy Tool for SQLite](#item-ai-tech-1) ⭐️ 6.0/10

**科技新闻**
1. [Neuralink 获 FDA 批准启动“LINK”ALS 植入式脑机接口关键临床试验](#item-tech-news-1) ⭐️ 8.0/10
2. [英伟达叫停向东南亚四国 AI 服务器出货](#item-tech-news-2) ⭐️ 8.0/10
3. [litellm v1.108.18 LTS 发布](#item-tech-news-3) ⭐️ 7.0/10
4. [Phoenix v22.1.0 新增单条 span API 与项目 CLI](#item-tech-news-4) ⭐️ 7.0/10

**财经新闻**
1. [英伟达波动暴露单一股票杠杆 ETF 风险](#item-finance-news-1) ⭐️ 7.0/10

---

## AI 技术与实践

<a id="item-ai-tech-1"></a>
### [sqlite3\_rsync: Remote Database Copy Tool for SQLite](https://simonwillison.net/2026/Nov/26/sqlite3-rsync/) ⭐️ 6.0/10

sqlite3\_rsync 是 SQLite 3.47.0（2024 年 10 月）实验版的远程复制工具，通过 SSH 将数据库快照传送到另一台机器，无需本地完整副本。3.50.0 版本进一步改进，采用页级加密哈希协议，类似 rsync，网络流量仅比原库大约 2%~5%。适用于空间受限的小型实例备份。

rss · Simon Willison · 11月26日 06:08

**「方法与实现」** 核心协议：远端客户端发送页或页组哈希给主机，主机返回差异页面或请求子页哈希；若初始差异大，哈希交换开销仅几百百分之几。实现使用 SSH 直接调用 SQLite 内部页结构，避免全量本地复制。区别于 backup API/VACUUM INTO，省磁盘空间且无需完整副本。

**「应用建议与注意事项」** 适用场景：小型服务器、磁盘空间不足、需要跨站点备份。前提：SQLite ≥3.47.0 实验版或 ≥3.50.0 稳定，需 SSH 访问。注意：差异大时流量略升；缺少 CLI 参数说明和增量更新支持，需自行测试。

**「未解问题」** 未知：CLI 参数格式、远程路径、SSH 密钥、VACUUM 自动化等细节；多 GB 数据库性能及跨平台 SSH 兼容性尚未验证。

**标签**: `#sqlite`, `#backup`, `#data-engineering`, `#rsync`, `#database`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Neuralink 获 FDA 批准启动“LINK”ALS 植入式脑机接口关键临床试验](https://www.bloomberg.com/news/articles/2026-11-25/neuralink-gets-clearance-for-brain-implant-trial-in-als-patients?srnd=phx-technology) ⭐️ 8.0/10

Neuralink 获美国 FDA 批准，计划启动名为“LINK”的植入式脑机接口关键临床试验，招募渐冻症患者，将大脑信号直接转化为计算机控制指令，这是美国首个获批的此类关键试验。此前该公司已在全球为超过 30 名瘫痪患者植入设备，此次试验将为未来申请医疗器械上市许可提供核心数据。

telegram · zaihuapd · 11月26日 07:15

**「Neuralink 获得 FDA 批准，启动 ALS 关键临床试验」** Neuralink 此前已在全球为超过 30 名瘫痪患者植入脑机接口设备。近期获得美国 FDA 批准，可在美国开展名为 LINK 的关键临床试验，针对渐冻症（ALS）患者，将把大脑信号直接转化为计算机控制指令，这是美国首个获批此类关键试验。

**「对用户和商业化的影响」** 该试验将为 Neuralink 提供必要数据，推动其脑机接口技术从安全验证向商业化上市审批迈进，直接提升 ALS 患者获取该技术的可能性。

**标签**: `#Neuralink`, `#Brain-computer interface`, `#FDA approval`, `#ALS`, `#Clinical trial`

---

<a id="item-tech-news-2"></a>
### [英伟达叫停向东南亚四国 AI 服务器出货](https://www.ft.com/content/7838a715-07d4-4605-aa60-21f5af2b2370) ⭐️ 8.0/10

英伟达已要求戴尔、美超微等主要制造伙伴暂停向马来西亚、新加坡、泰国和印度尼西亚发运 AI 服务器，四国买家的相关订单已被告知不能出厂。三名知情人士称，冻结与美国新一轮出口管制相关，是否为临时措施尚不清楚。美国商务部上周出台新规，要求区域云服务商在 90 天内取得出口许可，并核实客户不含受限的中国实体；四国此前是中国 AI 公司获取受限英伟达处理器的中转地。

telegram · zaihuapd · 11月26日 07:38

**「背景」** 美国商务部于 2026 年 11 月发布新规，要求东南亚数据中心在 90 天内取得许可才能购买先进 AI 芯片，并限制向可能转售给中国实体的公司供应。Nvidia 因此要求包括戴尔、美超微在内的主要制造伙伴暂停向马来西亚、新加坡、泰国和印尼发运 AI 服务器，以符合新规的出口许可和 end‑user 审查要求。

**「影响」** 马来西亚、新加坡、泰国和印度尼西亚的买家暂时无法收到已订购的英伟达 AI 服务器；区域云服务商面临 90 天期限，需取得出口许可并排查受限中国实体，否则后续供货可能受阻。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/11/18/nvidia-us-ai-chip-export-controls-data-centers-.html">New U.S. chip curbs put Southeast Asia&#x27;s data center boom at risk</a></li>
<li><a href="https://www.lw.com/en/insights/us-commerce-department-adopts-rule-restricting-remote-access-to-advanced-ai-chips">US Commerce Department Adopts Rule Restricting Remote Access ...</a></li>

</ul>
</details>

**标签**: `#NVIDIA`, `#AI hardware`, `#US export controls`, `#AI supply chain`, `#Southeast Asia`

---

<a id="item-tech-news-3"></a>
### [litellm v1.108.18 LTS 发布](https://github.com/BerriAI/litellm/releases/tag/v1.108.18) ⭐️ 7.0/10

Litellm v1.108.18 是 Litellm 的 LTS 修复版，于 2026 年 11 月 26 日发布。该版本包含 18 个 PR，其中 3 项新增、11 项修复、1 项改进，主要针对 OpenAI 图像生成、Azure 流式聊天、Anthropic 花费日志、AWS Bedrock 工具方案等问题。用户可通过拉取 \`ghcr.io/berriai/litellm:v1.108.18\` 或使用 \`lts\` 标签获取最新补丁，无需升级。

github · litellm-release\[bot\] · 11月26日 17:06

**「背景」** LTS 标签始终指向 Litellm 最新的 LTS 版本；发布者使用 Cosign 签名验证和 GitHub Actions 工作流构建镜像。前一次版本 v1.108.17 存在类似缺陷，后续回归分支如 \#53403 已准备，但本次正式发布直接合并了 18 条 PR。

**「影响」** 修复涵盖 OpenAI GPT Image 2.5 markup 文件 400 错误、Azure 流式聊天丢失 prompt\_filter\_results 与 content\_filter\_results、Anthropic 流失花费记录、AWS Bedrock 工具方案 rejecting propertyNames 等。消息 API 还不再因 null/数值文本块被丢弃，且团队管理员在编辑模型时因服务账户密钥被拒绝（自 v1.104.0 起）。用户建议使用新版本镜像以获得这些修复。

**标签**: `#litellm`, `#LLM`, `#bugfixes`, `#AI`

---

<a id="item-tech-news-4"></a>
### [Phoenix v22.1.0 新增单条 span API 与项目 CLI](https://github.com/Arize-ai/phoenix/releases/tag/arize-phoenix-v22.1.0) ⭐️ 7.0/10

Arize 发布 Phoenix v22.1.0，新增 GET /spans/\{span\_identifier\} 接口，用于按标识获取单条 span。CLI 增加 px project create 和 px setup doctor，分别用于创建项目和诊断连接问题；客户端还加入模型提供商列表辅助方法。该版本还支持永久删除数据集示例，并可通过 PHOENIX\_PLAYGROUND\_TIMEOUT\_SECONDS 配置 playground 任务超时。

github · arize-phoenix-factory\[bot\] · 11月26日 07:57

**「背景」** Phoenix 是 Arize 的开源 AI 可观测性项目，span 用于记录一次具体的追踪操作，开发者可据此检查模型调用和评估流程。此次版本接续 v22.0.1，重点补强通过 API 和命令行访问这些数据的能力。

**「影响」** 需要按标识读取追踪记录的客户端可直接调用新端点；使用 CLI 的团队可在脚本中创建项目并先运行连接诊断。升级后，删除数据集示例将不可恢复，且通过 REST 创建重名项目会返回 409，相关自动化流程应处理这一状态码。

**标签**: `#software release`, `#AI observability`, `#API`, `#CLI`, `#open source`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [英伟达波动暴露单一股票杠杆 ETF 风险](https://www.cnbc.com/2026/11/26/nvidias-volatile-swings-expose-risks-of-single-stock-etfs.html) ⭐️ 7.0/10

CNBC 报道称，英伟达股价剧烈波动凸显单一股票杠杆 ETF 的风险：周一黄仁勋复职后，GraniteShares 2 倍做空英伟达日度 ETF（NVD）下跌 63%，2 倍做多 ETF（NVDL）上涨近 62%。

rss · CNBC Finance · 11月26日 16:00

**「背景」** 单股 ETF 跟踪一只个股，杠杆或反向产品通常每日重置（即每天重新设定目标敞口），长期持有表现可能与标的股累计涨跌偏离，SEC 此前已提示此类产品风险较高。

**「对投资者的影响」** 持有英伟达 2 倍做多或做空每日 ETF 的投资者面临净值剧烈波动，因为单股杠杆基金会放大标的股价的涨跌，而 AI 相关风险高度集中在包括英伟达在内的少数几家公司。

<details><summary>参考链接</summary>
<ul>
<li>Updated Investor Bulletin: Leveraged and Inverse ETFs</li>
<li>Statement on Single-Stock ETFs - SEC.gov</li>
<li><a href="https://www.bloomberg.com/graphics/2026-leveraged-etf-ai-companies/">AI Stock Heavy ETF Risks Spread to Broader Equity Market</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#single-stock ETF`, `#leverage`, `#volatility`

---