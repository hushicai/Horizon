---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 98 条内容中筛选出 4 条重要资讯。

---

**AI 技术与实践**
1. [Datasette 表创建与数据入门](#item-ai-tech-1) ⭐️ 8.0/10

**科技新闻**
1. [Prelude 9B 欧洲开源模型发布](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI 发布对齐测量框架技术文章](#item-tech-news-2) ⭐️ 8.0/10

**财经新闻**
1. [中国多家知名高尔夫球场突然关闭，行业预计数千岗位受影响](#item-finance-news-1) ⭐️ 8.0/10

---

## AI 技术与实践

<a id="item-ai-tech-1"></a>
### [Datasette 表创建与数据入门](https://simonwillison.net/2026/Dec/3/creating-tables-and-data-entry/) ⭐️ 8.0/10

本视频演示了在 Datasette 中创建表、插入和更新数据、修改表结构以及设置外键和多对多关系，并利用新增的 label 列功能让 Datasette 在关系查询时知道使用哪些列进行概括。视频中使用 uvx 命令 \`uvx --pre datasette sightings.db --create --root\` 直接启动 Datasette 而无需先安装，--pre 获取最新的 alpha 版，--create 在不存在时创建数据库文件，--root 让终端提供 root 登录 URL 以确保拥有创建和修改表的权限。关键可验证事实包括 Datasette 1.0a47 引入 label 列，以及 uvx 的三个选项分别实现快速部署、自动建库和权限保证。

rss · Simon Willison · 12月3日 23:59

**「实现方法」** 核心机制是通过 uvx 运行 Datasette 二进制，使用 --pre 参数获取最新的 alpha 版本，--create 让 Datasette 在启动时自动创建指定的 SQLite 数据库文件，--root 为终端提供 root 登录 URL 以确保拥有创建、alter 表和插入数据的权限。随后在 Datasette 界面或 SQL 中执行 CREATE TABLE、INSERT、UPDATE、ALTER TABLE 以及外键与多对多关系的定义，并在需要概括时为表设置 label 列，使 Datasette 知道在关系查询时使用哪些列进行聚合。该做法与传统需要手动 pip 安装 Datasette 并手动创建数据库的流程不同，实现了零安装、自动建库和权限保证的快速原型环境。实验设置基于 sightings.db 示例数据库，使用 uvx 直接启动并在终端通过根登录进行所有数据库操作。

**「工程要点」** 当需要在 AI 应用中快速搭建关系型数据层且希望利用 Datasette 的内置关系概括功能时，该方法值得采用，前提是已有 Datasette 1.0a47+ 与 uvx 环境并能接受 root 登录的权限模型。主要优势是零安装、自动建库以及 label 列让关系查询更直观，但缺点包括 root 登录可能带来安全风险、需要手动确保外键约束以及在大规模数据集上性能可能受限。

**「未解问题」** 文中未明确说明 label 列在不同关系类型（如 many‑to‑many）中的适用范围，也未提供大规模数据集的性能基准，后续需要作者补充这些细节。

**标签**: `#datasette`, `#schema-design`, `#foreign-key`, `#uvx`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Prelude 9B 欧洲开源模型发布](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

Prelude 9B 是欧洲 OpenEuroLLM 发布的开放大语言模型，以 Apache 2.0 许可提供完整训练相关材料。发布内容包括基础模型、预退火与退火后检查点、中间检查点、训练数据、训练配置和代码、W&amp;B 训练日志与评估结果，但 instruct 检查点仍待发布。项目使用受 EuroHPC JU 支持的 Leonardo 和 LUMI 超级计算机。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** 许多所谓开源模型只公开权重，难以验证训练和数据处理过程；Prelude 9B 同时开放训练数据、代码、配置与日志，使外部研究者可以检查其训练可观察性。

**「影响」** 对于需要审计或复现模型训练的开发者，Prelude 9B 提供了按 Apache 2.0 检查和再使用的材料；若需要对话或指令微调版本，仍需等待 instruct 检查点发布。

**「社区讨论」** 社区评论普遍认可其完整开放训练和公开日志，认为这有助于欧洲技术主权；也有评论者质疑此类项目实际影响有限，甚至怀疑动机是获取欧洲资金。另有评论希望后续 32B 模型和视觉模型出现。

**标签**: `#open source`, `#LLM`, `#artificial intelligence`, `#machine learning`, `#European technology`

---

<a id="item-tech-news-2"></a>
### [OpenAI 发布对齐测量框架技术文章](https://openai.com/index/how-we-measure-alignment) ⭐️ 8.0/10

OpenAI 发布了一篇技术文章，介绍了其三维对齐测量框架。该框架包含静态评估、训练与部署过程中的持续监控以及对抗性审计。文章详细阐述了每种方法能揭示什么，以及各自的局限性。

rss · OpenAI News · 12月3日 12:00

**「背景」** 对齐评估是大型语言模型安全研究的基础问题。

**标签**: `#AI alignment`, `#AI safety`, `#evaluation methodologies`, `#OpenAI`, `#large language models`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国多家知名高尔夫球场突然关闭，行业预计数千岗位受影响](https://www.cnbc.com/2026/12/04/china-golf-course-shutdown.html) ⭐️ 8.0/10

据亚洲高尔夫产业联合会发言人斯宾塞·罗宾逊，中国此轮高尔夫球场关闭中已有 18 家俱乐部停业，他预计还将有 20 至 30 家关闭，数千个工作岗位可能受影响。多家球场称依据政府通知关闭；此轮整治与 2025 年国务院关于高尔夫球场清理整治的通知及更严格土地用途管理有关，但官方未公开说明具体球场的关闭原因。

rss · CNBC Finance · 12月4日 05:17

**「背景」** 中国国务院 2025 年发布关于高尔夫球场清理整顿和规范管理的通知，延续了 2015 年禁止公款打球和十多年前暂停新建球场的政策。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/04/china-golf-course-shutdown.html">Top Chinese golf courses shut abruptly in &#x27;biggest scale ...</a></li>
<li><a href="https://www.france24.com/en/live-news/20261126-china-shuts-down-golf-courses-in-apparent-new-clampdown">China shuts down golf courses in apparent new clampdown</a></li>

</ul>
</details>

**标签**: `#China golf course crackdown`, `#Government regulation`, `#Real estate policy`, `#Sports industry`

---