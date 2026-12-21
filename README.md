# Awesome-LLM-Gateway-API-Routing

## Top LLM Gateway & API Routing Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Unified OpenAI-Compatible APIs, Semantic Caching, Multi-Provider Fallback Routing, Token Rate Limiting & AI Guardrails*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **LLM Gateways & API Routing**. These systems sit between AI applications and foundation model providers (OpenAI, Anthropic, Google Gemini, AWS Bedrock, Azure OpenAI, vLLM, Ollama)—providing a single unified API endpoint, automatic failover and load balancing, semantic response caching, token-based rate limiting, budget governance, PII redaction, and OpenTelemetry cost/latency observability.



**Examples** include OpenRouter, Portkey, LiteLLM Proxy, Cloudflare AI Gateway, Helicone, Martian, Unify AI, Requesty, TrueFoundry, Kong AI Gateway, and `tashfeenahmed/freellmapi` (the category leaders and standout community projects). 



**Open-source emphasis**: This section is heavily expanded with every major active project for high-throughput Rust/Go/Python LLM proxies (LiteLLM, Bifrost, TensorZero, RouteLLM, One-API / New-API), cloud-native Envoy/NGINX AI gateways (Envoy AI Gateway, Kong AI Gateway, kgateway, Apache APISIX), and semantic caching/guardrail proxies (GPTCache, NeMo Guardrails, LLM Guard) — ideal for AI platform engineers, SREs, and developers building resilient, multi-provider AI infrastructure.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms



- **[OpenRouter](https://openrouter.ai)**  

  Unified model routing API giving developers instant access to hundreds of proprietary and open-weight LLMs through a single OpenAI-compatible endpoint with automatic provider fallback.



- **[Portkey](https://portkey.ai)**  

  Enterprise AI gateway and observability platform featuring semantic caching, automatic retries/fallbacks, virtual API keys, budget caps, and real-time guardrails across 250+ LLMs.



- **[LiteLLM Enterprise / Cloud](https://litellm.ai)**  

  Managed enterprise edition of LiteLLM Proxy delivering centralized virtual key management, SSO/RBAC, spend tracking, and high-throughput routing across 100+ LLM APIs.



- **[Cloudflare AI Gateway](https://cloudflare.com)**  

  Edge-deployed AI proxy offering unified analytics, response caching, rate limiting, fallback routing, and data loss prevention across major cloud and Workers AI models.



- **[Helicone](https://helicone.ai)**  

  Open-core AI gateway and LLM observability platform providing one-line proxy integration, caching, rate limiting, prompt versioning, and token cost analytics.



- **[Martian](https://withmartian.com)**  

  Intelligent model router dynamically selecting the optimal LLM for every prompt in real time to maximize response quality while cutting inference costs.



- **[Unify AI](https://unify.ai)**  

  Universal LLM routing and benchmarking platform dynamically routing queries across providers based on live latency, throughput, cost, and task quality metrics.



- **[Requesty](https://requesty.ai)**  

  Developer-centric unified LLM router offering smart fallback chains, prompt caching optimization, spend alerts, and a single API key across top AI providers.



- **[TrueFoundry AI Gateway](https://truefoundry.com)**  

  Enterprise-grade LLM gateway engineered for ultra-low-latency multi-cloud routing, RBAC governance, PII masking, and self-hosted vLLM/Triton endpoint management.



- **[Kong AI Gateway (Konnect)](https://konghq.com)**  

  Enterprise API gateway extended with AI plugins for multi-LLM semantic routing, prompt engineering templates, token rate limiting, and AI security governance.



## Open-Source GitHub Projects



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



## How to Contribute



1. Fork the repo.
