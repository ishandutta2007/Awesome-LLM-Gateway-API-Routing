![Awesome LLM Gateway & API Routing](./assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-LLM-Gateway-API-Routing

## 🌐 Top LLM Gateway & API Routing Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Unified OpenAI-Compatible APIs, Semantic Caching, Multi-Provider Fallback Routing, Token Rate Limiting & AI Guardrails*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **LLM Gateways & API Routing**. These systems sit between AI applications and foundation model providers (OpenAI, Anthropic, Google Gemini, AWS Bedrock, Azure OpenAI, vLLM, Ollama)—providing a single unified API endpoint, automatic failover and load balancing, semantic response caching, token-based rate limiting, budget governance, PII redaction, and OpenTelemetry cost/latency observability.



**Examples** include OpenRouter, Portkey, LiteLLM Proxy, Cloudflare AI Gateway, Helicone, Martian, Unify AI, Requesty, TrueFoundry, Kong AI Gateway, and `tashfeenahmed/freellmapi` (the category leaders and standout community projects). 



**Open-source emphasis**: This section is heavily expanded with every major active project for high-throughput Rust/Go/Python LLM proxies (LiteLLM, Bifrost, TensorZero, RouteLLM, One-API / New-API), cloud-native Envoy/NGINX AI gateways (Envoy AI Gateway, Kong AI Gateway, kgateway, Apache APISIX), and semantic caching/guardrail proxies (GPTCache, NeMo Guardrails, LLM Guard) — ideal for AI platform engineers, SREs, and developers building resilient, multi-provider AI infrastructure.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global LLM Gateway and AI API management market is estimated at **$1.5B–$2.5B+ in 2026** (expanding rapidly alongside enterprise GenAI adoption at a 35%+ CAGR). The sector is **moderately fragmented**, with hyperscalers and API incumbents (Cloudflare, Kong) competing against specialized AI-native gateways (OpenRouter, Portkey, LiteLLM) rather than a single winner-take-all monopoly.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Cloudflare AI Gateway](https://cloudflare.com)** | Edge-deployed AI proxy offering unified analytics, response caching, rate limiting, fallback routing, and data loss prevention across major cloud and Workers AI models. | $5/mo (Workers Paid for 1M logs/mo; 5% fee on Unified Billing credits) | 100,000 AI Gateway logs/month (Workers Free tier, forever) | ~$125B–$134B market cap; ~$2.73B–$3.0B TTM revenue (NYSE: NET) |
| **[Kong AI Gateway (Konnect)](https://konghq.com)** | Enterprise API gateway extended with AI plugins for multi-LLM semantic routing, prompt engineering templates, token rate limiting, and AI security governance. | $25/mo (Serverless AI Gateway) or $500/mo (Konnect Plus per control plane) | 30-day free trial (full Konnect features, 1M requests/mo baseline) | $2B valuation; $100M+ ARR |
| **[OpenRouter](https://openrouter.ai)** | Unified model routing API giving developers instant access to hundreds of proprietary and open-weight LLMs through a single OpenAI-compatible endpoint with automatic provider fallback. | 5.5% credit purchase fee ($0.80 min); Business 8% fee; BYOK 5% above $25k/mo | 20 RPM & 50 RPD on `:free` models (1,000 RPD after $10+ lifetime purchase) | ~$1.3B valuation |
| **[Unify AI](https://unify.ai)** | Universal LLM routing and benchmarking platform dynamically routing queries across providers based on live latency, throughput, cost, and task quality metrics. | $20/seat/mo (Base, ~800 credits); Pro $60/seat/mo (~2,400 credits) | Free Forever up to 3 seats (~100 credits/seat/mo); 14-day Pro trial | $260M valuation; $5.6M+ ARR |
| **[LiteLLM Enterprise / Cloud](https://litellm.ai)** | Managed enterprise edition of LiteLLM Proxy delivering centralized virtual key management, SSO/RBAC, spend tracking, and high-throughput routing across 100+ LLM APIs. | $0 self-hosted OSS; Enterprise license quoted annually (no token markup) | Unlimited self-hosted OSS requests; SSO free for up to 5 users | $25M+ ARR ($24.7M raised) |
| **[TrueFoundry AI Gateway](https://truefoundry.com)** | Enterprise-grade LLM gateway engineered for ultra-low-latency multi-cloud routing, RBAC governance, PII masking, and self-hosted vLLM/Triton endpoint management. | $25/user/mo (Pro, ~20,000 requests/seat; $20 per extra 100k) | Free Forever up to 3 users, 2 teams, 10,000–50,000 requests/mo, 7-day retention | ~$5M–$10M est. ARR ($21.3M raised) |
| **[Portkey](https://portkey.ai)** | Enterprise AI gateway and observability platform featuring semantic caching, automatic retries/fallbacks, virtual API keys, budget caps, and real-time guardrails across 250+ LLMs. | $49/mo (Production, 100,000 logs/mo; ~$9 per extra 100k requests) | Free Forever up to 10,000 logs/mo, 3 prompt templates, 3-day retention | ~$5M–$7M+ est. ARR ($18.1M raised; acquired by Palo Alto Networks) |
| **[Martian](https://withmartian.com)** | Intelligent model router dynamically selecting the optimal LLM for every prompt in real time to maximize response quality while cutting inference costs. | Consumption-based enterprise contracts (fraction of token cost savings) | Developer sandbox / trial access via portal (rate-limited per account) | $9M+ raised (Series A) |
| **[Requesty](https://requesty.ai)** | Developer-centric unified LLM router offering smart fallback chains, prompt caching optimization, spend alerts, and a single API key across top AI providers. | 5% platform markup on credit top-ups (no monthly or seat fees) | Free Forever up to 200 requests/day on free open-weight models | $3M–$3.58M Seed raised |
| **[Helicone](https://helicone.ai)** | Open-core AI gateway and LLM observability platform providing one-line proxy integration, caching, rate limiting, prompt versioning, and token cost analytics. | $79/mo (Pro, unlimited seats, 1,000 logs/min, 1-mo retention); Team $799/mo | Free Forever up to 10,000 requests/mo, 1 GB storage, 1 seat, 7-day retention | $0–$1M est. ARR ($1M–$1.5M raised; acquired by Mintlify) |



## 🛠️ Open-Source GitHub Projects

- **[freellmapi (`tashfeenahmed/freellmapi`)](https://github.com/tashfeenahmed/freellmapi)** <a href="https://github.com/tashfeenahmed/freellmapi/stargazers"><img src="https://img.shields.io/github/stars/tashfeenahmed/freellmapi?style=social&color=white" alt="GitHub_Stars"></a>  
  Open-source LLM API routing and aggregation project simplifying access, key rotation, and fallback orchestration across free and community-hosted LLM endpoints.

- **[LiteLLM Proxy (`BerriAI/litellm`)](https://github.com/BerriAI/litellm)** <a href="https://github.com/BerriAI/litellm/stargazers"><img src="https://img.shields.io/github/stars/BerriAI/litellm?style=social&color=white" alt="GitHub_Stars"></a>  
  Industry-standard MIT-licensed Python LLM gateway translating 100+ model APIs (OpenAI, Anthropic, Vertex, Bedrock, vLLM, Ollama) into a unified OpenAI-compatible interface with spend tracking and fallbacks.

- **[New API (`QuantumNous/new-api`)](https://github.com/QuantumNous/new-api)** <a href="https://github.com/QuantumNous/new-api/stargazers"><img src="https://img.shields.io/github/stars/QuantumNous/new-api?style=social&color=white" alt="GitHub_Stars"></a>  
  Next-generation open-source AI model interface and key distribution gateway supporting multi-provider aggregation, billing, and unified OpenAI-compatible routing.

- **[Kong Gateway (`kong/kong`)](https://github.com/kong/kong)** <a href="https://github.com/kong/kong/stargazers"><img src="https://img.shields.io/github/stars/kong/kong?style=social&color=white" alt="GitHub_Stars"></a>  
  Cloud-native, high-performance API gateway with extensible AI plugins for multi-LLM routing, prompt templates, token rate limiting, and semantic caching.

- **[One API (`songquanpeng/one-api`)](https://github.com/songquanpeng/one-api)** <a href="https://github.com/songquanpeng/one-api/stargazers"><img src="https://img.shields.io/github/stars/songquanpeng/one-api?style=social&color=white" alt="GitHub_Stars"></a>  
  Open-source LLM API management and distribution system unifying OpenAI, Azure, Anthropic, Gemini, and local models behind a single key and quota control plane.

- **[Apache APISIX (`apache/apisix`)](https://github.com/apache/apisix/stargazers"><img src="https://img.shields.io/github/stars/apache/apisix?style=social&color=white" alt="GitHub_Stars"></a>  
  Dynamic, real-time, high-performance CNCF API gateway featuring built-in AI proxy plugins for LLM load balancing, token rate limiting, and failover routing.

- **[TensorZero (`tensorzero/tensorzero`)](https://github.com/tensorzero/tensorzero)** <a href="https://github.com/tensorzero/tensorzero/stargazers"><img src="https://img.shields.io/github/stars/tensorzero/tensorzero?style=social&color=white" alt="GitHub_Stars"></a>  
  Apache-2.0 open-source Rust gateway, observability, and optimization stack unifying inference routing, ClickHouse telemetry, A/B experimentation, and automated prompt/model feedback loops.

- **[Bifrost (`maximhq/bifrost`)](https://github.com/maximhq/bifrost)** <a href="https://github.com/maximhq/bifrost/stargazers"><img src="https://img.shields.io/github/stars/maximhq/bifrost?style=social&color=white" alt="GitHub_Stars"></a>  
  Apache-2.0 ultra-fast LLM gateway written in Go engineered for sub-millisecond routing overhead, automatic provider failovers, semantic caching, and MCP tool governance.

- **[GPTCache (`zilliztech/GPTCache`)](https://github.com/zilliztech/GPTCache)** <a href="https://github.com/zilliztech/GPTCache/stargazers"><img src="https://img.shields.io/github/stars/zilliztech/GPTCache?style=social&color=white" alt="GitHub_Stars"></a>  
  Open-source semantic cache for LLMs that stores and retrieves semantically similar prompt responses to cut latency and inference costs.

- **[NeMo Guardrails (`NVIDIA-NeMo/Guardrails`)](https://github.com/NVIDIA-NeMo/Guardrails)** <a href="https://github.com/NVIDIA-NeMo/Guardrails/stargazers"><img src="https://img.shields.io/github/stars/NVIDIA-NeMo/Guardrails?style=social&color=white" alt="GitHub_Stars"></a>  
  Apache-2.0 programmable rails toolkit sitting between user applications and LLMs to enforce topical, safety, jailbreak, and fact-checking policies.

- **[RouteLLM (`lm-sys/RouteLLM`)](https://github.com/lm-sys/RouteLLM)** <a href="https://github.com/lm-sys/RouteLLM/stargazers"><img src="https://img.shields.io/github/stars/lm-sys/RouteLLM?style=social&color=white" alt="GitHub_Stars"></a>  
  Apache-2.0 framework by LMSYS for training and serving cost-aware LLM routers that dynamically dispatch simple queries to smaller open models and complex prompts to frontier models.

- **[kgateway (`kgateway-dev/kgateway`)](https://github.com/kgateway-dev/kgateway)** <a href="https://github.com/kgateway-dev/kgateway/stargazers"><img src="https://img.shields.io/github/stars/kgateway-dev/kgateway?style=social&color=white" alt="GitHub_Stars"></a>  
  CNCF sandbox cloud-native API and AI gateway supporting Kubernetes Gateway API Inference Extension, prompt enrichment, token rate limiting, and MCP server routing.

- **[LLM Guard (`protectai/llm-guard`)](https://github.com/protectai/llm-guard)** <a href="https://github.com/protectai/llm-guard/stargazers"><img src="https://img.shields.io/github/stars/protectai/llm-guard?style=social&color=white" alt="GitHub_Stars"></a>  
  MIT-licensed open-source security scanner for LLM gateways providing real-time PII anonymization, prompt-injection detection, and toxicity filtering on inputs and outputs.

- **[Envoy AI Gateway (`envoyproxy/ai-gateway`)](https://github.com/envoyproxy/ai-gateway)** <a href="https://github.com/envoyproxy/ai-gateway/stargazers"><img src="https://img.shields.io/github/stars/envoyproxy/ai-gateway?style=social&color=white" alt="GitHub_Stars"></a>  
  CNCF-backed open-source AI gateway built on Envoy Proxy and Kubernetes Gateway API providing unified LLM routing, token-based rate limiting, and upstream credential security.



- **[LiteLLM Proxy (`BerriAI/litellm`)](https://github.com)**  

  Industry-standard MIT-licensed Python LLM gateway translating 100+ model APIs (OpenAI, Anthropic, Vertex, Bedrock, vLLM, Ollama) into a unified OpenAI-compatible interface with spend tracking and fallbacks.



- **[freellmapi (`tashfeenahmed/freellmapi`)](https://github.com)**  

  Open-source LLM API routing and aggregation project simplifying access, key rotation, and fallback orchestration across free and community-hosted LLM endpoints.



- **[Bifrost (`maximhq/bifrost`)](https://github.com)**  

  Apache-2.0 ultra-fast LLM gateway written in Go engineered for sub-millisecond routing overhead, automatic provider failovers, semantic caching, and MCP tool governance.



- **[TensorZero (`tensorzero/tensorzero`)](https://github.com)**  

  Apache-2.0 open-source Rust gateway, observability, and optimization stack unifying inference routing, ClickHouse telemetry, A/B experimentation, and automated prompt/model feedback loops.



- **[RouteLLM (`lm-sys/RouteLLM`)](https://github.com)**  

  Apache-2.0 framework by LMSYS for training and serving cost-aware LLM routers that dynamically dispatch simple queries to smaller open models and complex prompts to frontier models.



- **[Envoy AI Gateway (`envoyproxy/ai-gateway`)](https://github.com)**  

  CNCF-backed open-source AI gateway built on Envoy Proxy and Kubernetes Gateway API providing unified LLM routing, token-based rate limiting, and upstream credential security.



- **[kgateway (`kgateway-dev/kgateway`)](https://github.com)**  

  CNCF sandbox cloud-native API and AI gateway supporting Kubernetes Gateway API Inference Extension, prompt enrichment, token rate limiting, and MCP server routing.



- **[Kong AI Gateway OSS (`Kong/kong`)](https://github.com)**  

  Apache-2.0 open-source API gateway featuring native AI Proxy, AI Prompt Guard, AI Semantic Cache, and multi-provider load-balancing plugins.



- **[Apache APISIX (`apache/apisix`)](https://github.com)**  

  Dynamic, real-time Apache open-source API gateway offering `ai-proxy` and `ai-rate-limiting` plugins for multi-LLM traffic splitting, token quotas, and failover.



- **[One-API / New-API (`Calcium-Ion/new-api`)](https://github.com)**  

  Popular self-hosted Go LLM API distribution and token management system aggregating OpenAI, Claude, Gemini, DeepSeek, and local models behind one unified key and billing panel.



- **[ai-panel (`ai-dashboad/ai-panel`)](https://github.com/ai-dashboad/ai-panel)**  
  MIT-licensed, self-hosted AI API gateway and token relay in Go (Kratos) and React, with OpenAI and Anthropic compatibility and cross-protocol conversion, upstream key-pool failover, rate limits, and prepaid usage billing.



- **[Portkey AI Gateway (`Portkey-AI/gateway`)](https://github.com)**  

  MIT-licensed lightweight TypeScript/Node.js edge-ready AI gateway implementing load balancing, automatic retries, fallbacks, and multimodal routing across 250+ models.



- **[Helicone Open Source (`Helicone/helicone`)](https://github.com)**  

  Apache-2.0 self-hostable AI gateway and observability suite built on Cloudflare Workers/Node and ClickHouse for request logging, caching, and rate limiting.



- **[OpenRouter / Open-WebUI Pipelines (`open-webui/pipelines`)](https://github.com)**  

  Open-source modular plugin and routing framework intercepting OpenAI-compatible API calls to inject RAG, custom model routers, filters, and rate limits.



- **[GPTCache (`zilliztech/GPTCache`)](https://github.com)**  

  MIT-licensed open-source semantic caching library storing LLM prompt embeddings in vector databases (Milvus, Qdrant, FAISS) to serve semantically similar queries in milliseconds.



- **[NVIDIA NeMo Guardrails (`NVIDIA/NeMo-Guardrails`)](https://github.com)**  

  Apache-2.0 programmable rails toolkit sitting between user applications and LLMs to enforce topical, safety, jailbreak, and fact-checking policies.



- **[LLM Guard (`protectai/llm-guard`)](https://github.com)**  

  MIT-licensed open-source security scanner for LLM gateways providing real-time PII anonymization, prompt-injection detection, and toxicity filtering on inputs and outputs.



- **[Arch Gateway (`katanemo/archgw`)](https://github.com)**  

  Apache-2.0 intelligent Layer 7 prompt gateway built on Envoy Proxy handling intent-based routing, function/tool calling, and jailbreak protection for agentic apps.



### Additional Strong Open-Source Options



- **[Semantic Router (`vllm-project/semantic-router`)](https://github.com)** for an open-source intelligent routing layer dispatching queries across self-hosted vLLM and cloud endpoints by semantic domain.

- **[BricksLLM (`bricks-cloud/BricksLLM`)](https://github.com)** for an enterprise-grade Go AI gateway providing granular API key rate limits, cost limits, and OpenTelemetry metrics.

- **[LiteLLM + Presidio (`microsoft/presidio`)](https://github.com)** for combining multi-provider LLM routing with Microsoft's open-source PII detection and redaction engine.

- **[Ollama + OpenAI Proxy (`ollama/ollama`)](https://github.com)** for routing OpenAI-compatible API traffic seamlessly to local quantized GGUF models on private hardware.

- **[Langfuse (`langfuse/langfuse`)](https://github.com)** for pairing open-source LLM gateways with prompt management, cost tracing, and automated evaluation scores.



**Frameworks for building custom systems**: Combine **LiteLLM Proxy / Bifrost / TensorZero** (for unified OpenAI-compatible routing & fallbacks) with **Envoy AI Gateway / Kong** (for edge rate limiting & mTLS), **GPTCache** (for semantic caching), **LLM Guard + Microsoft Presidio** (for PII & prompt-injection filtering), and **Langfuse** for a complete, production-grade AI gateway stack.



## 🤝 How to Contribute



1. Fork the repo.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-LLM-Gateway-API-Routing&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-LLM-Gateway-API-Routing&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-LLM-Gateway-API-Routing**! If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new gateways or updates
- 📢 **Sharing** it with your team and community
- ☕ **[Buying me a coffee](https://github.com/sponsors/ishandutta2007)** via GitHub Sponsors
