---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 98 items, 4 important content pieces were selected

---

**AI Engineering / Research**
1. [Datasette table creation and data entry tutorial](#item-ai-tech-1) ⭐️ 8.0/10

**Technology News**
1. [Prelude 9B open-source European LLM released with full training artifacts](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI Details Three‑Pronged Alignment Measurement Framework](#item-tech-news-2) ⭐️ 8.0/10

**Financial News**
1. [China shuts 18 golf courses, plans more closures](#item-finance-news-1) ⭐️ 8.0/10

---

## AI Engineering / Research

<a id="item-ai-tech-1"></a>
### [Datasette table creation and data entry tutorial](https://simonwillison.net/2026/Dec/3/creating-tables-and-data-entry/) ⭐️ 8.0/10

This video tutorial walks through creating tables in Datasette, inserting and updating data, altering tables, and defining foreign-key and many-to-many relationships. It sits in the data and knowledge engineering layer, showing how to build a SQLite-backed data layer through Datasette&\#x27;s interface. The tutorial also demonstrates the label-column feature added in Datasette 1.0a47, which lets Datasette choose columns for summarizing a related table. The setup uses \`uvx --pre datasette sightings.db --create --root\` to launch the latest alpha, create the database if needed, and obtain a root sign-in URL with permissions to modify schema and data.

rss · Simon Willison · Dec 3, 23:59

**「Method」** The workflow starts by launching Datasette without a prior installation using \`uvx --pre datasette sightings.db --create --root\`; \`--pre\` selects the latest alpha, \`--create\` initializes the database file, and \`--root\` provides a terminal URL for signing in with schema and data modification permissions. From the Datasette interface, the tutorial creates tables, inserts and updates rows, alters table structures, and configures foreign-key and many-to-many relationships. The new label-column setting tells Datasette which columns to use when summarizing a related table. The material is a practical walkthrough rather than a benchmark, and it reports no performance, scale, or comparative evaluation results.

**「Engineering takeaway」** This is useful for small internal tools and AI application prototypes that need a lightweight SQLite data layer with relationship-aware browsing and editing. The root sign-in URL is convenient for setup but should not be exposed in production. Because the label-column feature depends on Datasette 1.0a47 or later alpha releases, pin the Datasette version when reproducibility matters.

**Tags**: `#datasette`, `#schema-design`, `#foreign-key`, `#uvx`

---

## Technology News

<a id="item-tech-news-1"></a>
### [Prelude 9B open-source European LLM released with full training artifacts](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

Prelude 9B, an open-source European large language model, was released under the Apache 2.0 license with complete training artifacts, including base and intermediate checkpoints, training data, code, configurations, Weights &amp; Biases training logs, and evaluation results. The release is backed by European High-Performance Computing facilities Leonardo and LUMI via the EuroHPC Joint Undertaking.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**「Background」** The release follows a pattern of open-source large language model publications that distribute training configurations and logs alongside model weights, a practice still relatively uncommon in the field.

**「Impact」** Researchers and developers can now audit the training pipeline of Prelude 9B under Apache 2.0, enabling reproducibility and transparency previously limited among open-source LLMs.

**「Community Discussion」** Commenters praised the model&\#x27;s full training observability and its role in European technological sovereignty, while others questioned whether the primary motive was securing European funding and noted the overall impact may remain limited.

**Tags**: `#open source`, `#LLM`, `#artificial intelligence`, `#machine learning`, `#European technology`

---

<a id="item-tech-news-2"></a>
### [OpenAI Details Three‑Pronged Alignment Measurement Framework](https://openai.com/index/how-we-measure-alignment) ⭐️ 8.0/10

OpenAI released a technical article describing its three‑pronged alignment measurement framework for AI safety researchers and practitioners. The framework comprises static evaluations, continuous monitoring during training and deployment, and adversarial auditing, each exposing distinct alignment characteristics while having notable limitations.

rss · OpenAI News · Dec 3, 12:00

**「Background」** Earlier OpenAI safety work stressed that systematic alignment assessment must span model development stages. This article fulfills that prerequisite by outlining how each measurement approach can be applied and where it falls short.

**「Impact」** The detailed methodology provides AI safety engineers with a practical checklist to evaluate and improve model alignment before deployment.

**Tags**: `#AI alignment`, `#AI safety`, `#evaluation methodologies`, `#OpenAI`, `#large language models`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China shuts 18 golf courses, plans more closures](https://www.cnbc.com/2026/12/04/china-golf-course-shutdown.html) ⭐️ 8.0/10

China abruptly closed 18 golf courses, with 20 to 30 more slated to shut under a government land‑use crackdown that tightens anti‑extravagance and property policies.

rss · CNBC Finance · Dec 4, 05:17

**「Background」** The closures follow a 2025 State Council notice on the &quot;cleanup, rectification and standardized management of golf courses,&quot; which is referenced on the China Golf Association&\#x27;s website but has not been made public. Beijing had already banned the use of public funds to play golf in 2015 and announced the closure of about 60 &quot;illegal&quot; courses while enforcing a moratorium on new ones.

**「Impact」** The closures threaten thousands of jobs and related revenue for golf‑course operators, players and local businesses.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/04/china-golf-course-shutdown.html">Top Chinese golf courses shut abruptly in &#x27;biggest scale ...</a></li>
<li><a href="https://www.france24.com/en/live-news/20261126-china-shuts-down-golf-courses-in-apparent-new-clampdown">China shuts down golf courses in apparent new clampdown</a></li>

</ul>
</details>

**Tags**: `#China golf course crackdown`, `#Government regulation`, `#Real estate policy`, `#Sports industry`

---