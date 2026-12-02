---
layout: default
title: "Horizon Summary: 2026-12-02 (ZH)"
date: 2026-12-02
lang: zh
---

> 从 84 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [NSA 建议立即将国家安全系统迁移至后量子密码学](#item-tech-news-1) ⭐️ 9.0/10
2. [腾讯削减至半数英伟达预算，阿里字节加码国产算力](#item-tech-news-2) ⭐️ 8.0/10
3. [litellm v1.113.0-rc.1 正式发布及关键变更](#item-tech-news-3) ⭐️ 7.0/10
4. [LiteLLM 发布 v1.112.0，标注 12 项需处理的破坏性变更](#item-tech-news-4) ⭐️ 7.0/10

**财经新闻**
1. [xpeng 人形机器人 Iron 预计 1-2 年内进入家庭](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NSA 建议立即将国家安全系统迁移至后量子密码学](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 9.0/10

NSA 发布公告，建议运营美国国家安全系统的机构立即启动向后量子密码学（PQC）的迁移，并将其实施列为优先事项。该建议并未称当前经典密码算法已被攻破，而是出于对手可能已在收集密文、等待未来量子计算能力解密的考量。公告未披露具体迁移截止日期、强制算法清单或技术实施细节，属于政策导向性建议，而非已交付的标准或独立验证的能力。

hackernews · intunderflow · 12月2日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50730738)

**「背景」** NSA 此前已在 2026 年 10 月 1 日发布公告，宣布采取新举措保护国家安全系统免受量子计算威胁。本次新闻稿进一步升级了语气，要求国家安全系统的所有者、运营商和供应商立即加速向商业国家安全算法套件 2.0（CNSA 2.0）迁移，并识别量子脆弱的加密依赖。

**「影响」** 美国国家安全系统的运营方及其供应商收到 NSA 的明确优先级指引，即启动后量子密码学迁移；因公告未公布截止日期或强制算法清单，具体的系统兼容性和采购计划尚无确定的技术约束。

**「社区讨论」** 评论者 bananaquant 认为，该建议的核心依据是对手可能已在收集密文、等待未来量子能力解密，而非当前经典算法已被攻破；6thbit 指出 NSA 措辞为“过渡”和“优先实施”，而非要求立即停止使用非后量子密码，并认为这将推动企业服务提供商加速采用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4615285/nsa-announces-post-quantum-cryptography-measures-to-safeguard-national-security/">NSA Announces Post-Quantum Cryptography Measures to Safeguard ...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#post-quantum`, `#NSA`, `#security`, `#standards`

---

<a id="item-tech-news-2"></a>
### [腾讯削减至半数英伟达预算，阿里字节加码国产算力](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 8.0/10

腾讯计划将 2027 年英伟达芯片预算最多削减至一半，即不低于 300 亿元转向国内华为和燧原科技等国产芯片采购；阿里和字节跳动亦同步将部分 2027 年英伟达预算转向自研平头哥、自研芯片及华为、寒武纪等国产供应商。受美国收紧高端算力租用限制及国内产能短期不足影响，三家公司预计明年整体 AI 硬件支出将下降，阿里可能调低数据中心长期目标。

telegram · zaihuapd · 12月2日 05:34

**「背景」** 美国对高端算力出口限制迫使腾讯、阿里、字节等中国科技公司重新评估对英伟达 GPU 的依赖。这促使它们将部分 2027 年预算转向国内华为、燧原、平头哥等国产芯片供应商。

**「影响」** 国内芯片供应短期不足将导致 AI 硬件支出下降，企业在性能与成本之间面临权衡。

**标签**: `#AI芯片`, `#英伟达`, `#中国科技`, `#算力供应链`, `#云基础设施`

---

<a id="item-tech-news-3"></a>
### [litellm v1.113.0-rc.1 正式发布及关键变更](https://github.com/BerriAI/litellm/releases/tag/v1.113.0-rc.1) ⭐️ 7.0/10

BerriAI/litellm 在 2026 年 12 月 2 日发布了 v1.113.0-rc.1 的预发布版本。主要破坏性变更包括：删除 OpenAI 路由下的 /v1/messages 请求中的 container、top\_k、inference\_geo 参数；新增 /watsonx 和 /langfuse 到 allowed\_passthrough\_routes；将自定义 guardrail 路径指向类而非实例；并将 /typesafe/... 调用迁移至 /v1/systemone 或 /v1/decisions。此外，修复了代理数据库启动崩溃、池化保持连接丢失、Redis 连接计数上升等问题，并加入了语义缓存、LDAP 群组同步、Prometheus 指标等功能。该版本为预发布候选版，需在测试环境验证。

github · litellm-release\[bot\] · 12月2日 08:29

**「背景」** v1.113.0-rc.1 建立在前一代 v1.111‑v1.112 版本的改进之上，继承了之前的代理稳定性修复（如 Python 3.10 与 Prisma 0.13+ 组合下代理启动崩溃，\#54416）以及 pooled keep‑alive 连接丢失问题的解决（\#53882、\#53908）。它继续完善类型安全层、认证、缓存策略、监控输出等方面，为用户提供更完整的 LLM 网关功能。

**「影响」** 升级到 v1.113.0-rc.1 前，需修改 OpenAI 路由的 /v1/messages 请求（去除 container、top\_k、inference\_geo），添加 /watsonx、/langfuse 到 allowed\_passthrough\_routes，并调整 guardrails 路径指向类；否则会出现 400 错误或未被批准的流量。此外，已修复代理启动崩溃、连接丢失、Prometheus 缺失指标等问题，但仍为预发布版本，建议先在测试环境验证部署。

**标签**: `#litellm`, `#LLM gateway`, `#release candidate`, `#API migration`, `#AI infrastructure`

---

<a id="item-tech-news-4"></a>
### [LiteLLM 发布 v1.112.0，标注 12 项需处理的破坏性变更](https://github.com/BerriAI/litellm/releases/tag/v1.112.0) ⭐️ 7.0/10

BerriAI 的 LiteLLM 发布了 v1.112.0，发布说明称本次共合并 810 个 PR（新增 121 项、修复 317 项、变更 60 项、改进 12 项、移除 2 项），其中 12 项标注为需要用户主动处理。破坏性变更包括：成本统计查询中的 \`ProviderName\` 与 \`PublisherName\` 需改为 \`ServiceProviderName\`；Bedrock 相关配置由 \`supports\_prompt\_cache\_breakpoint\` 迁移到 \`supports\_bedrock\_converse\_cache\_point\`；OpenAI 风格上游的 403 现在抛出 \`litellm.PermissionDeniedError\` 而不是 \`litellm.APIError\`，且不再重试；聊天补全与 Messages 请求中的 \`previous\_response\_id\` 被移除。部署侧要求在启用 \`fips\_mode\` 之前把 \`LITELLM\_SALT\_KEY\` 设为至少 14 字节，实时语音侧则明确 Realtime WebRTC 调用现在会被计费。新功能方面，发布说明列出了 \`--control-plane\` 标志（用现有镜像提供控制平面 API）、带上限的未用预算结转，以及上游返回 429/529 后异步非流式聊天的可选优先级队列。以上内容均来自由 litellm-release 机器人发布的版本说明，尚未包含第三方独立验证。

github · litellm-release\[bot\] · 12月1日 22:24

**「背景」** LiteLLM 以统一接口和可自托管网关的形式对外提供各家模型服务，因此请求字段、异常类型和成本统计字段的改动会直接波及调用方代码与自建账单查询。发布说明还指出本版修复了若干此前版本引入的回归：TLS 终止后 SSO 登录被重定向到 \`http://\`（自 v1.108.0 起）、省略 \`Authorization\` 头时聊天与 embedding 请求失败（自 v1.108.1 起），以及部分 Claude 模型在 \`temperature=1\` 时返回 400（自 v1.110.0 起）。

**「影响」** 升级到 v1.112.0 后，按他人 \`user\_id\` 或密钥过滤支出日志的客户端会直接收到 403，按 \`key\_alias\` 过滤则必须传入完整键别名，相关集成需要同步调整。同样，在 JSON 配置中依赖 \`OPENAI\_API\_KEY\` 的提供方必须显式设置密钥，捕获 \`litellm.APIError\` 来处理 403 的代码也需要改为捕获 \`litellm.PermissionDeniedError\`。

**标签**: `#release`, `#open-source`, `#AI`, `#LLM`, `#software-engineering`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [xpeng 人形机器人 Iron 预计 1-2 年内进入家庭](https://www.cnbc.com/2026/11/26/china-ev-xpeng-humanoid-robots-household-chores.html) ⭐️ 7.0/10

xpeng 表示其通用人形机器人 Iron 将在 1 至 2 年内从零售店扩展到家庭，计划接下来一年第一季度在零售车店培训，次年第二季度开始销售并预计晚年份交付。

rss · CNBC Finance · 12月2日 13:22

**「背景」** xpeng 成立于 2014 年为电动车公司，早在中国领先于特斯拉推出驾驶辅助技术；自建人工智能芯片并涉足无人机和机器人。2023 年人形机器人板块融资 9 亿美元，估值 63 亿美元（$6.3 亿美元），由 IDG 资本领投。

**「影响」** 机器人进入家庭将增加对老人、儿童、宠物等人的安全要求，提升电池功率与性能一致性；投资者对 xpeng 持谨慎态度，今年股价下跌超 55%，行业监管也加紧审查。

**标签**: `#Electric Vehicles`, `#Robotics`, `#China`, `#Artificial Intelligence`

---