# NVIDIA-Labs Open Computer Agent (NOCA): Security Patterns, Host Relay/Router Architecture, and Optional CUA Runner Fit

> **Wayfinder Research Ticket:** [#13](https://github.com/ZeleMate/glade/issues/13) (`ZeleMate/glade`)  
> **Primary Sources Audited:** [`NVIDIA/NOCA`](https://github.com/NVIDIA/NOCA) (`v0.0.2`, commit `0807956`, Apache-2.0), [NOCA Whitepaper (`arXiv:2612.29645`, Dec 2026)](https://arxiv.org/abs/2612.29645), [NOCA Documentation](https://docs.nvidia.com/noca/docs/overview) (`hosted_docs/` & `docs/`), and NVIDIA AI Security Blog (*Five Controls Help Keep Computer-Use Agents Within Scope*)  
> **Baseline Research Context:** Builds on [`docs/research/nvidia-agent-security-stack.md`](https://github.com/ZeleMate/glade/blob/research/nvidia-agent-security-stack/docs/research/nvidia-agent-security-stack.md) and [`docs/research/cloud-sandboxes-and-proxies.md`](https://github.com/ZeleMate/glade/blob/research/cloud-sandboxes-and-proxies/docs/research/cloud-sandboxes-and-proxies.md)  
> **Informs Grilling Tickets:** [#6](https://github.com/ZeleMate/glade/issues/6) (**Control Plane** / **Run State** / **Workflows**), [#7](https://github.com/ZeleMate/glade/issues/7) (**Executor** / **Built-in Harness** / Skills & MCP), [#8](https://github.com/ZeleMate/glade/issues/8) (**Inference Gateway** / Budgets), [#9](https://github.com/ZeleMate/glade/issues/9) (Cloud-First **Runners** / Security), and Auto Mode (**Action Review** / **Security State** [#14](https://github.com/ZeleMate/glade/issues/14))

---

## Executive Summary

**Bottom line: Do not adopt NOCA as a runtime dependency or harness in Glade v0.1.** Instead, **adapt NOCA's sharpest systems-security patterns** directly into Glade's **Control Plane**, **Inference Gateway**, **Gates**, and **Run State**, and treat NOCA's **standalone target controllers** (`computer_controller` and optionally `browser_controller` over HTTPS, *without* NOCA's OpenShell CLI or Lite wrapper) as a **post-v0.1 optional CUA Runner capability** when full desktop GUI automation is needed.

Four primary-source findings drive this verdict:

1. **Best-in-Class Systems Thesis ("Separate Proposal from Authority"):** NOCA's core design—models propose plans, actions, and completion assessments while deterministic code outside the model owns credentials, state transitions, checkpoints, and verification—maps cleanly onto Glade's **Control Plane** ("The Hospital") vs. **Built-in Harness** ("The Doctor") separation. Specifically, NOCA's **write-ahead intent commits + reconciliation over replay (`uncertain_call_id`)**, **monotonic limit tightening on resume**, **exact-call host-approved MCP relay**, **observation-bound OCC desktop actions (`state_id` / generation / epoch / live preflight)**, and **fail-closed SQLite audit writes** are directly adaptable to Glade.
2. **Real Security & Operational Gaps Verified in `v0.0.2` Source Code:**
   - **Sandbox-to-target blast-radius leak:** Every NOCA sandbox holds a single, all-scope controller bearer token for its linked target. As NOCA's own threat model admits (`arXiv:2612.29645` §6.1, §6.7–6.8), a compromised sandbox can bypass Native approvals and Lite route checks to invoke Desktop, Browser, and Terminal controllers directly—and because NOCA **does not restrict the target's outbound network**, OpenShell's egress allowlist (`P4`) is bypassed via the target's browser or shell.
   - **Credential storage & delivery gaps:** NOCA's OS-protected credential vault (`internal/credentials/store.go`) implements **Linux-only** backends (`secret-service` and `systemd-creds`); **macOS still stores several credential classes in owner-private plaintext files** (no macOS Keychain backend). While Linux secure delivery now injects the controller token into sandbox tmpfs via `docker exec` stdin (`auth_token_file`), non-Linux/legacy linking paths (`internal/sandboxcfg/base_host.go`) still write plaintext `auth_token` directly into `/app/config/config.toml`. Moreover, `hosted_docs/docs/quickstart/requirements.mdx` notes that current packages cannot complete managed controller deployment from a Linux protected VM store to a Linux target.
   - **OpenShell `v0.1.4` protected MCP relay blocker:** `docs/mcp-support.md` explicitly documents that OpenShell `v0.1.4`'s syscall broker reads workload memory to inspect pointer-bearing syscalls, which conflicts with the agent's `PR_SET_DUMPABLE=0` signing-key protection and causes Unix-socket `bind` to fail with `mcp_relay_listener_permission_denied`—making the protected MCP relay unusable on OpenShell `v0.1.4` today without a runtime compatibility fix.
   - **Missing safety & cost controls required by Glade:** NOCA has **no per-session taint tracking / Security State**, **no USD/token/wall-clock circuit breakers** (`max_model_requests` defaults to `None`/unlimited; only step/substep counts are capped), **no cross-session MCP tool-description rug-pull pinning** (only per-session `inputSchema` validation on host-relayed calls), and its optional NeMo Guardrails sidecar still uses **legacy Colang 1.0 (`nemoguardrails==0.24.1`)** checking only user text (rejecting multimodal requests with HTTP 400 and ignoring untrusted tool/web observations).
3. **Heavy Native Harness Conflicts with Standing Constraint #2:** NOCA's Native agent (`agent/`, Pydantic AI) enforces a heavyweight three-role **Planner / Executor / Assessor** state machine with rigid tool profiles (`computer_use`, `browser_use`, `terminal_use`). While strong on desktop benchmarks (90.8% OSWorld 1.0 partial / 88.1% full; 83.0% OSWorld 2.1 partial; 63.6% MyPCBench), this orchestration scaffolding directly conflicts with Glade's Freehand-minimal, unhobbled **Built-in Harness**—and on hybrid coding/DevOps benchmarks (WeaveBench), NOCA (42.1% pass rate) barely edged out Claude Code (41.2%) while losing on Web Dev (40.0% vs. 53.3%) and DevOps (41.7% vs. 50.0%).
4. **Heavy Desktop/VM Footprint Conflicts with Glade's Cloud-First `$5–$30/mo` Reference Tier:** NOCA assumes an operator host running `systemd --user`/`launchd` + Docker Unix socket + OpenShell `v0.1.4` dual-container gateway + Cosign `v3.1.3` + optional Guardrails Docker container, paired 1:1 with a **6 vCPU / 8 GB RAM / 40 GB disk** Ubuntu 24.04 Xfce/X11/noVNC Multipass VM (`internal/vm/manager.go:20-22`). That architecture cannot scale to zero and costs `$40–$80+/month` per always-on cloud pair (plus bare-metal KVM requirements for nested VMs), compared to `$8–$14/month` for Glade's Fly Sprites / Cloudflare Sandboxes baseline.

---

## 1. Out-of-Sandbox Credential & Tool Boundary (Host Router + Host MCP/SFTP Relay)

NOCA divides authority across three domains (`arXiv:2612.29645` §2, Figure 1 & Table 1):

```text
Host (CLI, OpenShell Gateway, Model Router, Host Relay/Broker)
  holds: model-provider keys, MCP OAuth/headers, target SSH logins, gateway mTLS/JWT keys
        │
        ├── HTTP (127.0.0.1:8090 ← host.openshell.internal:8090/v1, OpenShell L7 policy)
        ├── Managed OpenShell SSH channel (signed Unix-socket MCP & SFTP relay)
        ▼
OpenShell Sandbox (Native / Codex / Lite agent loop + SQLite task record)
  holds: target CA cert + target controller bearer token (NO provider/MCP/SSH secrets)
        │
        ├── Direct HTTPS (TCP 8000 Computer, 8001 Browser, 8002 Terminal)
        ▼
Target Machine / VM (3 FastAPI HTTPS controllers in interactive user session)
  holds: controller TLS private keys, SHA-256 token verifiers, target account permissions
```

### 1.1 Go Host Model Router (`internal/router/`)

- **Loopback-only binding & sandbox indirection:** The Go HTTP proxy binds strictly to `127.0.0.1:8090` (wildcard `:8090` and LAN addresses fail config validation in `internal/router/config.go`). Sandboxes call `http://host.openshell.internal:8090/v1`, governed by an OpenShell `noca_router` policy pinning originating binary + host + port + HTTP method/path. Inside the sandbox, the agent uses `api_key = "not-needed"` (`agent/src/noca_agent/executor.py:368`).
- **Alias-based routing & zero header passthrough:** `proxy.go` resolves the model alias from `X-Model-Id` (falling back to JSON body `model`), maps it via `~/.noca/router.yaml` to `(provider, upstream_model, capability, timeout)`, translates OpenAI Chat Completions / Responses API / Anthropic Messages + SSE streams (`translator_openai.go`, `translator_anthropic.go`), and builds a **fresh upstream `http.Request`** (`newInferenceUpstreamRequest`, `proxy.go:343-353`). Caller-supplied `Authorization` headers are never forwarded; only the host-resolved provider key (`Authorization: Bearer <key>` or `x-api-key`) is injected.
- **Built-in zero-cost probe & resilient credential reload:** Model alias `noca/_probe` returns a synthetic `pong` locally without calling any upstream provider (`proxy.go:25, 200-217`), cleanly separating sandbox→host connectivity checks from upstream outages. `ReloadConfig` (`proxy.go:65-86`) swaps configs atomically and **retains the last verified credential snapshot** if a host vault reload fails, reporting `credential_reload_pending: true` on `/health`.
- **Optional NeMo Guardrails input preflight (`internal/router/guardrails.go`, Whitepaper §5.3 & Appendix E):**
  - Runs as a separate Python 3.12 Docker container on `127.0.0.1:8000` pinned to **`nemoguardrails[server]==0.24.1`** with **`colang_version: "1.0"`** `self check input`.
  - **Conflict with baseline research:** As documented in [`nvidia-agent-security-stack.md`](https://github.com/ZeleMate/glade/blob/research/nvidia-agent-security-stack/docs/research/nvidia-agent-security-stack.md), NeMo Guardrails `v0.25.0` deprecated `LLMRails` and Colang 1.0/2.x in favor of `IORails` + `hooks_server`.
  - **Severe scope limits:** Fails closed (HTTP 403 on block, HTTP 503 on error/modification/outage), **but** checks *only* user text on `/v1/chat/completions` and `/v1/responses`. It rejects non-text user content (including screenshots) with **HTTP 400**, skips tool continuations with no user message, and **never inspects model outputs, tool arguments, tool results, web pages, or desktop observations**—providing zero defense against indirect prompt injection.

### 1.2 Host MCP & SFTP Relay (`internal/relay/`, `internal/mcphost/`, `internal/vmtransfer/`)

- **Execution placement (`--execution-host auto|host|agent`):** `auto` routes OAuth, `--header-env`/`--env-var`, loopback URLs, credential references (`ncu1:...`), and literal authorization headers through the **host** relay (`docs/mcp-support.md`). Public remote HTTP and public stdio servers run directly in the sandbox; `--execution-host agent` runs in the sandbox using independently provisioned sandbox credentials (breaking property `P1`).
- **Cryptographic & kernel-bound relay protocol:**
  - Inside the sandbox, the agent runs in Python isolated mode (`-I`) with `PR_SET_DUMPABLE=0`, core dumps disabled, and an in-memory signing key never passed to subprocesses.
  - Requests traverse an owner-only Unix socket inside the sandbox over a host-initiated OpenShell SSH channel to the Go host broker.
  - The host verifies kernel peer `PID`/`UID`, request signature, single-use nonce, authorization scope, and generation before dispatching via the Go MCP SDK with host-held OAuth/header credentials.
  - Every relayed tool call requires a **host-recorded approval** bound to `(sandbox_instance, task_id, server_registration_fingerprint, compiled_inputSchema, negotiated_protocol_metadata, exact_arguments)`. Approvals expire after 4 hours; atomic claim ensures at-most-once dispatch; ambiguous dispatch is recorded as `unknown` and never auto-retried; stopping a task revokes its scope.
  - The SFTP transfer broker enforces path confinement (task subdirectory under SSH home), rejects symlinks, hard-linked sandbox uploads, and special files, caps transfers at 1 GiB / 10,000 entries, streams in 256 KiB chunks, verifies SHA-256 digests, and requires explicit overwrite approval even under `--approve-tools`.
- **Critical operational blocker on OpenShell `v0.1.4`:** As explicitly documented in `docs/mcp-support.md` (*Protected runtime compatibility*), OpenShell `v0.1.4`'s syscall broker reads workload memory to inspect pointer-bearing syscalls, which `PR_SET_DUMPABLE=0` blocks—causing Unix-socket `bind` to fail with `PermissionError` (`mcp_relay_listener_permission_denied`). Consequently, **the protected MCP relay cannot run on the pinned OpenShell `v0.1.4` runtime today** without an upstream compatibility fix.

### 1.3 Verified Credential Storage & Blast-Radius Gaps

| Area | NOCA `v0.0.2` Implementation (Verified in Source) | Residual Gap / Implication for Glade |
| :--- | :--- | :--- |
| **Host Credential Store** | `internal/credentials/store.go` supports **only** Linux `secret-service` and `systemd` (`systemd-creds --user`), using opaque versioned references (`ncu1:<ns>:<family>:<hash>:<gen>`) and atomic staging/migration journals. `Enabled(root)` defaults to `true` on Linux only. | **macOS has no Keychain backend**; Whitepaper Appendix C confirms *"several credential classes are stored in owner-private files by default"* (`0600`). Windows uses DPAPI only for MCP OAuth/relay keys. Glade should support OS-native vaults uniformly (macOS Keychain, Linux Secret Service / `systemd-creds`, cloud KMS/Secrets Manager). |
| **Linux Managed Deployment Catch** | `docs/credential-storage.md` defines `credential-contract.json` v1, SHA-256 token verifiers, and `systemd` `LoadCredentialEncrypted` for Linux targets. | `hosted_docs/docs/quickstart/requirements.mdx` notes: *"With the current packages, a Linux operator's protected VM store cannot complete managed controller deployment to a Linux target."* |
| **Sandbox Controller Token Delivery** | On Linux secure linking (`internal/sandboxcfg/token_delivery.go`), the Go CLI pipes the bearer token over `docker exec --interactive` stdin into a sandbox tmpfs file (`auth_token_file`, confirmed via `NOCA_TOKEN_PLACED`). | On non-Linux / legacy linking paths (`internal/sandboxcfg/base_host.go:77`), `auth_token = "<plaintext>"` is still rewritten directly into `/app/config/config.toml` on disk. |
| **Sandbox vs. Target Blast Radius** | Sandbox receives a **single bearer token** valid for all three controllers (`:8000`, `:8001`, `:8002`). Computer controller supports per-token scopes internally, but deployments issue tokens with all scopes; Browser and Terminal tokens grant unpartitioned service-wide access (`arXiv:2612.29645` §6.8). | **A compromised sandbox bypasses Native approvals and Lite route checks completely** by calling target controllers directly with the target user's full account privileges. Furthermore, **NOCA does not restrict target outbound egress**, so OpenShell's sandbox network allowlist (`P4`) is trivially bypassed via the target's browser or shell. |

---

## 2. Deterministic "Code Outside the Model" Safety Mechanics

NOCA's highest-value engineering contributions sit in its deterministic state machines (`agent/src/noca_agent/` and `controllers/computer_controller/`).

### 2.1 Observation-Bound Actions & Optimistic Concurrency Control (Computer Controller)

To close the GUI time-of-check-to-time-of-use (TOCTOU) race, `computer_controller` applies database-style optimistic concurrency control (`arXiv:2612.29645` §4.1, Figure 9):

- **Versioned roots:** Every discovered desktop/display/process/window root tracks a `resource_key`, native identity, **`root_generation`** (increments when a window or accessibility worker is replaced), and **`resource_epoch`** (increments on any controller-known possible mutation). Every captured observation carries a principal-bound **`state_id`** encoding those generations and epochs plus coordinate-transform metadata (`capture_px` vs. `desktop_px`).
- **Three deterministic pre-execution gates on `POST /actions` (1–20 ordered actions):**
  1. **Admission:** Checks bearer scope, principal ownership of `state_id`, root/worker generations, visual/semantic grounding, and held-key/mouse-button balance.
  2. **Lease grant:** Acquires combined read/write lease and **rechecks `resource_epoch`** to catch mutations caused by concurrent requests while queued.
  3. **Live preflight:** Immediately before native OS dispatch, checks live **focus, geometry, and occlusion** to catch external changes (a human or background app moving a window).
- **Successor & idempotency:** Dispatched batches halt on the first failed/uncertain action and capture one successor observation while still holding the lease. Clients may attach an **`idempotency_key`** bound to `(principal, route, canonical_request_body)`; matching retries join/replay the saved response while mismatched payloads return a conflict.
- **Limits:** Epochs and idempotency records live **in memory only** and vanish on controller restart. Browser (`:8001`) checks only whether an element index resolves (no page content digest/version), and Terminal (`:8002`) has no staleness check at all (`arXiv:2612.29645` Table 3 & §11).

### 2.2 Write-Ahead Intent Commits & Reconciliation Over Replay (`orchestrator.py`, `store.py`)

- **Write-ahead batch checkpoints:** Before dispatching any step batch, the orchestrator commits the `in_flight` step IDs to SQLite WAL (`tasks.sqlite3`) using optimistic concurrency (runner ownership token + state `revision`). Model and controller calls always execute **outside** database transactions (`arXiv:2612.29645` §3.5, Figure 5).
- **No blind replay of mutating actions (`uncertain_call_id`):**
  - Read-only tool failures (screenshots, accessibility reads, known read-only shell/file commands—explicitly *excluding* local `task_command`) retry up to `tool_retries` (default 3).
  - Possibly mutating or unknown calls with ambiguous outcomes (network timeout, runner crash mid-dispatch, cancelled async terminal op) **never auto-replay**. The step terminates with **`uncertain_call_id`** recorded in `Run State`.
  - On `resume`, `_target_state()` (`orchestrator.py:203-233`) hashes target fingerprints (desktop `service_instance_id`/`root_generation`/`resource_epoch`/geometry/focus; browser session/URL/title/elements; terminal CWD). If an action was uncertain or the target drifted, **pre-approval (`--approve-tools`) is revoked** (`require_reapproval = True`), and attended runs pause to ask the operator what took effect while unattended runs replan to inspect target state (capped at 3 recoveries).

### 2.3 Exact-Call Approvals & Strict Resume Semantics (`orchestrator.py:157-270`)

- **Exact-call binding:** Pending approvals bind to an open `request_id`, active plan, tool name, and exact arguments (including `state_id` for desktop calls). Duplicate or stale responses are rejected; a response cannot authorize a modified argument set.
- **Immutable config fingerprint on resume:** `_configuration()` (`orchestrator.py:157-182`) computes a SHA-256 digest over all execution settings *except* `state_dir`, `limits`, and credentials (while including models, token settings, services, parser, skills, MCP servers, `execution_context`, and coordinate scale). Resuming under any altered config raises `StoreError("configuration_changed")`.
- **Monotonic limit tightening only (`orchestrator.py:265-268`):**
  ```python
  self.request_limit = min((n for n in (self.request_limit, checkpoint["request_limit"])
                            if n is not None), default=None)
  self.step_limit = min(self.step_limit, checkpoint["step_limit"])
  self.substep_limit = min(self.substep_limit, checkpoint.get("substep_limit", self.substep_limit))
  ```
  Raising a limit on resume is silently ignored (prior stricter cap stays in force); lowering a limit—or adding a `max_model_requests` cap to a previously uncapped task—takes effect immediately against cumulative prior usage.

### 2.4 Evidence-Gated Completion (`orchestrator.py:48`, Whitepaper §3.4)

- A task transitions to `succeeded` **only** when: (1) all required steps in the active plan completed, (2) zero steps have `uncertain_call_id` or open requests, and (3) the Assessor outputs a typed `Assessment` listing every requirement exactly once where every `satisfied` requirement cites at least one `(step_id, observation_id)` from `eligible_evidence`.
- **Eligibility rules:** An observation is eligible only if it comes from a completed, settled step in the active plan whose artifacts still exist on disk. Meta-calls (`search_tools`, skill reads, `step_details` rereads of history) are **ineligible** as completion evidence. Up to 2 citation corrections per plan are permitted before pausing (`assessment_evidence_invalid`) or failing (unattended).
- **Honest limitation (Whitepaper §3.4, §9.3, §11):** The orchestrator checks *structural eligibility and provenance*, **not semantic relevance**. An assessor can cite an irrelevant eligible observation and pass—which actually occurred in NOCA's own OSWorld 1.0 and WebArena-Verified failure analyses (plus 12 WeaveBench tasks scored 0 for fabricated/mismatched deliverables). Evidence gating therefore complements—but cannot replace—deterministic verifiers (tests/linters/evals) or independent **Action Review**.

### 2.5 Audit Trace, Redaction & Explicit Security Gaps

- **What NOCA does well (`audit.py`, `store.py`):**
  - Append-only sequenced SQLite WAL event ledger (`events` table) independent of external telemetry services.
  - **Fail-closed audit writes:** If SQLite event persistence fails (`StoreError("storage_error")`), the run aborts rather than continuing unaudited (`agent/docs/guides/budgets-and-audit.md`).
  - `redact()` (`audit.py:80-124`) scrubs `SecretStr`, sensitive key names (`api_key`, `auth_token`, `password`, `authorization`, `signature`, `encrypted_content`, `cookie`, `*_token`), configured secret strings, `Bearer ...` tokens, URL credentials/query parameters, and `data:image/...` payloads. (Note: Lite mode's `lite.sqlite3` redacts by key name/pattern and truncates at 4,000 chars, but explicitly **does not** scrub configured secret values.)
- **Critical capabilities NOCA explicitly does NOT cover:**

| Gap Area | NOCA `v0.0.2` Status | Why Glade Needs It |
| :--- | :--- | :--- |
| **Per-Session Taint Tracking / Security State** | **Absent.** No provenance tracking of untrusted reads (web/files/tool outputs) vs. sensitive reads or cross-**Run** taint. Whitepaper §10.4 notes CaMeL/OSGuard sit in a separate layer NOCA does not implement. | Core to Glade's **Security State** and **Action Review** (**Auto Mode** [#14](https://github.com/ZeleMate/glade/issues/14), [#21](https://github.com/ZeleMate/glade/issues/21)) to catch confused-deputy exfiltration across turns and **Runs**. |
| **Token, USD & Wall-Clock Circuit Breakers** | **Absent.** `config.py:207-213` caps only `max_steps` (400), `max_substeps` (400), `max_model_requests` (**default `None`/unlimited**), and per-HTTP-call `request_timeout_seconds` (60 s). Zero token budget, zero USD spend cap, zero task wall-clock cap, zero ping-pong loop detector. | Mandatory for Glade's always-on **Control Plane** & **Inference Gateway** ([#8](https://github.com/ZeleMate/glade/issues/8)) on a `$5–$30/mo` budget tier (pre-flight reservations, `actual_billed_usd` / BYOS `shadow_equivalent_usd`, runaway-loop breakers). |
| **Cross-Session MCP Tool-Description Pinning** | **Partial only.** Host MCP relay caches and validates `inputSchema` from `tools/list` (`internal/mcphost/authorization.go:126-155`) and binds per-call approvals to the tool schema + server registration fingerprint. It does **not** pin tool `description` hashes across sessions against rug-pull prompt injections, nor does it pin schemas/descriptions for sandbox-executed (`--execution-host agent`) MCP servers. | Needed in Glade's progressive MCP loader ([#7](https://github.com/ZeleMate/glade/issues/7), [#9](https://github.com/ZeleMate/glade/issues/9)) to defeat MCP tool-poisoning / rug-pull attacks (`OWASP ASI02`/`ASI04`). |
| **Target-Side Egress & Multi-Interface Scope** | **Absent.** OpenShell restricts sandbox egress only; the target machine's network is unrestricted and one bearer token unlocks Desktop + Browser + Terminal (`arXiv:2612.29645` Table 9). | Glade's **Runners** must enforce egress allowlists and credential brokering **at the execution boundary where side effects actually happen**, not only around an outer controller client. |

---

## 3. Standalone Target Controllers & Lite Mode as an Optional CUA Capability

### 3.1 Three Independent FastAPI HTTPS Controllers (`controllers/`)

A standout design choice in `NVIDIA/NOCA` is that the three target controllers are **completely decoupled from NOCA's CLI, Python agent, and OpenShell** (`controllers/README.md`):

| Controller | Default Port | Capabilities & Dependencies | Glade Relevance |
| :--- | :--- | :--- | :--- |
| **Computer** (`computer_controller`) | `HTTPS :8000` | Window discovery, screenshots, native accessibility trees (`X11` + `AT-SPI` on Linux; `Aqua` on macOS arm64; `Win32`/`UI Automation` on Windows amd64), state-bound OCC input (`state_id`, generation, epoch, preflight, `idempotency_key`), per-token scopes. Apache-2.0 standalone binary/Python service. | **High (Post-v0.1 CUA Runner):** Strongest open-source, state-versioned GUI control daemon available. Directly usable over authenticated HTTPS if Glade adds an optional desktop CUA **Runner** later. |
| **Browser** (`browser_controller`) | `HTTPS :8001` | Chromium automation via `browser-use` (`0.11.11` Linux / `0.9.1` other) + CDP, indexed DOM interaction, tab tracking, clipboard, download watchdog; supports **headless** mode. | **Medium / Redundant in v0.1:** Useful reference, but Glade's **Built-in Harness** can drive Playwright/CDP directly inside a Fly Sprite / cloud **Runner** without running an extra FastAPI daemon or inheriting `browser-use` version pinning—and NOCA's browser controller lacks page-digest staleness checks anyway. |
| **Terminal** (`terminal_controller`) | `HTTPS :8002` | Single persistent Bash/PowerShell shell with completion markers, async `operation_id`, direct text file I/O. | **Skip:** Redundant with Glade's native **Runner** shell execution (`@fly/sprites` exec / local sandboxed shell). |

### 3.2 Evaluating Lite Mode (`noca task session / view / send`) vs. Direct Controller Integration

- **What Lite mode does (`agent/docs/guides/lite.md`):** Runs the full `ghcr.io/nvidia/noca` native container inside an OpenShell `v0.1.4` sandbox with no LLM. Each `noca task view` or `noca task send` spawns `openshell sandbox exec ... python3 -m noca_agent lite-*`, validates the path against a static route catalog (`lite-tools`), logs the request to `lite.sqlite3` before dispatch, and forwards HTTPS to the target controller.
- **Why Glade should skip Lite mode (and Native mode) while keeping standalone `computer_controller` on the post-v0.1 roadmap:**
  1. **Native mode conflicts with Standing Constraint #2:** NOCA's Planner / Executor / Assessor split, fixed 3-profile taxonomy, and heavy prompt scaffolding contradict Glade's Freehand-minimal, unhobbled **Built-in Harness** (and NOCA's own WeaveBench data shows Claude Code outperforming NOCA on Web Dev and DevOps with the exact same Opus 4.7 model).
  2. **Lite mode adds heavy operational drag for thin value:** Lite still requires Docker + OpenShell `v0.1.4` + Cosign + per-call `openshell sandbox exec` + Python startup latency, **yet strips away** Native approvals, crash reconciliation, evidence checks, and the host MCP relay (`arXiv:2612.29645` Table 8).
  3. **Cleaner Glade integration:** If Glade introduces an optional post-v0.1 **CUA Runner** (e.g., an on-demand Linux Xvfb/X11 microVM or a user's local macOS/Windows desktop **Runner**), Glade's **Control Plane** and **Built-in Harness** (or a **Profile Overlay** / Skill exposing `observe` + `act` tools) can call `computer_controller` **directly over mTLS/HTTPS** through Glade's own **Gate** / **Action Review** proxy—eliminating OpenShell, Lite's per-call process spawn overhead, and NOCA's all-scope token leak.

> **Bonus architectural validation from `3p_agents/codex/`:** NOCA successfully runs OpenAI Codex CLI inside the same OpenShell + Model Router + Target Controller substrate (`approval_policy=never`, `sandbox_mode=danger-full-access`, delegating isolation and credential hiding to the host layer). This empirically validates Glade's **Executor** abstraction—running both our **Built-in Harness** and **Subscription Harness Adapters** beneath a shared **Runner** + **Inference Gateway** security boundary.

---

## 4. Cloud-First, Budget & Operational Fit

Evaluating NOCA **best-tool-first**, then against Glade's **`$5–$30/month` cloud-first always-on reference tier** (see [`docs/research/cloud-sandboxes-and-proxies.md`](https://github.com/ZeleMate/glade/blob/research/cloud-sandboxes-and-proxies/docs/research/cloud-sandboxes-and-proxies.md)):

| Dimension | NOCA Managed Stack (`v0.0.2`) | Glade Cloud-First Target (Fly Sprites / Cloudflare Sandboxes) |
| :--- | :--- | :--- |
| **Host Requirements** | Linux (`systemd --user` + D-Bus) or macOS (`launchd gui/<uid>`) or WSL2+systemd; local **Unix-socket Docker Engine** (`TCP`/`SSH` rejected); pinned **OpenShell `v0.1.4`** gateway + dual containers per sandbox; **Cosign `v3.1.3`**; optional Guardrails Docker container. | Lightweight always-on **Control Plane** (e.g., Fly Machine / Cloudflare Worker+DO / small VPS) + API-driven remote **Runners** (`@fly/sprites`, Modal, Cloudflare) + outbound-only local BYOS **Runner** tunnel. |
| **Target Footprint** | Default Multipass target: **6 vCPUs, 8 GB RAM, 40 GB disk** (`internal/vm/manager.go:20-22`) running Ubuntu 24.04 + Xfce4 + TigerVNC/X11 + noVNC (`websockify`) + Chromium + 3 FastAPI controllers. | **Scale-to-zero Firecracker microVMs** (0 idle compute after ~30 s, 100–500 ms warm wake, 100 GB persistent ext4 + ~300 ms checkpoints); headless CLI/browser by default, zero X11/desktop overhead unless CUA is explicitly requested. |
| **Cloud Infrastructure Cost** | Always-on host + 1 desktop VM (6 vCPU / 8 GB RAM) + nested KVM requirement (`Multipass`/Firecracker lacks `/dev/kvm` on cheap VPS): **~$40–$80+/month** minimum (exceeds reference tier by 2–3× even for a single idle target). | **~$8–$14/month** total for always-on **Control Plane** + bursty **Runners** within the **$5–$30/month** tier. |
| **Operational Complexity** | High: pinned OpenShell `v0.1.4` manifest reconciliation, Docker daemon maintenance, base-VM cloning & credential rotation, X11/AT-SPI/noVNC liveness, plus currently broken OpenShell `v0.1.4` MCP relay (`PR_SET_DUMPABLE=0`). | Low: managed Firecracker microVM APIs for primary cloud **Runners**, with NOCA's best patterns implemented cleanly in Glade's own TypeScript/Rust **Control Plane** and **Inference Gateway**. |

**Verdict on budget:** Expanding the baseline cloud tier to `$40–$80+/month` to host NOCA's OpenShell + X11 desktop VM stack is **not warranted** for Glade v0.1's general-purpose always-on **Agents**. Keeping GUI desktop targets **opt-in / on-demand** (either a user's local machine via local **Runner** or an on-demand paid cloud desktop **Runner** post-v0.1) preserves both best-in-class security and the `$5–$30/month` baseline.

---

## 5. Adopt / Adapt / Skip Recommendation Matrix

| NOCA Component / Pattern | Verdict | Rationale & Exact Glade Integration Point |
| :--- | :--- | :--- |
| **Three-Domain Authority Separation** (Host / Sandbox / Target; "proposal vs. authority") | **Adapt** | Reinforces Glade's **Control Plane** ("The Hospital") vs. **Runner** vs. **Executor** split; close NOCA's target-token leak by keeping high-privilege credentials in **Control Plane** proxies/brokers rather than giving sandboxes all-scope target tokens (**#9**). |
| **Write-Ahead Intent Commits + Reconciliation Over Replay (`uncertain_call_id`)** | **Adapt** | Commit in-flight tool/step intent to **Run State** before dispatch; never execute model/tool calls inside DB transactions; mark ambiguous mutating calls `uncertain` and reconcile/ask via **Gate** (and revoke pre-approvals) instead of blindly replaying (**#6**). |
| **Strict Resume Semantics & Monotonic Limit Tightening** (`_configuration()` hash + `min(saved, current)`) | **Adapt** | Hash non-secret execution config into **Run State** so resumed **Runs** cannot silently drift models/tools/policies; permit only monotonic tightening of step/request/USD/token caps on resume (**#6**, **#8**). |
| **Evidence-Gated Completion** (eligible settled observation citations) | **Adapt** | Require **Workflow** **Phases** / **Gates** to cite settled **Artifacts** or verified tool observations (excluding skill/tool-search rereads). Pair with deterministic verification checks or **Action Review** because structural eligibility alone does not prove semantic relevance (**#6**). |
| **Fail-Closed Audit Ledger & Structured Secret Redaction** | **Adapt** | Abort a **Run** if audit ledger persistence fails; scrub `SecretStr`, sensitive keys, bearer tokens, URL userinfo/query params, and configured secrets in logs and **Artifacts** (**#6**, **#9**). |
| **Go Host Router Patterns** (`X-Model-Id` aliases, zero header passthrough, `noca/_probe`, atomic credential reload) | **Adapt** | Incorporate into Glade's **Inference Gateway** alongside **NeMo Switchyard** routing, adding the USD/token/wall-clock circuit breakers NOCA lacks (**#8**). |
| **Host-Mediated MCP Relay & Exact-Call Approval Binding** (atomic claim, `unknown` non-retry, schema/arg binding) | **Adapt** | Adapt the host-side OAuth/secret broker, exact-call **Gate** binding, and at-most-once atomic claim over Glade's **Control Plane** ↔ **Runner** channel (avoiding OpenShell `v0.1.4`'s `PR_SET_DUMPABLE=0` Unix-socket conflict), and add **cross-session MCP tool-description hash pinning** (**#7**, **#9**). |
| **Local BM25 Progressive MCP Tool Discovery + `SKILL.md` Verification Guidance** | **Adapt** | Strong match for Glade's cache-stable progressive Skills/MCP discovery in the **Built-in Harness** without bloating the initial tool schema prefix (**#7**). |
| **Signed Artifact Verification** (Cosign image digest + Ed25519 manifests) & **`systemd` `LoadCredentialEncrypted` / tmpfs delivery** | **Adapt** | Adopt signed-manifest verification for self-hosted **Runner** binaries/images and tmpfs/OS-vault secret delivery on Linux—fixing NOCA's macOS plaintext gap by adding native macOS Keychain support (**#9**). |
| **Standalone `computer_controller` (`:8000`) & OCC `state_id` / generation / epoch / live preflight contract** | **Adopt (Post-v0.1 Optional)** | Best-in-class Apache-2.0 cross-platform GUI controller (`Linux X11/AT-SPI`, `macOS Aqua`, `Windows UIA`) and state-versioning contract. Integrate directly over mTLS/HTTPS as an optional post-v0.1 **CUA Runner** capability—no OpenShell or Lite wrapper needed (**#7**, **#9**). |
| **NOCA Native Agent Loop** (Pydantic AI Planner / Executor / Assessor + rigid 3-profile scaffolding) | **Skip** | Conflicts directly with Standing Constraint #2 (Freehand-minimal, unhobbled **Built-in Harness**); unnecessary token/step overhead for coding, ops, and research workflows (**#7**). |
| **NOCA Lite Mode** (`noca task session/view/send` inside OpenShell) | **Skip** | Pays full OpenShell `v0.1.4` + Docker + per-call Python startup overhead while dropping Native approvals, reconciliation, and host relay. Calling standalone controllers directly from Glade's **Control Plane** / **Runner** is strictly cleaner (**#7**, **#9**). |
| **NOCA Managed OpenShell `v0.1.4` + Multipass X11 VM Orchestrator (`noca` Go CLI)** | **Skip** | Heavy desktop-VM footprint (6 vCPU / 8 GB RAM / 40 GB disk), non-scale-to-zero cloud economics (`$40–$80+/mo`), macOS plaintext vault gap, and OpenShell `v0.1.4` `PR_SET_DUMPABLE=0` relay incompatibility (**#9**). |
| **NOCA NeMo Guardrails Sidecar (`v0.24.1`, Colang 1.0)** | **Skip** | Built on deprecated Colang 1.0 (`v0.25.0+` moved to `IORails`), text-only (HTTP 400 on images), ignores untrusted tool/web observations. Glade's **Action Review** + **Security State** (**Auto Mode**) and deterministic checks supersede it (**#8**, **#14**). |
| **Standalone `terminal_controller` (`:8002`) & `browser_controller` (`:8001`)** | **Skip (v0.1)** | Redundant with native **Runner** shell and Playwright/CDP inside Fly Sprites / cloud **Runners**; `browser_controller` lacks page-state versioning anyway (**#7**, **#9**). |

---

## 6. Concrete Handoff to Open Grilling Tickets

- **Ticket [#6](https://github.com/ZeleMate/glade/issues/6) (Control Plane, Run State, Gates & Workflows):**
  - Specify **write-ahead intent commits** before every mutating tool/phase dispatch and an explicit `uncertain` reconciliation state (never auto-replaying ambiguous side effects; revoking **Auto Mode** / pre-approvals after crashes or target drift).
  - Require **config fingerprinting** + **monotonic limit tightening only** on **Run** resume, **fail-closed audit ledger writes**, and **evidence-gated Phase completion** (citing settled **Artifacts**/observations, paired with deterministic verifiers).
- **Ticket [#7](https://github.com/ZeleMate/glade/issues/7) (Executor Contract, Built-in Harness, Progressive Skills/MCP):**
  - Keep the **Built-in Harness** Freehand-minimal (rejecting NOCA's Planner/Executor/Assessor loop), but adopt **local BM25 deferred MCP discovery** (`search_tools` + concise `tool_usage`) and optional `SKILL.md` verification sections.
  - Reserve an optional post-v0.1 **CUA capability / Profile Overlay** that speaks directly to `computer_controller`'s `state_id`-versioned HTTP contract (without Lite mode or OpenShell).
- **Ticket [#8](https://github.com/ZeleMate/glade/issues/8) (Inference Gateway, Routing & Budget/Circuit-Breaker Engine):**
  - Adopt NOCA router's alias indirection (`X-Model-Id`), fresh-request auth injection, built-in zero-cost `/_probe`, and atomic credential-reload fallback—while building the **missing budget engine** (USD caps, token caps, pre-flight reservations, wall-clock timeouts, and runaway-loop breakers) and skipping NOCA's Colang 1.0 Guardrails sidecar.
- **Ticket [#9](https://github.com/ZeleMate/glade/issues/9) (Cloud-First Security, Sandboxes, Credential Proxy & Local Runners):**
  - Keep **Fly Sprites / Cloudflare Sandboxes** (and outbound-only local BYOS **Runners**) as Glade's cloud-first substrate instead of OpenShell `v0.1.4` + Multipass.
  - Close every verified NOCA security gap: (1) OS-native vault on **macOS Keychain** + Linux Secret Service/`systemd-creds` (zero plaintext fallback), (2) never issue unpartitioned, all-scope target bearer tokens into untrusted sandboxes, (3) enforce egress filtering **at the target/Runner execution boundary**, (4) add cross-session **MCP tool-description pinning**, and (5) integrate **Security State** + **Action Review** for indirect prompt injection.

---

## References

1. NVIDIA-Labs, *NVIDIA-Labs Open Computer Agent (NOCA): Secure, Scalable Computer Use*, `arXiv:2612.29645` (December 2026) — https://arxiv.org/abs/2612.29645 (`whitepaper/noca-whitepaper-preview.pdf` in `NVIDIA/NOCA`).
2. `NVIDIA/NOCA` Source Repository (`v0.0.2`, commit `0807956`, Apache-2.0) — https://github.com/NVIDIA/NOCA (audited: `docs/architecture.md`, `docs/credential-storage.md`, `docs/mcp-support.md`, `docs/controllers.md`, `hosted_docs/docs/quickstart/requirements.mdx`, `internal/router/proxy.go`, `internal/credentials/store.go`, `internal/sandboxcfg/base_host.go`, `internal/sandboxcfg/token_delivery.go`, `internal/mcphost/authorization.go`, `internal/vm/manager.go`, `agent/src/noca_agent/{orchestrator,config,audit,executor}.py`, `agent/docs/{architecture,guides/budgets-and-audit,guides/lite}.md`, `controllers/README.md`).
3. NVIDIA NOCA Documentation Portal — https://docs.nvidia.com/noca/docs/overview
4. Glade Baseline Research: [`docs/research/nvidia-agent-security-stack.md`](https://github.com/ZeleMate/glade/blob/research/nvidia-agent-security-stack/docs/research/nvidia-agent-security-stack.md) and [`docs/research/cloud-sandboxes-and-proxies.md`](https://github.com/ZeleMate/glade/blob/research/cloud-sandboxes-and-proxies/docs/research/cloud-sandboxes-and-proxies.md).
