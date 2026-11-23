---
layout: default
title: "Horizon Summary: 2026-11-23 (EN)"
date: 2026-11-23
lang: en
---

> From 62 items, 3 important content pieces were selected

---

**Technology News**
1. [Google&\#x27;s semantic governance blocks AI agent tool calls pre-execution](#item-tech-news-1) ⭐️ 8.0/10
2. [Pipecat v1.17.0 adds native SIP transport and AWS STT language identification](#item-tech-news-2) ⭐️ 7.0/10
3. [OpenAI analysis of perplexity-intelligence relationship in language models](#item-tech-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Google&\#x27;s semantic governance blocks AI agent tool calls pre-execution](https://news.google.com/rss/articles/CBMihgFBVV95cUxPX2lKVkZjMWZtSFZHVFhGLXJia0hTaXBjS3NLZE13MWdzU01rcVJKaElJUmMwS0V3ZW5NV2NtYXhINUdvRjBhbnRHdjBJXy1yRnhYdVJ2UlItOGdKekwzNWpZbFh1SS13NFJmUGZ4MWI2b2cweWktay1IbDdScXJoUU93aWJWZw?oc=5) ⭐️ 8.0/10

Google has introduced semantic governance policies that can intercept and block an AI agent&\#x27;s tool calls before execution. This pre-execution control layer evaluates the intent and context of tool invocations against defined safety policies. The capability is positioned as a new AI safety control for agent-based systems.

google\_news · Help Net Security · Nov 23, 00:27

**「Background」** AI agents can invoke tools and take actions, so organizations need controls that evaluate a tool call before it executes rather than only after the fact. Google’s semantic governance policies use natural-language constraints to check agent tool calls and can stop a call before it runs, with the capability described as available in preview in the Gemini platform.

**「Impact」** Developers building AI agents on Google&\#x27;s platform must now account for pre-call policy evaluation that can halt tool execution, requiring adjustments to error handling and fallback logic.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/semantic-governance-overview">Semantic governance policies overview | Gemini Enterprise ...</a></li>
<li><a href="https://developers.googleblog.com/check-what-your-ai-agents-do-before-they-do-it-with-semantic-governance-policies/">Check what your AI agents do before they do it, with Semantic ...</a></li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-semantic-governance">Configure semantic governance policies | Gemini Enterprise ...</a></li>

</ul>
</details>

**Tags**: `#AI governance`, `#AI safety`, `#Google`, `#AI agents`, `#tool usage`

---

<a id="item-tech-news-2"></a>
### [Pipecat v1.17.0 adds native SIP transport and AWS STT language identification](https://github.com/pipecat-ai/pipecat/releases/tag/v1.17.0) ⭐️ 7.0/10

Pipecat v1.17.0, published November 22, 2026, adds \`SIPTransport\`, a native SIP transport built on baresip-python that registers a SIP account or dials through a registration-less trunk and covers dial-in, dial-out, DTMF in both directions, hold/resume and VP8 video; it installs with the \`pipecat-ai\[sip\]\` extra. The development runner now serves SIP bots: \`-t sip\` starts an HTTP server exposing \`POST /start\` and \`POST /daily-sip-trunk-webhook\`, \`-t sip -d\` runs a single bot immediately, and \`-t sip\` without \`SIP\_USER\`/\`SIP\_DOMAIN\` provisions a temporary Daily SIP client from \`DAILY\_API\_KEY\`, prints its dialable URI and deletes the client when the bot exits. On the speech side, \`AWSTranscribeSTTService\` gains automatic language identification: \`Settings.language\_options\` lists the candidate languages, \`identify\_multiple\_languages\` labels the language of each segment for speakers who switch mid-conversation, and \`preferred\_language\` helps AWS settle on the likely language sooner. The release also adds \`RimeRealtimeLLMService\` for Rime Prism speech-to-speech \(via the \`rime\` extra\), a \`vad\_force\_turn\_endpoint\` option for \`DeepgramFluxSTTService\` and \`DeepgramFluxSageMakerSTTService\`, and \`traced\_realtime\_llm\`, a class decorator that traces a realtime LLM service&\#x27;s replies and function calls from the frames it pushes.

github · github-actions\[bot\] · Nov 22, 23:54

**「Background」** Before this release, \`-t sip\` in the development runner ran one bot immediately with no server, and Pipecat&\#x27;s SIP path was Daily-shaped: the new transport&\#x27;s dial API \(\`on\_dialin\_ready\`, \`start\_dialout\(\)\`, \`sip\_refer\(\)\`\) is described as the Daily dial vocabulary, and the runner&\#x27;s \`/daily-sip-trunk-webhook\` endpoint is a local stand-in for Pipecat Cloud&\#x27;s handler of Daily SIP-trunk notifications. v1.17.0 keeps that route but puts a native baresip-python stack under it, so a bot can register plain SIP credentials directly with no Daily room in the media path, and \`create\_transport\(\)\` builds the transport from either plain runner arguments carrying \`sip\_client\` or Pipecat Cloud&\#x27;s request body, letting the same bot line run locally and on Pipecat Cloud.

**「Who is affected」** The \`-t sip\` flag is not backward compatible: it now starts an HTTP server rather than running a single bot, so local scripts and notes that invoke \`-t sip\` to launch one bot have to move to \`-t sip -d\`. Deployments also have to plan for NAT: the runner turns on STUN by default via \`SIP\_STUN\_SERVER\` \(default \`stun.l.google.com\`, disabled with \`SIP\_STUN\_SERVER=off\`\), but the release notes that behind a symmetric NAT such as an AWS NAT Gateway the STUN-advertised address is unreachable, so those setups need either a peer that latches onto the bot&\#x27;s RTP source address or \`medianat=turn\` with a TURN server. The new attended transfer, \`SIPTransport.sip\_attended\_transfer\(\)\`, is REFER-based and likewise requires a REFER-capable peer such as FreeSWITCH, Asterisk or Kamailio rather than a carrier PSTN trunk.

**Tags**: `#speech\_recognition`, `#SIP`, `#multilingual`, `#open\_source`

---

<a id="item-tech-news-3"></a>
### [OpenAI analysis of perplexity-intelligence relationship in language models](https://openai.com/index/perplexity-and-intelligence/) ⭐️ 7.0/10

OpenAI published an analysis titled &\#x27;Perplexity and Intelligence&\#x27; examining the relationship between perplexity and model intelligence in language models. The work connects prediction performance to broader notions of model capability and evaluation, aiming to inform rather than replace existing metrics. It is intended for AI researchers and practitioners rather than representing a product release.

hackernews · acossta · Nov 22, 17:06 · [Discussion](https://news.ycombinator.com/item?id=50601525)

**「Background」** Perplexity quantifies a language model&\#x27;s uncertainty in predicting the next token within a sequence, serving as a practical measure of prediction accuracy. It is mathematically rooted in cross-entropy loss and has been widely used as a proxy for model capability in AI research. The concept gained prominence as a way to assess how efficiently a model compresses and predicts raw text data.

**「Impact」** The analysis has stimulated renewed discussion among AI practitioners about the role of perplexity in model evaluation, particularly for models emphasizing reasoning capabilities.

**「Community Discussion」** A commenter defined perplexity as the degree of surprise in predicting the next token, linking it to cross-entropy loss and vocabulary size, while another debated its correspondence to intelligence and cited a 2008 paper. A third commenter claimed Microsoft&\#x27;s MAI-2 Base achieved a log-perplexity of 0.819 on OpenAI&\#x27;s evaluation set, attributing the figure to a Suleyman tweet, though these claims reflect community perspectives rather than source-verified results.

**Tags**: `#language models`, `#perplexity`, `#model evaluation`, `#AI research`, `#OpenAI`

---