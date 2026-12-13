# Always-On and Persistent Agent Runtimes: Two-Speed Memory, Dreaming, and Durable Execution

> **Wayfinder Research Ticket:** #2 (`ZeleMate/glade`)
> **Scope:** Primary-source synthesis of always-on agent runtime architecture (Anthropic), persistent goal-oriented agents, Two-Speed Memory + Dreaming, Heartbeats, and quiet-by-default multiplayer Channels (LangChain), paired with a best-tool-first evaluation of durable sleep/wake execution engines against Glade's \$5–\$30/month cloud infrastructure reference tier.

---

## Executive Summary

Production always-on **Agents** do not burn tokens continuously in an endless chat loop. Across both Anthropic's [*Building always-on agents*](https://claude.com/resources/articles/building-always-on-agents) and LangChain's [*Building Persistent Agents*](https://www.langchain.com/blog/building-persistent-agents), the architectural consensus is clear: **"always-on" is a user experience delivered by a sleeping runtime.** An **Agent** spends most of its lifecycle suspended at zero token cost, waking only for short, discrete **Runs** triggered by external events, **Timers**, or human **Gate** resolutions, persisting **Run State** and **Memory**, and returning to sleep.

To achieve this reliably without degrading context quality or flooding human collaborators, Glade's **Control Plane** ("The Hospital") must stay cleanly decoupled from its **Executors** ("The Doctor"—either our **Built-in Harness** or **Subscription Harness Adapters**). Specifically:

1. **Five Outer Primitives:** Glade's **Control Plane** should standardize on Anthropic's five always-on primitives—a sequentially drained **Event Inbox**, self-scheduled and recurring **Timers**, cross-**Run** **Memory**, deterministic **Gates** (pairing a credential-injecting proxy outside the **Runner** with deferred tool calls that park **Run State** at zero tokens), and a paced, quiet-by-default **Outbox**.
2. **Two-Speed Memory & Dreaming:** Live **Runs** should write cheaply to an append-only capture scratchpad (`buffer.md`) rather than refactoring long-term **Memory** inline. A scheduled, silent **Dreaming** **Run** in an isolated context window then consolidates facts, resolves user corrections, prunes stale entries, and updates scoped **Memory** (`user`, `agent`, `organization`) without blocking live **Channels**.
3. **Quiet-by-Default Multiplayer Channels:** **Agents** operating across Slack, webhooks, CLI, and Web UIs must enforce per-sender authorization and credential isolation in shared threads, route urgent user steering ahead of queued triggers, and suppress intermediate noise behind an **Outbox** boundary.
4. **Best-Tool-First Durable Execution Engine:**
   - **Temporal** is the enterprise gold standard for distributed replay and visibility, but its multi-service self-hosted footprint (or \$100–\$500+/month Cloud minimums) and strict determinism sandboxes make it disproportionate for Glade v0.1.
   - **Restate** (single Rust binary, embedded RocksDB, keyed Virtual Objects, `ctx.awakeable` for **Gates**, first-class TypeScript and Rust SDKs) offers the cleanest *architectural* match to Anthropic's per-**Agent** sequential actor model, though its BSL 1.1 server license and self-hosted HA snapshot setup require explicit consideration.
   - **DBOS Transact** (MIT-licensed Postgres-native library for TypeScript and Rust) and **PostgreSQL `SKIP LOCKED` + `LISTEN/NOTIFY`** (or **SQLite WAL + lease-based state + Litestream** for single-node/local-first parity) deliver crash-safe durable **Timers**, **Gates**, and **Event Inbox** persistence with zero external orchestration cluster—fitting cleanly inside Glade's **\$5–\$30/month** cloud reference tier while preserving 1:1 local **Control Plane** parity.

---

## 1. Anthropic's Five Primitives for Zero-Token Sleep/Wake Cycles

In [*Building always-on agents*](https://claude.com/resources/articles/building-always-on-agents) (November 13, 2026), Anthropic engineer William Hu frames "always-on" as an operational pattern wrapping a standard inner agent loop rather than modifying the underlying model loop. An **Agent** is mostly asleep, consuming zero LLM tokens and minimal compute, and wakes only for isolated **Runs** when triggered.

### 1.1 The Five Infrastructure Building Blocks

| Primitive | Anthropic Design Pattern | Failure Mode Prevented | Mapping to Glade Canonical Architecture |
| :--- | :--- | :--- | :--- |
| **1. Event Inbox** | Durable database table/queue collecting webhooks, emails, **Channel** messages, and scheduled ticks; drained **sequentially by a single worker per Agent** with batching for concurrent triggers. | Dropped events while asleep; race conditions, state corruption, and duplicate side effects (e.g., paying an invoice twice) from concurrent **Runs**. | **Event Inbox** owned by the **Control Plane**, keyed per `agent_id` with single-writer / leased serialization. |
| **2. Timers** | Durable schedule store supporting both **recurring schedules** and **self-set follow-ups** (e.g., "wake me in 3 hours to check for a reply"); due timers emit standard events into the **Event Inbox**. | Fragile polling loops; inability for an **Agent** to operate proactively over multi-day horizons. | **Timers** (cron heartbeats + one-shot **Agent**-scheduled wakeups) unified into the same **Event Inbox** ingress path. |
| **3. Memory** | Persistent external directory of Markdown notes/files (instructions, profile notes, context pointers, task progress) independent of ephemeral **Run** transcripts; lean startup slice loaded on wake. | Context bloat, "Dumb Zone" degradation, and catastrophic state loss across fresh **Runs**. | **Memory** separated from **Run State** and transcripts; progressive startup loading into **Built-in Harness** or **Executor**. |
| **4. Permissions & Deferred Tool Calls** | Security enforced *outside* the model via (a) a **credential-injecting proxy** so raw secrets never enter the **Runner** environment, (b) deterministic `PreToolUse` hooks/classifiers, and (c) **deferred tool calls** that serialize state, emit an approval request, and cleanly end the **Run**. | Prompt-injection credential exfiltration; hanging processes burning tokens and compute while waiting hours or days for human approval. | **Gate** + **Runner** network/credential-injecting egress proxy; deferred approvals park **Run State** at zero tokens until an approval event lands in the **Event Inbox**. |
| **5. Outbox** | Dedicated outbound table/send boundary paired with a background dispatcher that paces, batches, deduplicates, and retries outgoing messages. | Noisy mid-thought spamming across **Channels**; lost outbound messages if delivery fails as the **Agent** sleeps. | **Outbox** owned by the **Control Plane**, enforcing quiet-by-default egress across all **Channels**. |

### 1.2 Sleep, Wake, and Deferred Approval Mechanics

Anthropic draws a sharp operational boundary between a **Run** (a single wake-to-sleep execution cycle) and a **Run**'s underlying **Executor** transcript:

1. **Wake & Batching:** When one or more events arrive in the **Event Inbox**, the **Control Plane** claims a single-worker lease for that **Agent**, batches pending inbox items, loads only the lean startup **Memory** slice, and launches a **Run**.
2. **Deferred Tool Call Pause (`PreToolUse` -> Gate):** When an **Executor** attempts a high-impact action (e.g., production deploy, external email, payment), a deterministic hook intercepts the tool call *before* execution, checkpoints the **Run State** (including the **Executor**'s opaque session ID if resuming, or structured **Artifacts** if restarting fresh), records a pending **Gate**, and **terminates the Run cleanly**. Zero tokens and zero sandbox compute are consumed while waiting.
3. **Credential-Injecting Proxy:** Because autonomous **Agents** ingest untrusted webhooks and **Channel** inputs, raw API keys and OAuth tokens stay strictly inside an egress proxy outside the **Runner** sandbox. The **Agent** emits unauthenticated tool/HTTP requests; the proxy validates policy and injects credentials on the wire.
4. **Wake on Resolution:** When a human approves or rejects the **Gate** via any **Channel**, the decision is written as a new **Event Inbox** item, waking the **Agent** to complete or revise the action.

*Primary sources:* [Anthropic — Building always-on agents](https://claude.com/resources/articles/building-always-on-agents), [Claude Agent SDK Overview](https://platform.claude.com/docs/en/agent-sdk/overview).

---

## 2. LangChain's Persistent Agent Architecture: "The Doctor vs. The Hospital"

In [*Building Persistent Agents*](https://www.langchain.com/blog/building-persistent-agents) (December 8, 2026, by S. Runkle, V. Moreira, H. Chase, and N. Drezner), LangChain contrasts one-shot reactive agents with **persistent agents** that act like long-lived digital colleagues across four properties: **Goal-Oriented**, **Always-On**, **Improves Over Time**, and **Multiplayer & Multi-Surface**.

### 2.1 Separating "The Doctor" from "The Hospital"

LangChain's central architectural metaphor mirrors Glade's separation between **Executors** and the **Control Plane**:

- **The Doctor (Inner-Loop Harness / Glade's Built-in Harness & Executors):** Responsible for *just-in-time context engineering*, inner-loop reasoning, planning, file-system offloading, and tool/sub-agent execution (exemplified by LangChain's *Deep Agents* harness). The Doctor focuses purely on treating the task in front of it once given curated context.
- **The Hospital (The Durable Runtime / Glade's Control Plane):** Responsible for everything required to keep Doctors effective 24/7 across outages, waits, and multiple surfaces:
  - **Front Desk & Scheduling APIs:** Webhook ingestion, cron schedules, and **Channel** event routing into the **Event Inbox**.
  - **Triage Boards:** Queue prioritization (distinguishing an active human steering message from a routine background **Timer**).
  - **Medical Records (Durable Execution):** Checkpointed **Run State** that survives process crashes, deploys, and multi-day **Gate** waits.
  - **Monitors & Governance:** End-to-end traces, regression evals, per-user authorization, tool guardrails, and audit logs (operationalized in LangSmith Managed Agents / Agent Server).

### 2.2 Proactive Heartbeats & Multi-Week Goal Work

Rather than terminating after a single prompt, a persistent **Agent** owns continuous outcomes (e.g., *"triage and resolve incoming repo issues"* or *"track weekly release readiness"*):

- **Heartbeats as Special-Case Timers:** A **Heartbeat** is a recurring **Timer** (e.g., every 30 minutes or hourly) that wakes the **Agent** on a fixed cadence.
- **Cheap Check-Before-Act Discipline:** During a heartbeat **Run**, the **Agent** inspects a concise checklist and connected inbox/source diffs (unread tickets, CI failures, pending follow-ups). If no threshold condition is met, it logs nothing to **Channels** and returns immediately to sleep—keeping token burn minimal and **Channels** noise-free.

### 2.3 Two-Speed Memory & Silent Dreaming Consolidation

A core contribution of LangChain's persistent agent architecture (and Anthropic's parallel memory hierarchy) is **Two-Speed Memory**, designed to solve *memory rot* and live-turn latency:

1. **Fast Speed — Append-Only Live Capture Buffer:** During active **Runs**, the **Agent** never pauses to refactor its global knowledge base or reorganize topic files. Instead, it appends brief, timestamped, raw observations and corrections into a fast capture scratchpad (e.g., `/memories/user/buffer.md`).
2. **Slow Speed — Silent Background Dreaming:** On a scheduled maintenance **Timer** (typically nightly), the **Control Plane** launches an isolated, silent **Dreaming** **Run** with **zero Outbox egress** to user-facing **Channels**. Guided by a dedicated skill (e.g., `skills/dreaming/SKILL.md`, kept out of normal runtime prompts to preserve instruction budget), the **Dreaming** **Run**:
   - Reads recent **Run** traces and the append-only capture buffer;
   - Deduplicates redundant entries and reconciles contradictions (preferring newer explicit user corrections);
   - Merges durable facts into **scoped Memory** (`user`-scoped preferences, `agent`-scoped task/domain learnings, and read-only `organization`-scoped policies such as `AGENTS.md` or topic files);
   - Prunes processed scratchpad entries to keep future wake-up context lean.
3. **Mitigating the Self-Evaluation Trap:** Because a **Dreaming** **Run** reviewing its own past notes can inherit confirmation bias, separating the **Dreaming** **Run** into a fresh context window (and optionally routing it through a distinct reviewer/model tier via Glade's **Inference Gateway**) improves factual pruning without inflating live-turn cost.

### 2.4 Quiet-by-Default, Multi-Surface, and Multiplayer Channels

Operating inside real team environments introduces three hard requirements for Glade's **Channel** and **Outbox** layers:

- **Quiet by Default:** An **Agent** observing a shared Slack channel, issue tracker, or webhook stream must process routine signals silently. Messages pass through the **Outbox** only on definitive milestones, explicit blockers (**Gates**), or scheduled check-ins.
- **Multi-Surface Abstraction & Steering:** **Channel** adapters normalize webhook signature verification, thread-to-**Agent** mapping, sender identity resolution, and response formatting across Web UI, CLI, chat apps, and webhooks. Crucially, the **Control Plane** must distinguish *interactive steering* (an authorized user replying to redirect an active **Run**) from queued background events.
- **Multiplayer Permission Isolation:** When multiple users (`User A` and `User B`) collaborate with the same **Agent** inside one shared **Channel**, the **Control Plane** cannot share a single static credential pool or flat **Memory** namespace. Every **Event Inbox** item must carry verified `actor_id` / `scope` metadata so the **Control Plane** and **Runner** credential proxy scope both **Memory** reads (`user`-scoped vs. shared) and tool credentials strictly to the invoking or authorized principal.

*Primary sources:* [LangChain — Building Persistent Agents](https://www.langchain.com/blog/building-persistent-agents), [LangChain Blog / Deep Agents Dreaming & Memory Patterns](https://www.langchain.com/blog).

---

## 3. Unifying Persistent Agents with Declarative Workflows in Glade

Baseline research established that complex coding/research work requires bounded, fresh-context multi-**Phase** **Workflows** (QRSPI-style) with explicit **Artifact** allowlists and **Gates**. Ticket #2's always-on findings compose cleanly with that model inside a single **Control Plane** state machine:

```text
  External Channels (Web / CLI / Slack / Webhooks) ──▶ [ Channel Ingress Adapter ]
                                                                 │
  Timers (Heartbeats, Self-Followups, Dreaming Cron) ────────────▼
                                                        [ Event Inbox (Per-Agent) ]
                                                                 │ (Single-writer lease + batch)
                                                                 ▼
  Scoped Memory (Fast Buffer + Consolidated Notes) ◀──▶ [ Control Plane ("The Hospital") ]
                                                           │          ▲
                                     Launch Phase/Run      │          │ Gate / Deferred Tool /
                                     (Scoped Artifacts)    ▼          │ Phase Exit Artifact
                                                [ Runner + Credential Proxy ]
                                                           │
                                            [ Executor ("The Doctor": Built-in / BYOS) ]
                                                                 │
                                                                 ▼
                                                        [ Outbox (Quiet-by-Default) ]
                                                                 │
                                                                 ▼
                                                        [ Channel Egress ]
```

- **A Triggered Wake Is Either a Single-Shot Run or a Workflow Run:** An **Event Inbox** item (webhook, **Channel** message, heartbeat **Timer**) can trigger a lightweight single-**Phase** **Run** (e.g., heartbeat triage or silent **Dreaming**) *or* instantiate/resume a multi-**Phase** declarative **Workflow** tracked in **Run State**.
- **Unified Gates:** Human alignment checkpoints between **Workflow** **Phases** (e.g., approving `design.md`) and Anthropic-style deferred tool calls (`PreToolUse` interception inside a **Runner**) share the exact same **Gate** primitive: persist **Run State**, tear down compute at zero tokens, wait arbitrarily long, and resume via an **Event Inbox** approval event.

---

## 4. Production Durable Execution & Sleep/Wake Engines (Best-Tool-First Evaluation)

Evaluating durable execution engines for Glade requires testing five production criteria *before* pricing: (1) crash recovery & replay safety, (2) durable **Timers** (seconds to weeks), (3) **Gate** pause/resume (signals, awakeables, deferred approvals), (4) operational simplicity (including local-first **Control Plane** parity), and (5) **TypeScript + Rust** ecosystem fit.

### 4.1 Embedded SQLite WAL (Event-Sourced State + Litestream)

- **Architecture:** SQLite in `WAL` mode (`PRAGMA journal_mode=WAL`) inside the **Control Plane** process, enforcing single-writer serialization via `BEGIN IMMEDIATE` and lease-based worker claims, backed by continuous asynchronous WAL streaming to S3/R2 via [Litestream](https://github.com/benbjohnson/litestream) (or Rust-native WAL streamers).
- **Engineering Fit for Glade:**
  - *Single-writer alignment:* Anthropic's per-**Agent** sequential **Event Inbox** draining maps naturally to SQLite's concurrent-readers / single-writer model—eliminating cross-node lock contention for single-user or small-team deployments.
  - *Zero replay determinism traps:* Explicit state-machine transitions `(RunState, Event) -> (NextRunState, Effects)` stored as SQLite rows + append-only event log survive **Control Plane** code upgrades cleanly (unlike replay-based engines).
  - *100% Local-First & Cloud Parity:* Identical code runs as a local CLI/daemon or a single cloud node.
- **Limitations:** Single-node write ceiling; horizontal multi-worker **Control Plane** scaling requires migrating to Postgres or a distributed log; Litestream async replication carries a sub-second RPO window on abrupt host disk loss.

### 4.2 PostgreSQL `SKIP LOCKED` + `LISTEN/NOTIFY` (Graphile Worker / pg-boss)

- **Architecture:** Stores **Event Inbox**, **Timers**, **Run State**, **Gates**, and **Outbox** inside one ACID Postgres database, using `FOR UPDATE SKIP LOCKED` for race-free worker claiming.
  - [**Graphile Worker**](https://github.com/graphile/worker) (TypeScript/Node): Uses `LISTEN/NOTIFY` triggers for <3ms wake latency, clean minimal schema (`graphile_worker`), job keys for deduplication, and SQL-trigger friendliness.
  - [**pg-boss**](https://github.com/timgit/pg-boss) (TypeScript/Node): BullMQ-inspired queue semantics with built-in cron scheduling (`boss.schedule`), singleton/debounce keys, dead-letter states, and automatic job archiving/pruning.
- **Engineering Fit for Glade:**
  - *Transactional Inbox/Outbox:* Writing **Run State**, enqueueing a **Timer**, and staging an **Outbox** message happen in a single ACID transaction—zero dual-write split-brain.
  - *No Separate Broker or Replay Engine:* Standard SQL inspection, zero V8/Rust replay determinism rules, and easy horizontal scaling of stateless **Runner** workers.
- **Limitations:** Neither Graphile Worker nor pg-boss provides automatic *intra-function step memoization* or built-in durable `waitForGate()` suspension inside arbitrary code; Glade models **Phases** and **Gates** explicitly as a database state machine (which actually matches our declarative **Workflow** model well, though Rust workers need matching SQL `SKIP LOCKED` queries via `sqlx`).

### 4.3 DBOS Transact (`dbos.dev`)

- **Architecture:** An open-source (MIT), library-first Postgres-native durable execution engine with official SDKs for TypeScript (`dbos-transact-ts`) and Rust ([`dbos-inc/dbos-transact-rust`](https://github.com/dbos-inc/dbos-transact-rust) / `dbos` crate). Supports SQLite for local dev/standalone use and PostgreSQL (`LISTEN/NOTIFY` + checkpoints) for production horizontal scaling.
- **Sleep/Wake & Gate Primitives:** Provides durable `dbos::sleep` (checkpoints wake timestamp before sleeping and supports resource-free suspension), `send`/`recv` + `set_event`/`get_event` for **Gate** and webhook wakeups, concurrency-limited queues (`register_queue`), and cron schedules (`ScheduleSpec`)—with **zero external orchestrator cluster**.
- **Pricing:** MIT open-source self-hosted is **\$0** (bring your own Postgres). Optional managed control plane **DBOS Conductor** starts at ~\$99/month (Pro, ~1M checkpoints) and ~\$499/month (Teams), but is not required to run DBOS Transact ([DBOS Docs](https://docs.dbos.dev)).
- **Limitations:** Rust SDK is newer with a smaller community footprint than Temporal or Restate; step-level replay requires keeping side effects wrapped in explicit DBOS steps; production multi-node mode assumes Postgres availability.

### 4.4 Restate (`restate.dev`)

- **Architecture:** A single, self-contained **Rust binary** (`restate-server`) embedding RocksDB and a partitioned replicated log (with optional async S3 snapshots for cluster HA), decoupling the durable **Control Plane** from HTTP/container/serverless workers. Offers first-class **MIT-licensed TypeScript and Rust SDKs** ([Restate Docs](https://docs.restate.dev), [GitHub `restatedev/restate`](https://github.com/restatedev/restate)).
- **Sleep/Wake & Gate Primitives:**
  - **Virtual Objects:** Keyed, single-writer stateful actors with embedded K/V state—an almost exact 1:1 primitive for Anthropic's per-**Agent** sequentially drained **Event Inbox**.
  - **Fine-grained Journaling (`ctx.run`), `ctx.sleep()`, and `ctx.awakeable()`:** Millisecond step overhead; `ctx.awakeable()` suspends a handler cleanly at zero compute until an external webhook or human **Gate** resolves the promise ID.
- **Pricing & Licensing:** Self-hosting the single binary is **\$0** (free for internal/commercial product use under **BSL 1.1**, which restricts offering a public managed *Restate-as-a-Service*). **Restate Cloud** provides a 50k–100k actions/month free tier, with paid multi-tenant plans starting around **\$75–\$300/month** depending on plan tier and action volume ([Restate Pricing](https://restate.dev/pricing)).
- **Limitations:** Server binary is BSL 1.1 (not OSI open source, unlike MIT/Apache-2.0); adding a separate RocksDB/S3 stateful daemon alongside Glade's application database introduces a second persistence engine to back up and inspect (unlike pure SQLite/Postgres).

### 4.5 Temporal (`temporal.io`)

- **Architecture:** Industry-standard distributed workflow engine (MIT license) with **GA TypeScript and Rust SDKs** (`temporalio-sdk`, backed by `sdk-core`), event-sourced history replay, Signals/Updates/Queries, arbitrary-duration durable timers, and unmatched debugging UI ([Temporal Docs](https://docs.temporal.io)).
- **Limitations for Glade v0.1:**
  - **Strict Replay Determinism:** TypeScript workflows run inside a restricted V8 isolate sandbox (no direct Node APIs, non-deterministic globals, or direct I/O); Rust workflows forbid `tokio::select!`, `SystemTime::now()`, and native RNG outside `temporalio_sdk::workflows` primitives. Every **Control Plane** code change across in-flight multi-week **Agents** must maintain strict replay/patching compatibility.
  - **Heavy Self-Hosted Footprint:** Production self-hosting requires four logical server services (Frontend, History, Matching, Internal Worker) backed by Postgres/MySQL/Cassandra plus a Visibility store (SQLite is explicitly dev-only).
  - **Cloud Cost:** [Temporal Cloud](https://temporal.io/pricing) bills **\$25–\$50 per million Actions** plus Active/Retained Storage; Developer tier is `max($0, 10% consumption)`, while **Essentials starts at \$100/month** (1M actions) and **Business at \$500/month**—excluding the compute hosting for your own Workers.

### 4.6 Cloudflare Durable Objects / Workflows / Agents SDK (`developers.cloudflare.com`)

- **Architecture:** Edge-native actor model via [Cloudflare Agents SDK](https://developers.cloudflare.com/agents/), [Durable Objects](https://developers.cloudflare.com/durable-objects/), and [Workflows](https://developers.cloudflare.com/workflows/). Each Durable Object has embedded per-actor SQLite storage, an `alarm()` durable timer (one active alarm per DO), and **WebSocket Hibernation** (evicts the object from memory after 10 seconds of inactivity with **$0 compute duration** while keeping edge WebSocket connections open). Workflows add `step.sleep()`, `step.sleepUntil()`, and `step.waitForEvent()` at **$0 compute while paused**.
- **Pricing:** **Workers Paid base is \$5/month**, including 10M Worker requests, 30M CPU ms, 1M DO requests, 400k GB-s DO duration, 500k Workflow steps (\$0.80 per extra 100k steps), and 25 GiB-hours of Cloudflare Containers ([Cloudflare Workflows Pricing](https://developers.cloudflare.com/workflows/platform/pricing/)).
- **Limitations for Glade:**
  - **128 MB Isolate Memory & 5-Minute Active CPU Cap:** Workers/DOs cannot spawn local **Subscription Harness Adapters** (Claude Code, Codex CLIs) or git worktrees. Heavy **Runners** must live in Cloudflare Containers (adds container/egress billing) or external cloud/local **Runners**.
  - **Local-First Parity & Vendor Coupling:** Tying Glade's core **Control Plane** to Cloudflare DO/Workflows APIs undermines clean local self-hosting and introduces proprietary lock-in.

### 4.7 Engine Comparison Matrix

| Engine | Crash Recovery & Replay | Durable Timers & **Gates** | Operational Footprint | TS + Rust Fit | Self-Hosted / Managed Entry Cost | Fit for Glade v0.1 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SQLite WAL + Litestream** | Explicit state-machine rows + WAL ACID + S3/R2 stream | Custom lease + timer table (`SELECT ... WHERE due_at <= now()`) | **Lowest:** Zero external DB; 1 file + optional Litestream sidecar | **Excellent:** `sqlx`/`rusqlite` + `better-sqlite3` | **\$0** (+ VPS \$5–\$12/mo + <\$1 R2) | **Top Contender (Single-Node / Local-First)** |
| **Postgres `SKIP LOCKED` (Graphile / pg-boss)** | Explicit ACID state transitions + `SKIP LOCKED` leases | Native job `run_at` / cron + SQL **Gate** tables | **Low:** 1 Postgres DB (shared with app state) | **Strong:** Graphile/pg-boss (TS) + `sqlx` queries (Rust) | **\$0** (+ \$11–\$25/mo VPS or Neon/Supabase) | **Top Contender (Cloud-First Multi-Worker)** |
| **DBOS Transact** | Step-level checkpointing in Postgres (SQLite for local dev) | Built-in `sleep()`, `send`/`recv`, `ScheduleSpec`, queues | **Low:** Embedded library; no coordinator server | **Strong:** Official TS + Rust (`dbos`) MIT SDKs | **\$0** MIT OSS (Conductor optional \$99/mo) | **Strong Drop-in Upgrade over Raw SQL Queues** |
| **Restate** | Fine-grained execution journal + embedded RocksDB | `ctx.sleep()`, `ctx.awakeable()`, keyed Virtual Objects | **Low-Medium:** 1 Rust binary (+ S3 for HA snapshots); BSL 1.1 | **Best-in-Class:** Official MIT TS + Rust SDKs | **\$0** self-hosted; Cloud free tier, \$75–\$300+/mo paid | **Best Dedicated Actor Engine (if BSL 1.1 accepted)** |
| **Cloudflare DO + Workflows** | Per-DO SQLite + Workflow step replay | `alarm()` (1 per DO), WS hibernation, `waitForEvent()` | **Zero-Ops Edge** (high vendor coupling; 128 MB isolate cap) | **TS-First** (Rust via `workers-rs` / Wasm) | **\$5/mo** base (+ container/egress overages) | **Strong for Edge Channels; Poor Fit for Core Runner/Local Parity** |
| **Temporal** | Full event-sourced replay (strict determinism required) | Unlimited timers, Signals/Updates, rich search/UI | **High:** 4 logical services + Postgres/Cassandra + Visibility | **GA:** TS (V8 sandbox) + Rust (`sdk-core`) | **\$0** OSS (heavy ops); Cloud \$100–\$500+/mo | **Overkill for v0.1; Revisit for Enterprise Scale** |

---

## 5. Cloud Infrastructure Cost Assessment (\$5–\$30/Month Reference Tier)

Evaluated strictly *after* technical suitability, Glade's **\$5–\$30/month** cloud infrastructure tier comfortably supports a production single-tenant or small-team always-on **Control Plane** because sleeping **Agents** consume near-zero CPU/RAM and zero LLM tokens.

### 5.1 Realistic Monthly Reference Builds (Primary-Source Pricing)

| Stack Topology | Compute / Control Plane | Durable Store + Backups | Ephemeral / Isolated **Runners** | Estimated Monthly Infra | Operational Trade-off |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tier 1: Single-VPS Lean Sovereign** *(Recommended v0.1 Baseline)* | [Hetzner Cloud](https://www.hetzner.com/cloud) `CPX12` (2 GB RAM, 40 GB NVMe, ~€9.99/mo ≈ **\$11/mo**) or `CPX22` (4 GB RAM, 80 GB NVMe, ~€16.99/mo ≈ **\$18/mo**) | Embedded **SQLite WAL** (+ [Litestream](https://github.com/benbjohnson/litestream) to R2 <\$1/mo) *or* self-hosted **Postgres + DBOS / `SKIP LOCKED`** *or* **Restate single binary** | Docker / Bubblewrap / rootless container **Runners** on host (or local **Runner** via tunnel) | **\$11 – \$20 / month** | Predictable flat ceiling; zero external SaaS dependencies; single-node availability (auto-restart via systemd + continuous backups). |
| **Tier 2: Managed Serverless DB + Micro-VMs** | [Fly.io](https://fly.io/pricing) `shared-cpu-2x` (512 MB, ~**\$4.39/mo**) or `shared-cpu-4x` (1 GB, ~**\$8.78/mo**) | [Neon Launch](https://neon.com/pricing) (~**\$15/mo** intermittent usage) or [Supabase Pro](https://supabase.com/pricing) (**\$25/mo**, 8 GB disk, daily backups) | On-demand Fly Machines (billed only while awake) or local **Runner** | **\$20 – \$34 / month** | Zero Postgres backup ops; Neon sits cleanly inside \$30/mo, while Supabase Pro + compute pushes the \$30 ceiling. |
| **Tier 3: Edge Control Plane + External Runners** | [Cloudflare Workers Paid](https://developers.cloudflare.com/workflows/platform/pricing/) (**\$5/mo** base: DO + Workflows + WS Hibernation) | Embedded DO SQLite (included in base up to quota) | Cloudflare Containers (25 GiB-h included) or \$5–\$11/mo VPS **Runner** | **\$5 – \$18 / month** | Lowest idle cost for thousands of WebSocket **Channels**; forfeits single-binary local parity. |

*(Note: Infrastructure hosting sits well inside \$5–\$30/month; variable LLM API usage via BYOK is separate and bounded deterministically by Glade's per-**Run** budget caps, cheap-model **Heartbeat** triage, and nightly **Dreaming**.)*

### 5.2 Explicit Budget Expansion Triggers (When >\$30/Month Is Warranted)

Glade should **not** exceed the \$5–\$30/month infrastructure tier prematurely in v0.1. Expanding the budget to **\$75–\$300+/month** is explicitly warranted only when one or more of these inflection points hit:

1. **Multi-Tenant High Availability & Zero-RPO Failover:** Moving from single-user/small-team to multi-tenant SaaS requires multi-AZ managed Postgres, redundant **Control Plane** nodes, and potentially managed durable planes (**DBOS Conductor Pro** at ~\$99/mo, **Temporal Cloud Essentials** at \$100/mo+, or **Restate Cloud** at ~\$75–\$300/mo).
2. **Untrusted Multi-User Sandbox Fleet (Firecracker / Dedicated MicroVMs):** Running untrusted third-party code or parallel `for_each` **Workflow** slices simultaneously across multiple **Agents** requires dedicated microVM isolation hosts (or managed sandbox providers) beyond a single 2–4 GB VPS.
3. **Compliance & Audit Retention (SOC 2 / RBAC / Multi-Region):** Requires dedicated observability/audit retention, enterprise SSO, and isolated VPC hosting (e.g., Restate BYOC or Temporal Cloud Business).

---

## 6. Concrete Recommendations for Glade

1. **Standardize the Control Plane on a Single Unified State Machine:**
   Model **Event Inbox**, **Timers** (heartbeats, self-followups, **Dreaming** cron), **Gates** (human checkpoints + deferred tool calls), **Run State**, and **Outbox** inside one transactional schema. Enforce **single-writer-per-Agent** sequential draining in the **Control Plane** with batching when multiple events arrive during sleep.
2. **Adopt Two-Speed Memory + Silent Dreaming from v0.1:**
   - Fast capture: let **Agents** append raw timestamped observations to a scoped scratchpad (`buffer.md`) during live **Runs**.
   - Slow consolidation: trigger an isolated, silent **Dreaming** **Run** via a **Timer** with `outbox: disabled` (zero **Channel** output) to deduplicate, reconcile contradictions, and compact **Memory** across `user`, `agent`, and `org` scopes—ideally using a fresh context window and optional reviewer model via the **Inference Gateway**.
3. **Build Quiet-by-Default, Principal-Scoped Channels & Credential Proxy:**
   Attach verified `actor_id` and permission scope to every **Event Inbox** item so multiplayer **Channels** never cross-leak private **Memory** or tool tokens. Keep raw secrets strictly inside the **Runner**'s credential-injecting egress proxy outside the LLM sandbox, and gate all egress through the **Outbox**.
4. **Storage & Durable Engine Selection (Two-Path Recommendation for Grilling):**
   - **Recommended Primary Path (Pure SQL + Optional DBOS):** Build Glade's **Control Plane** against an abstract **Run State** / **Event Inbox** repository backed by **SQLite WAL (+ Litestream)** for zero-dependency local-first and single-VPS (\$11–\$20/mo) deployments, and **PostgreSQL (`SKIP LOCKED` + `LISTEN/NOTIFY`, or DBOS Transact)** when horizontal multi-worker cloud scaling is needed. This preserves 100% Apache/MIT licensing, full TypeScript + Rust interoperability, zero replay determinism traps, and effortless local-to-cloud parity.
   - **Strong Alternative to Grill (Restate Sidecar):** If Glade wants built-in distributed Virtual Objects, `ctx.awakeable` **Gate** promises, and multi-step durability out-of-the-box without maintaining custom lease/timer tables, adopt **Restate** as the single-binary **Control Plane** engine—accepting its BSL 1.1 server license and dual-store (RocksDB + app DB) operational model.
5. **Open Questions for Downstream Design Grilling:**
   - **SQLite WAL + Postgres `SKIP LOCKED` vs. Restate vs. DBOS:** Should Glade v0.1 own its thin transactional inbox/timer/gate state machine directly in SQLite/Postgres (maximizing Rust+TS simplicity and license freedom) or delegate actor scheduling/awakeables to Restate or DBOS?
   - **Deferred Tool Resume Mode:** When a **Gate** approves a deferred tool call hours later, should Glade resume the **Executor**'s session (`session_id` / `--resume`) for immediate continuation, or restart a fresh **Run** fed by `Run State` + **Artifacts** to avoid the "Dumb Zone"?
   - **Multiplayer Memory Boundaries:** How strictly should `user`-scoped **Memory** be encrypted or isolated from `channel`-scoped **Memory** when multiple users share one **Agent**?

---

## References

1. William Hu (Anthropic), *Building always-on agents* — [https://claude.com/resources/articles/building-always-on-agents](https://claude.com/resources/articles/building-always-on-agents)
2. Anthropic, *Claude Agent SDK Overview* — [https://platform.claude.com/docs/en/agent-sdk/overview](https://platform.claude.com/docs/en/agent-sdk/overview)
3. S. Runkle, V. Moreira, H. Chase, N. Drezner (LangChain), *Building Persistent Agents* — [https://www.langchain.com/blog/building-persistent-agents](https://www.langchain.com/blog/building-persistent-agents)
4. Restate, *Restate Documentation & SDKs (TypeScript / Rust)* — [https://docs.restate.dev](https://docs.restate.dev) | [https://github.com/restatedev/restate](https://github.com/restatedev/restate)
5. Restate, *Pricing & Deployment Tiers* — [https://restate.dev/pricing](https://restate.dev/pricing)
6. DBOS, *DBOS Transact Documentation (TypeScript / Rust)* — [https://docs.dbos.dev](https://docs.dbos.dev) | [https://github.com/dbos-inc/dbos-transact-rust](https://github.com/dbos-inc/dbos-transact-rust)
7. Temporal Technologies, *Temporal Documentation & Rust/TypeScript SDKs* — [https://docs.temporal.io](https://docs.temporal.io)
8. Temporal Technologies, *Temporal Cloud Pricing* — [https://temporal.io/pricing](https://temporal.io/pricing)
9. Cloudflare, *Agents SDK, Durable Objects & Workflows Documentation / Pricing* — [https://developers.cloudflare.com/agents/](https://developers.cloudflare.com/agents/) | [https://developers.cloudflare.com/workflows/platform/pricing/](https://developers.cloudflare.com/workflows/platform/pricing/) | [https://developers.cloudflare.com/durable-objects/](https://developers.cloudflare.com/durable-objects/)
10. Graphile, *Graphile Worker (`SKIP LOCKED` + `LISTEN/NOTIFY`)* — [https://github.com/graphile/worker](https://github.com/graphile/worker)
11. Tim Jones, *pg-boss (PostgreSQL Job Queue)* — [https://github.com/timgit/pg-boss](https://github.com/timgit/pg-boss)
12. Ben Johnson, *Litestream (SQLite WAL Continuous Replication)* — [https://github.com/benbjohnson/litestream](https://github.com/benbjohnson/litestream)
13. Cloud Infrastructure Reference Pricing — [Hetzner Cloud](https://www.hetzner.com/cloud) | [Fly.io Pricing](https://fly.io/pricing) | [Neon Pricing](https://neon.com/pricing) | [Supabase Pricing](https://supabase.com/pricing)
