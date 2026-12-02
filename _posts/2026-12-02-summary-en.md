---
layout: default
title: "Horizon Summary: 2026-12-02 (EN)"
date: 2026-12-02
lang: en
---

> From 84 items, 5 important content pieces were selected

---

**Technology News**
1. [NSA Urgent Post-Quantum Cryptography Transition](#item-tech-news-1) ⭐️ 9.0/10
2. [Tencent plans to shift up to half of 2027 NVIDIA budget to domestic chips](#item-tech-news-2) ⭐️ 8.0/10
3. [LiteLLM v1.113.0-rc.1 release candidate adds breaking API changes and fixes](#item-tech-news-3) ⭐️ 7.0/10
4. [Litellm v1.112.0 released with required actions](#item-tech-news-4) ⭐️ 7.0/10

**Financial News**
1. [Xpeng targets home humanoid robots in 1-2 years after retail launch](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NSA Urgent Post-Quantum Cryptography Transition](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 9.0/10

The NSA has issued an urgent directive requiring U.S. national security systems to transition to post-quantum cryptography, prioritizing immediate implementation. The directive applies to government and critical infrastructure, reflecting a shift toward quantum-resistant algorithms to address future computational threats.

hackernews · intunderflow · Dec 2, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50730738)

**「Prior NSA PQC Initiative」** This December 2026 directive builds on NSA&\#x27;s October 1, 2026 announcement, which first established quantum-resistance requirements for national security systems and introduced the Commercial National Security Algorithm Suite 2.0 \(CNSA 2.0\) as the transition framework. That earlier guidance directed owners and operators to identify quantum-vulnerable cryptographic dependencies and develop modernization plans.

**「Community Discussion」** Several commenters argue the NSA directive is motivated by the likelihood that adversaries are harvesting encrypted data for decryption once quantum computers become viable. Others interpret the language as a prioritization plan rather than an immediate mandate to disable current cryptography.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4615285/nsa-announces-post-quantum-cryptography-measures-to-safeguard-national-security/">NSA Announces Post-Quantum Cryptography Measures to Safeguard ...</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#post-quantum`, `#NSA`, `#security`, `#standards`

---

<a id="item-tech-news-2"></a>
### [Tencent plans to shift up to half of 2027 NVIDIA budget to domestic chips](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 8.0/10

Tencent, Alibaba, and ByteDance plan to shift part of their 2027 NVIDIA chip and computing budgets to domestic suppliers after the United States tightened restrictions on renting high-end computing power in overseas data centers. Tencent originally planned to spend at least 30 billion yuan on NVIDIA chips next year and now proposes moving up to half of that budget to Huawei and Suyuan Technology, while Alibaba is increasing investment in its self-developed T-Head chips and ByteDance is expanding self-development while continuing to buy Huawei and Cambricon chips. These are procurement plans, not shipped deployments, and domestic capacity is expected to remain insufficient in the short term because of constrained advanced-process foundry access and limited domestic expansion.

telegram · zaihuapd · Dec 2, 05:34

**「Why it matters now」** The shift follows U.S. restrictions on renting high-end computing power in overseas data centers, which constrain Chinese cloud providers&\#x27; access to advanced AI chips. Domestic alternatives named in the report include Huawei, Suyuan Technology, Alibaba&\#x27;s T-Head, and Cambricon.

**「Consequence for buyers」** Tencent&\#x27;s total spending next year is expected to decline, and Alibaba may lower its long-term target of 20 gigawatts of data center capacity, reflecting that domestic supply cannot yet fully replace NVIDIA volumes.

**Tags**: `#AI芯片`, `#英伟达`, `#中国科技`, `#算力供应链`, `#云基础设施`

---

<a id="item-tech-news-3"></a>
### [LiteLLM v1.113.0-rc.1 release candidate adds breaking API changes and fixes](https://github.com/BerriAI/litellm/releases/tag/v1.113.0-rc.1) ⭐️ 7.0/10

LiteLLM released v1.113.0-rc.1, a release candidate with 665 PRs spanning 78 additions, 221 fixes, 23 changes, 20 improvements, and 2 removals. Four breaking changes require action: the Messages API drops \`container\`, \`top\_k\`, and \`inference\_geo\` parameters for OpenAI-routed requests; \`/watsonx\` and \`/langfuse\` must be added to \`allowed\_passthrough\_routes\` for non-admin keys; custom guardrail paths must point to a class instead of an instance; and \`/typesafe/...\` endpoints move to \`/v1/systemone\` or \`/v1/decisions\`. Notable fixes include a proxy startup crash on Python 3.10 with Prisma 0.13+ \(broken since v1.111.0\), dropped requests on pooled keep-alive connections during worker recycling \(since v1.107.0\), and missing Prometheus metrics with \`PROMETHEUS\_MULTIPROC\_DIR\` \(since v1.110.0\). New features include per-key/team token limits \(ITPM/OTPM\) in the v3 rate limiter, LDAP group sync for team memberships, semantic cache controls per key/user/team, and a Huawei Cloud MaaS provider with cost-map pricing.

github · litellm-release\[bot\] · Dec 2, 08:29

**「Background」** LiteLLM is an open-source LLM gateway that normalizes calls across 100+ model providers through a single OpenAI-compatible API, handling routing, authentication, rate limiting, caching, and observability. The project follows a rapid release cadence with frequent release candidates; the previous stable v1.112.0 was published in late November 2026. This RC continues a pattern of addressing regressions introduced in recent versions, particularly around database-backed proxy startup, connection pooling, and metrics emission.

**「Impact」** Teams upgrading from v1.112.x or earlier must update client code to remove the three deprecated Messages API parameters, adjust passthrough route allow-lists, refactor guardrail registrations to use classes, and migrate any \`/typesafe/...\` calls to the new system endpoints before deploying this RC. The startup crash fix unblocks Python 3.10 deployments using Prisma 0.13+, and the connection-pool fix restores reliability for high-traffic proxies that recycle workers.

**Tags**: `#litellm`, `#LLM gateway`, `#release candidate`, `#API migration`, `#AI infrastructure`

---

<a id="item-tech-news-4"></a>
### [Litellm v1.112.0 released with required actions](https://github.com/BerriAI/litellm/releases/tag/v1.112.0) ⭐️ 7.0/10

BerriAI released Litellm version 1.112.0 with 810 merged pull requests, including 121 additions, 317 fixes, 60 changes, 12 improvements, and 2 removals. The release lists 12 action-required changes, such as switching cost-tracking queries from ProviderName or PublisherName to ServiceProviderName, moving AWS Bedrock&\#x27;s supports\_prompt\_cache\_breakpoint to supports\_bedrock\_converse\_cache\_point, catching litellm.PermissionDeniedError for OpenAI 403 errors, and removing previous\_response\_id from chat completions and Messages requests. The release notes also describe fixes and highlights across OpenAI, Azure, Anthropic, AWS Bedrock, Realtime, routing, logging, and Admin UI integrations.

github · litellm-release\[bot\] · Dec 1, 22:24

**「Release background」** The release notes frame the action-required items as changes to provider metadata, error handling, request fields, logging, and deployment behavior. Users may need prior knowledge of Litellm&\#x27;s provider configuration and cost-tracking fields to understand why those changes require migration attention.

**「Upgrade impact」** Developers and organizations upgrading to Litellm v1.112.0 should review the action-required changes before deployment because affected integrations may fail, misreport usage, or handle provider errors differently. In particular, cost-tracking queries, AWS Bedrock settings, OpenAI error handling, and chat completion payloads may need updates.

**Tags**: `#release`, `#open-source`, `#AI`, `#LLM`, `#software-engineering`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Xpeng targets home humanoid robots in 1-2 years after retail launch](https://www.cnbc.com/2026/11/26/china-ev-xpeng-humanoid-robots-household-chores.html) ⭐️ 7.0/10

Chinese EV maker Xpeng says its general-purpose humanoid robot Iron could reach households within one to two years after commercial deployment, with mass production starting in January and retail store trials beginning in the first quarter of next year.

rss · CNBC Finance · Dec 2, 13:22

**「Background」** Xpeng&\#x27;s robotics unit raised $900 million at a $6.3 billion valuation this summer, while the company&\#x27;s shares have fallen over 55% this year amid a broader Chinese auto market downturn and increased regulatory scrutiny of the humanoid sector following Unitree&\#x27;s troubled IPO.

**「Impact」** If Xpeng meets its timeline, the robotics business could become profitable as early as next year and a meaningful revenue contributor within two to three years, leveraging existing autonomous-driving chips to sidestep U.S. export controls on advanced AI semiconductors.

**Tags**: `#Electric Vehicles`, `#Robotics`, `#China`, `#Artificial Intelligence`

---