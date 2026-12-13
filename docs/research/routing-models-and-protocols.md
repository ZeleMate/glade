# Dynamic Model Routing (NeMo Switchyard), Open-Weight Frontier Models, and Agent Protocols (ACP, MCP, A2A)

> **Wayfinder Research Ticket:** #5 (`ZeleMate/glade`)  
> **Scope:** Primary-source architectural investigation of NVIDIA NeMo Switchyard and dynamic LLM routing, late-2026 open-weight frontier models and minimal-harness (*Freehand*) readiness, serverless/self-hosted inference providers, and interoperability across **ACP**, **MCP**, and **A2A**.  
> **Vocabulary:** All design concepts use the canonical domain terms defined in `GLOSSARY.md` (`Control Plane`, `Inference Gateway`, `Built-in Harness`, `Profile Overlay`, `Executor`, `Subscription Harness Adapter`, `Runner`, `Workflow`, `Phase`, `Artifact`, `Gate`, `Channel`, `Run`, `Run State`).

---

## Executive Summary

Glade's **Inference Gateway**, **Built-in Harness**, and **Executor** boundaries sit at the convergence of three late-2026 shifts in agent infrastructure:

1. **Trajectory-Aware Dynamic Routing (`NVIDIA-NeMo/Switchyard`):** Rather than routing every agent turn statically to one frontier model or relying purely on single-turn prompt classifiers, **NVIDIA NeMo Switchyard** (Apache-2.0, Rust core `libsy` with Python bindings and `routes.toml`) introduces execution-telemetry-driven tier escalation (`stage_router`) alongside semantic task triage (`llm_classifier`) over OpenAI Chat, OpenAI Responses, and Anthropic Messages wire protocols. For Glade, embedding Switchyard's `libsy` logic (or adopting its `stage_router` + `tool_semantics` contract inside our **Inference Gateway** alongside **OpenRouter** ZDR sticky routing) yields frontier reliability at blended open-weight costs—while **NeMo-Relay** / **OpenShell** patterns handle credential isolation and privacy pinning outside the router itself.
2. **Minimal-Harness Reversal (*Freehand*) & Open-Weight Frontier Readiness:** Microsoft Research's *Freehand* ([arXiv:2612.02442](https://arxiv.org/abs/2612.02442)) empirically demonstrates a **crutch-to-cage reversal**: heavy harnesses help weaker models but actively degrade accuracy, latency, and cost on frontier models, which perform best with a ~200-word runtime prompt, a shell tool, model-managed memory, and an honest resource meter. Meanwhile, late-2026 open-weight models—**DeepSeek V4**, **Qwen3.8 / Qwen4**, **Kimi K3**, **GLM-5.3**, **Llama 4**, and **NVIDIA Nemotron-3**—have converged on **1M+ context windows**, strong native tool calling, and competitive SWE-bench performance. This directly validates Glade's **Built-in Harness** (*Freehand*-minimal by default) paired with removable, model-scoped **Profile Overlays** for weaker or locally quantized models, routed via **OpenRouter** (`provider.zdr`, sticky prefix caching) or local **Ollama** / **llama.cpp** / **SGLang**.
3. **Protocol Separation of Concerns (`MCP` + `ACP` + `A2A`):**
   - **MCP** (`modelcontextprotocol.io`, `2026-07-28` spec): Standardizes *Executor ↔ Tools/Data* via **Streamable HTTP**, **OAuth 2.1**, progressive tool discovery, and long-running **Tasks**. Glade should adopt MCP natively as both a **Phase**-scoped tool injection plane and a **Control Plane** bridge (`emit_artifact` / `Tasks`).
   - **ACP** (`agentclientprotocol.com`): Standardizes *Control Plane ↔ Coding Harness* over JSON-RPC 2.0 (`stdio` / HTTP+SSE / WS) with `session/request_permission` callbacks. Glade should keep native **Subscription Harness Adapters** for tier-1 CLIs (preserving strict JSON Schema, sandboxing, and spend caps) and maintain **one generic ACP Adapter** for the long tail.
   - **A2A** (`a2a-protocol.org`, v1.0 under Linux Foundation): Standardizes *Agent ↔ Peer Agent* black-box federation via `AgentCard` (`/.well-known/agent-card.json`), `SendMessage`, and `SubscribeToTask` over JSON-RPC, REST, and gRPC. Glade should **defer A2A to post-v0.1** while keeping **Channel** and **Executor** interfaces clean enough to wrap external A2A agents or publish Glade **Agents** later.

---

## 1. NVIDIA NeMo Switchyard & Dynamic Model Routing

