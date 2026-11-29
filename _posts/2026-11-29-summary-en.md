---
layout: default
title: "Horizon Summary: 2026-11-29 (EN)"
date: 2026-11-29
lang: en
---

> From 67 items, 3 important content pieces were selected

---

**AI Engineering / Research**
1. [Code-driven AI illustrations](#item-ai-tech-1) ⭐️ 8.0/10

**Technology News**
1. [Malicious GGUF Models on Hugging Face Linked to 2,400+ Attacks](#item-tech-news-1) ⭐️ 8.0/10
2. [PocketBase moves off GitHub to self-hosted Git forge](#item-tech-news-2) ⭐️ 7.0/10

---

## AI Engineering / Research

<a id="item-ai-tech-1"></a>
### [Code-driven AI illustrations](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 8.0/10

Simon Willison reports that recent frontier LLMs from the second half of 2026 became much better at visual reasoning and creative design, so asking text-output models to create 2D images or 3D models often produced useful or impressive results. His code-driven SVG poster example used Gemini 4 Neon to create a Kakapo recovery poster and iterate on it. Willison argues that code-driven AI illustrations are more useful than dedicated image models for many design and engineering uses, though photorealistic generation still favors image models.

rss · Simon Willison · Nov 28, 17:45

**「Method」** Willison describes a workflow in which an LLM is connected to a coding-agent environment and writes code to generate an image. Gemini 4 Neon in AI Studio produced an SVG poster, and the session involved iteration prompts such as making the kakapo more realistic, especially the face, using image search for references, and fixing text that did not fit the pill. The final SVG was editable as text or in Inkscape, Adobe Illustrator, or Boxy SVG. He contrasts this with bitmap image models such as Stable Diffusion, DALL-E, Midjourney, Nano Banana, and ChatGPT Images, which can edit images but may glitch, mishandle text, or lack direct layer control. Ideogram 4.0 claimed bounding-box layout control through structured JSON prompting. Code-generated images can target SVG, HTML and CSS, Canvas, Blender scripts, WebGPU shaders, PDF, or other file-based image outputs.

**「Engineering Takeaway」** For application development, code-driven AI illustration is worth adopting when editable, text-consistent, and remixable graphics are needed, such as explanatory diagrams, posters, UI components, visualizations, or game assets. The main benefit is direct control through code rather than fragile image editing. Practical caveats include the need for rendering or validation when models generate SVG, typography and layout checks, and the fact that dedicated image models remain preferable for photorealistic images. Willison&\#x27;s broader point is that text-output LLMs gained visual design ability enough that specialist image models became less necessary for design-centric work, echoing the bitter lesson.

**Tags**: `#svg`, `#coding-agents`, `#design`, `#text-to-image`, `#agentic-ux`

---

## Technology News

<a id="item-tech-news-1"></a>
### [Malicious GGUF Models on Hugging Face Linked to 2,400+ Attacks](https://malspark.com/blog/malicious-gguf-models-hugging-face/) ⭐️ 8.0/10

A security investigation published by Malspark reports that GGUF-format LLM models uploaded to Hugging Face contained hidden payloads and were used in more than 2,400 victim attacks. The affected artifacts are quantized model files that users download and run locally with runtimes such as llama.cpp, and the report attributes the malicious content to the uploaded files themselves, hidden in model weights and metadata. The attack count and the payload description come from the investigating group&\#x27;s own blog post, and no independent confirmation or full technical write-up accompanied the item.

hackernews · homarp · Nov 28, 11:57 · [Discussion](https://news.ycombinator.com/item?id=50676752)

**「Background」** The reported concern involves GGUF, a quantized file format used for running large language models locally, and the security question of how malicious content can be hidden in model-related files. Because GGUF files can include metadata and are consumed by local inference tools, the incident raises questions about where harmful content may reside. The supplied source did not include the full article text, so this background remains at the level of the reported issue.

**「Practical consequence」** Anyone loading third-party GGUF files from Hugging Face should treat each download as untrusted executable content and isolate the inference process, because the reported incidents involved ordinary-looking model uploads rather than a patched server-side flaw. Commenters on the thread described running llama.cpp inside a VM reachable only through a restricted connection, and one argued that setups without that kind of isolation were already insecure since the payload was delivered through the model&\#x27;s chat template instead of an inference-engine bug.

**「What commenters argued」** The most substantive argument, from user mrob, was that inspection is not a viable defense: the exploit ran through the chat template, the same instructions could be encoded directly in the weights, and without true open source there is no way to know what a file contains, so only strong sandboxing helps. User catlifeonmars pushed back on the details, asking whether the malware lived entirely in a metadata file that injected hidden prompts rather than in poisoned weights, and msdz framed the whole episode as predictable given that a centralized, nominally trusted hub distributes gigabyte-sized user-uploaded blobs.

**Tags**: `#LLM`, `#AI Safety`, `#Hugging Face`, `#Model Security`, `#Malware`

---

<a id="item-tech-news-2"></a>
### [PocketBase moves off GitHub to self-hosted Git forge](https://github.com/pocketbase/pocketbase/issues/7872) ⭐️ 7.0/10

PocketBase announced it is leaving GitHub and will be hosted on a self-hosted git forge based on BugStage/Gitea instead of the public repository. The shift aims to give the project full control over its codebase and protect against a single maintainer losing interest on GitHub, although it transfers hosting costs and operational duties to the project&\#x27;s operators.

hackernews · p2detar · Nov 28, 22:12 · [Discussion](https://news.ycombinator.com/item?id=50682659)

**「PocketBase Git Forge Background」** PocketBase&\#x27;s reported shift from GitHub to a custom git forge is situated in the open-source hosting concerns that solo maintainers can face when relying on commercial platforms. The related background comes from BugStage, a simple Git web server and discussions board for single-maintainer projects associated with PocketBase&\#x27;s maintainer, though it remains a side project with expectations that may need to be lowered. PocketBase itself is an open-source backend often described as a Firebase alternative built around SQLite, Go, built-in authentication, real-time subscriptions, file storage, APIs, and a web admin dashboard.

**「Effects on Users and Maintainers」** Contributors who previously cloned the repo from GitHub may need to install and run a git forge instance and cover server and domain expenses, so keeping the code online is no longer free. Some propose self-hosting their own Gitea on a local k3s cluster or using S3-only options like gitsocial.org, warning that ongoing maintenance and payment obligations fall on the maintainers.

**「Community Reaction」** Mtlynch likes BugStage as a simple forge for single maintainers but cautions readers to lower expectations and notes it is a side project. Alexjplant advocates running future projects on his own Gitea instance on a local k3s cluster, citing low cost and sufficient tooling. Macki0 highlights the risk that without active GitHub attention the code can stagnate and adds ongoing cost. Delf suggests gitsocial.org for S3-only hosting, and Heavensteeth praises moving away from commercial platforms. Overall sentiment is supportive yet acknowledges maintenance burdens.

<details><summary>References</summary>
<ul>
<li><a href="https://bugstage.dev/">BugStage - Git web server and discussions board for single-maintainers</a></li>
<li><a href="https://www.youtube.com/watch?v=rTvCS_M0ZPg">PocketBase : One File That Replaces Firebase? (Firebase...) - YouTube</a></li>

</ul>
</details>

**Tags**: `#Open Source`, `#GitHub`, `#Self-hosted Git forges`, `#BugStage`, `#PocketBase`

---