**Primary Sources:**
- Repository: [github.com/NVIDIA-NeMo/Switchyard](https://github.com/NVIDIA-NeMo/Switchyard) (Apache-2.0)
- Documentation: [nvidia-nemo.github.io/Switchyard/](https://nvidia-nemo.github.io/Switchyard/)
- Companion Gateway: [github.com/NVIDIA/NeMo-Relay](https://github.com/NVIDIA/NeMo-Relay) (`switchyard-nemo-relay-plugin`)

### 1.1 Architecture of `NVIDIA-NeMo/Switchyard`

**NeMo Switchyard** is an Apache-2.0 open-source dynamic model router and proxy engineered specifically for multi-turn agentic workloads where routing every turn to a flagship model is cost-prohibitive, yet static routing to a small model degrades multi-step reliability:

- **Rust Core + Polyglot Packaging (`libsy`):** Switchyard is structured around a Rust core library (`libsy` / `switchyard-libsy`, ~62% Rust, ~33% Python bindings), runnable either as an embeddable library inside a gateway/runtime or as a standalone HTTP proxy (`switchyard-server --config routes.toml`). Its Rust core makes it directly embeddable if Glade's **Inference Gateway** or hot-path proxy runs in Rust, and consumable via HTTP/FFI/plugins from TypeScript.
- **Wire-Protocol Compatibility & Translation:** Switchyard natively accepts and translates across **OpenAI Chat Completions**, **OpenAI Responses**, and **Anthropic Messages** wire formats. An **Executor** or **Built-in Harness** speaking one client dialect can transparently target open-weight OpenAI-compatible endpoints (vLLM, SGLang, Ollama, OpenRouter) or Anthropic endpoints without client rewrites.
- **Declarative Configuration (`routes.toml`):** Deployment separates:
  1. `[llm_clients.<name>]` — protocol format (`openai_chat`, etc.), `base_url`, and environment-bound API key references (`api_key_env`).
  2. `[targets.<tier>]` — concrete upstream model IDs bound to a client (`capable`, `efficient`).
  3. `[routes.<route_id>]` — client-facing virtual model IDs bound to a routing strategy (`passthrough`, `auto`, `stage_router`, `llm_classifier`, `escalation`, or composite profiles).
- **Observability:** Emits structured OpenTelemetry metrics and trajectory logs (compatible with agent trajectory formats such as ATOF) capturing routing decisions, token savings, and escalation triggers.

### 1.2 Core Routing Algorithms: `stage_router` and `llm_classifier`

Switchyard's differentiator over generic API proxies is that it routes based on **agent execution trajectory**, not just the initial user prompt:

1. **`stage_router` (Execution-Telemetry-Driven Tier Escalation):**
   - Evaluates observable turn-by-turn signals from recent tool calls and tool results across `recent_turn_window` turns—**without requiring access to hidden model chain-of-thought**.
   - **Semantic Tool Classification (`tool_semantics`):** Maps tools and shell command patterns in `routes.toml` into semantic buckets:
     - `observe` — read-only inspection (`grep`, `ls`, `cat`, `find`, `head`, `tail`, file reads) that generally stays on the `efficient` tier.
     - `mutate` — state-changing writes (`patch`, `sed -i`, `cat >`, file edits) that heighten risk or trigger closer oversight.
     - `plan` / neutral forward progress — orchestration and planning turns.
   - **Escalation & Hysteresis Controls:** Configured via `picker` (`efficient_first` vs. `capable_first` for Plan-then-Execute workflows) and `confidence_threshold`. When an efficient model encounters repeated tool errors, test failures, or stalled mutation loops, `stage_router` escalates the turn to the `capable` frontier tier; when signals are ambiguous, it can fall back to a fast judge model.

2. **`llm_classifier` (Semantic Task Triage):**
   - Uses a small, low-latency judge model to inspect incoming human turns before dispatch.
   - **Modes:** `mode = "capability"` estimates the solve-probability that an `efficient` model can handle the request against a threshold before routing; `mode = "escalation"` attempts the `efficient` tier first and escalates on failure.
   - **Session Affinity (`classify_trigger`):** Supports running classification per request, per user turn, or **once per session**—critical for preserving KV/prefix prompt-cache locality across multi-turn coding loops.

### 1.3 Privacy/Policy Routing & Companion NVIDIA Components

A crucial architectural nuance verified from primary sources: **Switchyard itself is a model-routing engine, not a standalone PII firewall or OS sandbox.**

- **Privacy Pinning via `routes.toml` + Gateway Separation:** Sensitive payloads can be routed deterministically to local/private `llm_clients` (e.g., local Ollama/vLLM or ZDR-pinned OpenRouter routes) via explicit route profiles, while **gateway/security layers** sit upstream or beside Switchyard to handle credential isolation, PII masking, and log scrubbing:
  - **NVIDIA NeMo Relay (`NVIDIA/NeMo-Relay`):** Rust-core / Envoy-compatible LLM and tool interception middleware that embeds Switchyard via `switchyard-nemo-relay-plugin`, adding lifecycle interception, cost accounting, guardrails, and observability.
  - **NVIDIA OpenShell (`ai-openshell/openshell`):** Provides the complementary `https://inference.local` out-of-process privacy proxy that strips placeholder tokens inside the **Runner** and injects real provider credentials only on allowlisted routes.
  - **Kong AI Gateway Integration:** Demonstrates the clean separation of concerns—Kong owns virtual keys, rate limits, and PII redaction; Switchyard decides model tiering.
  - **NVIDIA Dynamo (`--router-mode kv`):** Operates one layer *below* Switchyard in multi-GPU datacenter clusters, routing requests to the specific vLLM/SGLang/TensorRT-LLM worker holding overlapping KV cache blocks. **Skip Dynamo for Glade v0.1** (datacenter multi-GPU scope; incompatible with our $5–$30/month cloud tier and local laptops).

> **Operational Privacy Warning:** When enabling `llm_classifier` on sensitive workloads, ensure the classifier judge itself points to a local or ZDR-certified model—never leak raw sensitive prompts to an unvetted third-party judge just to decide whether to route locally.

### 1.4 Best-Tool-First Evaluation of Routing Alternatives

| Router / Gateway | Stack & License | Core Strength | Routing Intelligence | Overhead & Fit for Glade |
|---|---|---|---|---|
| **NeMo Switchyard** ([`NVIDIA-NeMo/Switchyard`](https://github.com/NVIDIA-NeMo/Switchyard)) | Rust (`libsy`) + Python; Apache-2.0 | **Best-in-class agent trajectory routing** (`stage_router`, `tool_semantics`) + OpenAI/Anthropic translation | Execution telemetry (`observe`/`mutate`/`plan` + error signals) + `llm_classifier` + session affinity | **Adopt pattern / embed `libsy`** inside Glade's **Inference Gateway** (or wrap `stage_router` + `routes.toml` model). |
| **Bifrost** ([`maximhq/bifrost`](https://github.com/maximhq/bifrost)) | Go; Apache-2.0 | Ultra-low-latency (~11 us at 5k RPS) multi-provider gateway, failover, semantic cache, MCP gateway | Weighted load balancing, capacity/latency routing, rule fallbacks (no native agent tool-trajectory router) | Strong reference/option if Glade wants a standalone Go proxy, though embedding in Rust/TS avoids an extra daemon. |
| **LiteLLM Proxy** ([`BerriAI/litellm`](https://github.com/BerriAI/litellm)) | Python (+ Rust core beta); MIT/Apache-2.0 | Broadest provider catalog (100+ providers), virtual keys, spend tracking; natively integrates Switchyard as an auto-router | Fallbacks, budget routing, plus Switchyard `stage_router` plugin | Heavy Python memory/concurrency footprint in pure Python mode; unnecessary if Glade builds a lean **Inference Gateway** over OpenRouter + `libsy`. |
| **RouteLLM** ([`lm-sys/RouteLLM`](https://github.com/lm-sys/RouteLLM)) | Python; Apache-2.0 | Academic/ML router training & evaluation (matrix factorization, BERT/similarity classifiers) | Single-turn prompt complexity classification | Useful offline eval benchmark; lacks multi-turn tool-trajectory state and production gateway translation. |
| **vLLM Semantic Router** ([`vllm-project/semantic-router`](https://github.com/vllm-project/semantic-router)) | Go/Rust/Python ecosystem; Apache-2.0 | Intent-aware routing closely paired with self-hosted vLLM clusters | Semantic/intent policy classification across private/cloud models | Designed primarily for vLLM-centric self-hosted clusters rather than lightweight BYOK/serverless laptops. |
| **OpenRouter** ([`openrouter.ai`](https://openrouter.ai)) | Managed API Gateway | Zero-ops access to frontier + open-weight models, exact USD `cost` accounting, `zdr`, 60-min sticky prefix routing | Provider-level (`:floor`, `:nitro`, `require_parameters`, `zdr`), not agent-turn escalation | **Essential v0.1 upstream target** beneath Glade's **Inference Gateway** (Switchyard picks *which model*; OpenRouter picks *which compliant host*). |

**Synthesis:** Switchyard and OpenRouter operate at **orthogonal, complementary layers**. Glade's **Inference Gateway** should own **model-tier routing** (using Switchyard's `stage_router` + **Workflow Phase** hints + privacy-tier pinning), while delegating **provider-endpoint selection** for cloud open-weight models to OpenRouter (`provider.zdr`, `require_parameters: true`, sticky caching) or direct BYOK/local endpoints (`Ollama` / `llama.cpp` / `SGLang`).

---

## 2. Open-Weight Frontier Models, Minimal-Harness Readiness, and Inference Providers (Late 2026)

### 2.1 Microsoft Research *Freehand* & The Minimal-Harness Validation

**Primary Sources:**
- Paper: [*Freehand: The Bitter Lesson Comes to Agent Harnesses*](https://arxiv.org/abs/2612.02442) (arXiv:2612.02442, Dec 2026)
- Repository & Portal: [github.com/microsoft/FreeHand](https://github.com/microsoft/FreeHand) · [microsoft.github.io/FreeHand/](https://microsoft.github.io/FreeHand/)

*Freehand* empirically tested Rich Sutton's *Bitter Lesson* on coding/agent harnesses by replacing multi-page system prompts, 20+ bespoke tools, fixed timeouts, and opaque auto-compaction with three primitives:
1. **A ~200-word runtime description** (zero prescribed workflows or behavioral heuristics).
2. **A single `bash` tool** (the model writes its own scripts, manages background jobs, and sets its own timeouts).
3. **Model-managed memory (`transcript.json`) + an honest resource meter** (a per-turn status footer reporting context size, token usage, cost, and elapsed time).

**Core empirical finding—the Crutch-to-Cage Reversal:**
- On **frontier models**, *Freehand* outperformed heavy first-party harnesses (Claude Code, Codex, Gemini CLI) across five domains at roughly **half the cost** and lower latency—proving rigid scaffolding acts as a **cage** for capable models.
- On **smaller/weaker models**, however, heavy preset harnesses acted as a necessary **crutch**; stripping all structure degraded reliability.

**Direct architectural mapping to Glade:**
Glade's **Built-in Harness** ("The Doctor") should ship *Freehand*-minimal by default (shell, agent-managed **Memory**, honest resource meter, and progressive MCP/Skills discovery), paired with **explicit, removable, model-scoped Profile Overlays** that activate only when the **Inference Gateway** routes a **Phase** to a weaker or quantized open-weight model (e.g., adding structured diff helpers, stricter JSON schemas, or explicit bash usage hints). Crucially, security boundaries and budget caps remain **deterministic outside the LLM** in the **Runner** and **Control Plane**.

### 2.2 Late-2026 Open-Weight Frontier Model Evaluation

Across late-2026 open-weight releases, flagship MoE architectures have standardized on **1M+ token context windows**, strong post-trained function calling (evaluated on BFCL and SWE-bench harnesses), and native reasoning toggles:

| Model Family & Representative Checkpoints | Architecture (Total / Active) | Context Window | Tool Calling & *Freehand* Readiness | Prompt Caching Posture | License & Deployment Tier |
|---|---|---|---|---|---|
| **DeepSeek V4** (`DeepSeek-V4-Pro`, `DeepSeek-V4.1-Flash`) | MoE: ~1.6T / ~49B active (Pro); ~284B / ~13B active (Flash) | **1M** (DeepSeek Sparse Attention) | **High**: Elite multi-step reasoning, bash/terminal repair, and BFCL tool accuracy; Pro is *Freehand*-ready; Flash excels as `stage_router` `efficient` tier | **Gold standard** on first-party API (automatic prefix caching, 50x cache-hit discount off-peak); supported on SGLang/vLLM & OpenRouter hosts | **MIT License**; serverless API / OpenRouter / datacenter GPU (Flash runnable on multi-GPU workstations) |
| **Qwen (`Qwen3.8` / `Qwen4` / `Qwen3` series)** (`Qwen4-35B-A3B`, `Qwen3-235B-A22B`, `Qwen3.8-27B`) | Hybrid Gated DeltaNet + Sparse Attention MoE / Dense | **128K–1M** (1M native on Qwen4-35B-A3B & flagships) | **High**: Consistently top-tier structured JSON/tool-calling accuracy; `35B-A3B` and `27B` are workstation/laptop sweet spots with a light **Profile Overlay** | Automatic prefix caching via SGLang RadixAttention / vLLM APC / serverless providers | **Apache-2.0** on core open checkpoints (custom commercial terms on certain Max tiers); local Apple Silicon (`35B-A3B` / `27B`) + serverless |
| **Kimi (`Kimi K2.5`, `Kimi K3`)** | `K3`: ~2.8T MoE (KDA + AttnRes + LatentMoE) | **262K** (K2.5) / **1M** (K3) | **High**: Excels at long-horizon multi-tool trajectories (5+ calls/turn) and massive repo ingestion; strong *Freehand* candidate via API | Supported on Moonshot API and SGLang/vLLM deployments | Selective open-weight / Kimi license; cloud/datacenter API only (too large for local laptops) |
| **GLM (`GLM-5.3`, `GLM-5.3-Flash`)** | MoE: ~743B–753B (5.3); ~320B / ~18B active (`5.3-Flash`) | **1M** (up to 128K output) | **Very High**: Top open-weight SWE-bench contender alongside DeepSeek V4 Pro; robust patch/debug loops | Supported on Z.ai API and vLLM/SGLang hosts | Custom GLM open-weight license (Flash broadly open-weight; flagship weights carry selective/cyber terms); cloud API |
| **Meta Llama 4** (`Llama-4-Scout`, `Llama-4-Maverick`) | Early-fusion multimodal MoE: 109B / 17B active (`Scout`); 400B / 17B active (`Maverick`) | **10M** (`Scout`) / **1M** (`Maverick`) | **Medium–High**: Huge multimodal context ingestion (`Scout`), though trails DeepSeek V4 / GLM-5.3 on hard SWE-bench repairs; benefits from **Profile Overlay** | Supported across Fireworks, Together, DeepInfra, Cerebras, vLLM/SGLang | **Llama 4 Community License**; serverless (Cerebras/Fireworks/Together) or single-H100 (`Scout` quantized) |
| **NVIDIA Nemotron-3** (`Nano-4B`, `Nano-30B-A3B`, `Super-120B-A12B`, `Ultra-550B`) | Hybrid Mamba-2 + Transformer MoE (plus LatentMoE/MTP) | Up to **1M** (`Super-120B`) | **Medium–High**: `enable_thinking` toggle maps directly to Glade **Phase** budgets; `Nano-4B`/`30B-A3B` ideal for local `stage_router` triage or `efficient` tier with **Profile Overlay** | Native prefix caching via vLLM/SGLang/OpenRouter; linear Mamba-2 state keeps local KV RAM tiny | **NVIDIA Open Model License**; `Nano-4B` & `30B-A3B` run locally on 16–32GB Apple Silicon (`Ollama`/`llama.cpp`); `Super`/`Ultra` via OpenRouter/cloud |

**Key Tool-Calling Reliability Caveat:** Even top open-weight models exhibit higher schema drift under complex nested JSON tools or parallel tool calls than closed frontier models unless backed by **constrained decoding** (XGrammar / GBNF) or a minimal `bash` tool (*Freehand*). Consequently, Glade's **Built-in Harness** should keep the default tool surface minimal (`bash` + scoped MCP) and validate any structured **Artifact** payloads deterministically outside the LLM.

### 2.3 Serverless Inference Providers, ZDR, and Prompt Caching Dynamics

**Primary Sources:**
- OpenRouter ZDR: [openrouter.ai/docs/features/zero-data-retention](https://openrouter.ai/docs/features/zero-data-retention)
- OpenRouter Provider Routing: [openrouter.ai/docs/features/provider-routing](https://openrouter.ai/docs/features/provider-routing)
- OpenRouter Usage Accounting: [openrouter.ai/docs/guides/best-practices/usage-accounting](https://openrouter.ai/docs/guides/best-practices/usage-accounting)

1. **OpenRouter (Primary Cloud Aggregator):**
   - **Zero Data Retention (`provider.zdr: true`):** Restricts routing strictly to endpoints verified not to persist prompts/completions at rest. Crucial distinction: OpenRouter treats **transient in-memory KV prompt caching** as **compatible with ZDR**, whereas account-level ZDR disables OpenRouter's full-payload *Response Caching*.
   - **First-Hop ZDR Trust Boundary Caveat:** Real-world canary audits showed that ZDR guarantees bind the *first-hop* provider unless sub-processors/resellers are audited. Glade should combine `provider.zdr: true` with explicit `provider.only` / `provider.ignore` allowlists for regulated/sensitive **Workflows**, or pin to local inference.
   - **Provider Sticky Routing (60-Minute Cache Window):** When prompt caching activates (or when `session_id` / `x-session-id` / `prompt_cache_key` is supplied), OpenRouter pins subsequent requests for the same model to the same warm provider endpoint for up to **60 minutes** (unless overridden by `provider.order`). Glade should pass `Phase`/`Run` cache keys consistently to preserve 90%+ cache-hit economics.
   - **Schema & Cost Guarantees:** `require_parameters: true` guarantees routing only to hosts supporting strict `json_schema`; responses emit exact USD `cost`, `cached_tokens`, `cache_write_tokens`, and `reasoning_tokens`.

2. **Direct Serverless Hosts (`Fireworks`, `Together`, `DeepInfra`, `Cerebras`, `DeepSeek Direct`):**
   - **Fireworks AI:** Serverless automatic prompt caching (50% cache-read discount) keyed via `user` or `x-session-affinity` header; strong western data-residency ZDR posture and fast speculative decoding.
   - **Together AI & DeepInfra:** Broad open-weight catalogs, competitive flat/discounted cache pricing, and strong uptime/enterprise compliance options.
   - **Cerebras:** Wafer-scale inference delivering extreme tokens/sec—ideal when `stage_router` runs an `efficient` or `llm_classifier` tier on latency-critical interactive **Phases**, with enterprise ZDR options.
   - **Direct DeepSeek API:** Unbeatable raw cost via automatic prefix caching + 50% off-peak schedule (up to **50x discount** on cache hits for `DeepSeek-V4.1-Flash`), **but** subject to non-Western data residency/retention terms—unsuitable for privacy-sensitive repos without explicit user opt-in.

### 2.4 Self-Hosted Runtimes (`SGLang`, `vLLM`, `Ollama`, `llama.cpp`)

| Runtime | KV / Prefix Caching Architecture | Constrained Tool / JSON Decoding | Best Role in Glade |
|---|---|---|---|
| **`SGLang`** | **RadixAttention** (LRU radix tree sharing KV prefixes across branched agent turns; cuts TTFT 20–40% on >60% prefix overlap) | **XGrammar** / `llguidance` logit masking | **Best self-hosted GPU engine for Glade** if a user runs a dedicated cloud GPU or workstation server for multi-turn agent loops. |
| **`vLLM`** | **PagedAttention** + **Automatic Prefix Caching** (block-hashed KV reuse) | **XGrammar** / Outlines / `llguidance` | Best for high-concurrency multi-tenant production serving and wide hardware support (NVIDIA, AMD, Intel, TPU). |
| **`llama.cpp`** | Slot-based prompt caching + continuous batching | **GBNF** grammars & native JSON schema mode | **Best local zero-daemon/C++ engine** for Apple Silicon (Metal), Linux CPU, and aggressive GGUF quantization (`Nemotron-3`, `Qwen4-35B-A3B`). |
| **`Ollama`** | Inherits `llama.cpp` slot caching (plus MLX backend on macOS); watch short default idle cache timeouts | JSON schema / tool-call templates | **Best zero-friction local BYOK developer experience** paired with OpenShell `inference.local` or Glade's **Inference Gateway**. |

---

## 3. Agent & Tool Protocol Interoperability (`ACP` vs. `MCP` vs. `A2A`)

These three protocols are **complementary, not competing**, because they govern orthogonal boundaries:

| Protocol | Boundary Governed | Transport & Wire Format | Auth & Permission Model | Discovery & State Lifecycle | TypeScript & Rust SDK Maturity |
|---|---|---|---|---|---|
| **MCP** ([`modelcontextprotocol.io`](https://modelcontextprotocol.io/specification)) | **Executor ↔ Tools / Data / Control Plane** | `stdio` (local) or **Streamable HTTP** (`2025-03-26`–`2026-07-28`: single `/mcp` `POST`/`GET` SSE endpoint) | **OAuth 2.1** (RFC 9728 Protected Resource Metadata, RFC 8414, PKCE `S256`, RFC 7591 DCR, RFC 8707 Resource Indicators, `401 WWW-Authenticate`); tool annotations & Elicitation | Progressive Tool Search / deferred schemas; `notifications/tools/list_changed`; **Tasks extension** (`working`, `input_required`, `completed`, `failed`) | **High (Tier-1)**: TS [`@modelcontextprotocol/sdk`](https://github.com/modelcontextprotocol/typescript-sdk) (v2 stateless core); Rust [`rmcp`](https://github.com/modelcontextprotocol/rust-sdk) (Streamable HTTP + `OAuthState` state machine) |
| **ACP** ([`agentclientprotocol.com`](https://agentclientprotocol.com)) | **Control Plane / IDE ↔ Coding Harness** | JSON-RPC 2.0 over newline-delimited `stdio`, or HTTP+SSE / WebSockets | Host-mediated **`session/request_permission`** callback (`Agent → Client`); capability negotiation (`fs.readTextFile`, `terminal`); local binary auth inherited from harness | `initialize` → `session/new` (`cwd`, `mcpServers`) → `session/load` → `session/prompt` → `session/update`; central **ACP Registry** | **High & Rapidly Maturing**: TS [`@agentclientprotocol/sdk`](https://github.com/agentclientprotocol/typescript-sdk) (`v1`, `/unstable`, `/experimental/v2`); Rust [`agent-client-protocol`](https://github.com/agentclientprotocol/rust-sdk) (`-http`, `-rmcp`, `-conductor`) |
| **A2A** ([`a2a-protocol.org`](https://a2a-protocol.org/)) | **Agent ↔ Peer External Agent** (black-box federation) | Canonical `a2a.proto` (v1.0) mapped to **JSON-RPC 2.0**, **HTTP+JSON REST**, and **gRPC** + SSE streaming | OpenAPI-style **`securitySchemes`** in `AgentCard`, optional signed cards, extended cards, `AUTH_REQUIRED` task state | Discovery via `/.well-known/agent-card.json` (`AgentCard`); `SendMessage` / `SubscribeToTask`; explicit task states (`SUBMITTED`..`COMPLETED`) | **High (Linux Foundation AAIF)**: TS [`@a2a-js/sdk`](https://github.com/a2aproject/a2a-js) (v1.0 + v0.3 compat + DB storage); Rust [`a2a-rs`](https://github.com/a2aproject/a2a-rs) (`axum` REST/JSON-RPC, `tonic` gRPC, `a2acli`) |

### 3.1 ACP (`agentclientprotocol.com`) — Coding Harness Interop

Co-developed by Zed and JetBrains with a shared [ACP Registry](https://github.com/agentclientprotocol/registry), ACP acts as the "LSP for coding agents":
- **Core Methods:** `initialize` (version & capability negotiation), `session/new` (passes `cwd` and **Phase**-scoped `mcpServers`), `session/load` (history replay), `session/prompt`, `session/update` (text, thoughts, tool states, plan updates), `session/request_permission` (agent pauses to ask the host **Control Plane** before executing risky mutations), `fs/read_text_file`, and `terminal/*` (`terminal/create`, etc.).
- **SDK Maturity:** Both official SDKs are production-viable—Rust's `agent-client-protocol` workspace even ships `agent-client-protocol-rmcp` (bridging ACP directly to MCP `rmcp`) and `agent-client-protocol-conductor` (proxy chains).
- **Why Glade Needs Both Native Adapters and ACP:** As established in `control-planes-and-adapters.md`, ACP targets interactive IDE sessions and does **not** universally standardize strict JSON Schema output (`--json-schema`), hard USD spend caps (`--max-budget-usd`), or harness-specific isolation flags (`--safe-mode`, `--restricted`, OS sandbox profiles). Glade should therefore implement **native Subscription Harness Adapters** for tier-1 harnesses (Claude Code, Codex, Antigravity) and **one generic ACP Adapter** (`agent-client-protocol` / `@agentclientprotocol/sdk`) to unlock the entire ACP Registry (OpenCode, Gemini CLI, Goose, Cline, etc.).

### 3.2 MCP (`modelcontextprotocol.io`) — Tool, Data, & Control-Plane Bridge

Modern MCP (late-2025 `2025-11-25` through `2026-07-28` revisions) directly solves three core Glade **Control Plane** requirements:
1. **Cloud-Ready Remote Transport & Auth:** **Streamable HTTP** collapses dual-connection SSE into a single `/mcp` `POST`/`GET` endpoint, while **OAuth 2.1** (`RFC 9728` + `PKCE` + `RFC 8707` Resource Indicators) cleanly governs remote SaaS/cloud **Runners** without leaking static API keys. Rust's `rmcp` provides `OAuthState` out of the box.
2. **Progressive Tool Discovery (Protecting Minimal Context):** Loading dozens of MCP schemas up front destroys *Freehand* token efficiency and KV prefix caches. Glade's **Built-in Harness** should implement **deferred MCP loading / Tool Search** (exposing a lightweight tool-index search entry point and loading full schemas only on demand) and honor `notifications/tools/list_changed` when **Phase** capabilities shift.
3. **Long-Running Async Operations (`Tasks` Extension) & Uniform Artifact Bridge:** The MCP `Tasks` extension (`working`, `input_required`, `completed`, `failed`, `tasks/get`) prevents HTTP timeouts on slow builds/evals and maps naturally onto Glade **Gates**. Furthermore, exposing a tiny Control-Plane-hosted MCP server (`emit_artifact`, `propose_gate_decision`) gives *every* **Executor** (including ACP agents lacking `--json-schema`) a uniform way to emit schema-validated **Artifacts**.

### 3.3 A2A (`a2a-protocol.org`) — Post-v0.1 Federation Extension Seam

Hosted by the Linux Foundation's Agentic AI Foundation (`github.com/a2aproject`), A2A v1.0 standardizes **black-box agent-to-agent delegation** where peers must *not* share prompts, **Memory**, or internal tools:
- **Discovery & Lifecycle:** Servers publish an `AgentCard` at `/.well-known/agent-card.json` advertising `supportedInterfaces` (`JSONRPC`, `HTTP+JSON`, `GRPC`), `skills`, and `securitySchemes`. Clients call `SendMessage` or `SendStreamingMessage`, monitor progress via `SubscribeToTask`, and handle `INPUT_REQUIRED` / `AUTH_REQUIRED` interruptions.
- **Why Defer A2A from v0.1 Core:** Inside a single Glade **Control Plane**, multi-step coordination is governed by declarative **Workflows**, bounded **Phases**, shared versioned **Artifacts**, and deterministic **Gates**—all sharing local **Run State** and **Memory**. Using A2A internally between **Phases** would introduce redundant HTTP/gRPC serialization, lose shared **Artifact**/**Gate** determinism, and bloat v0.1 scope.
- **How to Keep the Seam Clean for Post-v0.1:**
  - **Outbound (Glade → External A2A Agent):** Model an external A2A peer as a pluggable **Executor** (`A2aExecutor` wrapping `a2a-rs` or `@a2a-js/sdk`), mapping A2A `INPUT_REQUIRED`/`AUTH_REQUIRED` states directly to Glade **Gates**.
  - **Inbound (External A2A Client → Glade Agent):** Expose a thin A2A **Channel** adapter in front of Glade's **Event Inbox** and **Outbox**, publishing an `AgentCard` for opted-in **Agents**.

---

## 4. Concrete Recommendations & Cost Fit for Glade

### 4.1 Best-Tool-First Architectural Blueprint

1. **Inference Gateway (Switchyard `libsy` + OpenRouter ZDR + Local Tier):**
   - Build Glade's **Inference Gateway** around a provider-neutral OpenAI/Anthropic translator adopting Switchyard's **`routes.toml` + `stage_router` + `tool_semantics` (`observe`/`mutate`/`plan`)** model (directly embedding `libsy` if the gateway/data-plane is Rust, or wrapping its semantics + config format).
   - Add **Glade Workflow awareness**: let **Workflow Phases** declare an explicit routing profile (`efficient`, `capable`, `auto_escalate`, or `local_only` privacy pin) so Switchyard's turn-level heuristics reinforce deterministic **Phase** boundaries rather than fighting them.
   - Route cloud open-weight models through **OpenRouter** with `provider.zdr: true`, `require_parameters: true`, and stable `Run`/`Phase` `prompt_cache_key` / `session_id` headers (60-minute sticky prefix caching), while supporting direct BYOK (`Fireworks`, `DeepSeek`, `Anthropic`, `OpenAI`) and local `Ollama`/`llama.cpp` endpoints.
   - **Privacy Rule:** Never route privacy-pinned **Phases** to a cloud `llm_classifier` judge; use deterministic `stage_router` rules or a local classifier (`Ollama`/`llama.cpp`) instead.

2. **Built-in Harness (*Freehand*-Minimal + Removable Profile Overlays):**
   - Keep the **Built-in Harness** strictly *Freehand*-minimal (~200-word runtime description, `bash` inside the sandboxed **Runner**, agent-managed **Memory**, per-turn honest resource meter, and progressive Tool-Search MCP discovery).
   - Implement **Profile Overlays** as versioned, removable, model-family configs (e.g., extra tool-format scaffolding or patch helpers enabled for `Nemotron-3-Nano` / local quantized `Qwen`, disabled automatically for frontier models like `DeepSeek-V4-Pro`, `GLM-5.3`, Claude, or GPT-5).

3. **Protocol Stack (`MCP` Core + Native/`ACP` Executors + Deferred `A2A` Seam):**
   - **v0.1:** Native `rmcp` (Rust) or `@modelcontextprotocol/sdk` v2 (TS) with **Streamable HTTP + OAuth 2.1 + stdio + Tool Search**; native **Subscription Harness Adapters** for tier-1 CLIs + **one generic ACP Adapter** (`agent-client-protocol` / `@agentclientprotocol/sdk`) forwarding `session/request_permission` to **Gates**.
   - **Post-v0.1:** Add optional **A2A** **Channel** (inbound `AgentCard` + `SendMessage` → **Event Inbox**) and **A2aExecutor** (outbound delegation → `a2a-rs` / `@a2a-js/sdk`).

### 4.2 Infrastructure Cost Profile vs. $5–$30/Month Reference Tier

- **Fits $5–$30/month Cloud Tier Cleanly:**
  - Embedding Switchyard (`libsy`) inside Glade's **Control Plane** / **Inference Gateway**, running MCP servers over `stdio` / lightweight **Streamable HTTP**, and delegating open-weight inference to **BYOK / OpenRouter ZDR** incurs **$0 fixed GPU infrastructure cost** and negligible gateway RAM/CPU (<50–100 MB on a $5–$20/month VPS/Fly/Railway/microVM host).
  - Open-weight inference via OpenRouter / Fireworks / DeepSeek off-peak with sticky prefix caching keeps per-**Run** token spend dramatically lower than static frontier routing.
- **Explicit Budget-Expansion Flag (Self-Hosted GPU Serving):**
  - Self-hosting **`SGLang`** or **`vLLM`** for 30B–120B+ open-weight models (`Qwen4-35B-A3B`, `Nemotron-3-Super`, `DeepSeek-V4`) requires dedicated CUDA GPUs—exceeding the $5–$30/month cloud reference tier ($200–$2,000+/month for cloud GPUs). Treat `SGLang`/`vLLM` strictly as **optional user-supplied BYOK endpoints** (for users with existing workstations or enterprise GPUs), while targeting **Ollama / `llama.cpp`** for free local laptop inference and **OpenRouter ZDR** for always-on cloud Runs.

### 4.3 Sharp Architectural Questions for Downstream Grilling Tickets

1. **Embedding `libsy` Directly vs. Re-Implementing `stage_router`:** If Glade splits TypeScript (**Control Plane** / UI) and Rust (**Runner** / data plane), should the **Inference Gateway** live in the Rust binary embedding `NVIDIA-NeMo/Switchyard`'s `libsy` crate directly (gaining `routes.toml` + OpenAI/Anthropic translation out of the box), or stay thin in TypeScript delegating to an optional Switchyard sidecar?
2. **ZDR vs. Cost Trade-Off for Chinese Open-Weight Labs:** Direct DeepSeek API pricing with off-peak prefix caching ($0.003/M cache hits) is unmatched, whereas OpenRouter ZDR (`Fireworks`/`Together`/`DeepInfra`) enforces Western non-retention at higher token cost. Should Glade's default **Inference Gateway** policy enforce **`zdr: true` by default** and require an explicit per-**Agent** or per-**Workflow** opt-in to hit non-ZDR direct endpoints?
3. **ACP Permission Mapping to Deferred `Gates`:** ACP's `session/request_permission` blocks the active JSON-RPC turn waiting for a synchronous reply. When an ACP **Executor** triggers a high-risk permission request while the human is away, should Glade checkpoint/pause the **Run** as a durable **Gate** (suspending or timing out the ACP subprocess cleanly) or restrict ACP sessions to pre-approved least-privilege **Runner** boundaries?

---

## 5. References (Primary Sources)

- **NVIDIA NeMo Switchyard & Companion Routing Stack:**
  - [github.com/NVIDIA-NeMo/Switchyard](https://github.com/NVIDIA-NeMo/Switchyard)
  - [nvidia-nemo.github.io/Switchyard/](https://nvidia-nemo.github.io/Switchyard/)
  - [github.com/NVIDIA/NeMo-Relay](https://github.com/NVIDIA/NeMo-Relay)
  - [github.com/ai-openshell/openshell](https://github.com/ai-openshell/openshell)
  - [github.com/maximhq/bifrost](https://github.com/maximhq/bifrost)
  - [github.com/BerriAI/litellm](https://github.com/BerriAI/litellm)
  - [github.com/lm-sys/RouteLLM](https://github.com/lm-sys/RouteLLM)
  - [github.com/vllm-project/semantic-router](https://github.com/vllm-project/semantic-router)
- **Minimal Harness (*Freehand*) & Open-Weight Models / Inference:**
  - [*Freehand: The Bitter Lesson Comes to Agent Harnesses* (arXiv:2612.02442)](https://arxiv.org/abs/2612.02442)
  - [github.com/microsoft/FreeHand](https://github.com/microsoft/FreeHand) · [microsoft.github.io/FreeHand/](https://microsoft.github.io/FreeHand/)
  - [openrouter.ai/docs/features/zero-data-retention](https://openrouter.ai/docs/features/zero-data-retention)
  - [openrouter.ai/docs/features/provider-routing](https://openrouter.ai/docs/features/provider-routing)
  - [openrouter.ai/docs/guides/best-practices/usage-accounting](https://openrouter.ai/docs/guides/best-practices/usage-accounting)
  - [huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-4B](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-4B)
  - [huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-BF16)
  - [huggingface.co/nvidia/NVIDIA-Nemotron-3-Super-120B-A12B-NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Super-120B-A12B-NVFP4)
  - [huggingface.co/nvidia/NVIDIA-Nemotron-3-Ultra](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Ultra)
  - [huggingface.co/models](https://huggingface.co/models) (`deepseek-ai`, `Qwen`, `moonshotai`, `zai-org`, `meta-llama`)
- **Agent & Tool Protocols (ACP, MCP, A2A):**
  - [agentclientprotocol.com](https://agentclientprotocol.com) · [github.com/agentclientprotocol/agent-client-protocol](https://github.com/agentclientprotocol/agent-client-protocol)
  - [github.com/agentclientprotocol/rust-sdk](https://github.com/agentclientprotocol/rust-sdk) · [github.com/agentclientprotocol/typescript-sdk](https://github.com/agentclientprotocol/typescript-sdk) · [github.com/agentclientprotocol/registry](https://github.com/agentclientprotocol/registry)
  - [modelcontextprotocol.io/specification](https://modelcontextprotocol.io/specification)
  - [github.com/modelcontextprotocol/rust-sdk](https://github.com/modelcontextprotocol/rust-sdk) · [github.com/modelcontextprotocol/typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk)
  - [a2a-protocol.org](https://a2a-protocol.org/) · [github.com/a2aproject](https://github.com/a2aproject)
  - [github.com/a2aproject/a2a-rs](https://github.com/a2aproject/a2a-rs) · [a2aproject.github.io/a2a-rs/](https://a2aproject.github.io/a2a-rs/) · [github.com/a2aproject/a2a-js](https://github.com/a2aproject/a2a-js)
