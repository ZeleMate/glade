# Minimal, Unhobbled, and Self-Improving Agent Harnesses

> **Wayfinder Research Ticket:** #3 (`ZeleMate/glade`)  
> **Scope:** Primary-source synthesis of minimalist harness design (*Freehand*), subtractive unhobbling (*Anthropic*), recursive self-improvement (*Harness²*, *Self-Harness*, *Self-Improvement Memory*), and progressive Skills/MCP loading (`agentskills.io`, Claude Code, Codex, OpenCode, Pi) to specify Glade's **Built-in Harness** ("The Doctor"), **Profile Overlays**, and v0.1 trace/ledger seams.  
> **Vocabulary:** Canonical terms follow [`GLOSSARY.md`](../../GLOSSARY.md) (**Control Plane**, **Built-in Harness**, **Profile Overlay**, **Memory**, **Executor**, **Runner**, **Inference Gateway**, **Workflow**, **Phase**, **Artifact**, **Gate**, **Run**, **Run State**). Upstream vendor symbols appear in backticks and are explicitly mapped.

---

## Executive Summary

Building on our baseline analyses of open-source harnesses ([`open-source-harness-internals.md`](./open-source-harness-internals.md)) and frontier lab systems ([`frontier-lab-harnesses.md`](./frontier-lab-harnesses.md)), primary-source evidence from late 2025 through December 2026 establishes four concrete design laws for Glade's **Built-in Harness** ("The Doctor"):

1. **The Bitter Lesson has reached agent harnesses (`Freehand`, `arXiv:2612.02442`).** Across 11 frontier-model settings, a ~350-token harness with a single shell tool, agent-managed **Memory**, and an honest resource meter beat first-party harnesses (Codex, Claude Code, Gemini CLI) by **+5.1 percentage points** at **49% lower cost** and **17–62% faster execution**. However, a sharp **model-strength boundary** remains: lower-tier models still lose without structured scaffolding. Glade must keep the **Built-in Harness** minimal by default and isolate model-compensating guardrails into optional, removable **Profile Overlays**.
2. **Legacy defensive scaffolding acts as a direct cost multiplier ("hobble") on frontier models (Anthropic, Dec 2026).** Empirically, closed-gap rituals (per-tool-call reviewers: **+89% cost**; forced verification checks: **+23% cost**), over-managed sub-agent delegation (**+55% cost**), and blanket instruction boosters (**+11% cost**) add pure waste with zero accuracy lift, while distorted token countdowns induce premature abandonment. Stripping **>80%** of Claude Code's core system prompt preserved eval scores. Glade should treat subtractive auditing (`harness-audit` / `prompt-audit`) as a recurring maintenance discipline rather than an afterthought.
3. **Progressive disclosure of Skills (`agentskills.io`) and MCP tools (`defer_loading`) is mandatory for KV-cache prefix stability.** Loading full MCP tool catalogs upfront consumes 50,000+ idle tokens and degrades tool selection, while mutating system prefixes mid-**Run** destroys KV/prompt-cache hit rates. Glade's **Built-in Harness** must keep a byte-identical static prefix (`system prompt → core tools → frozen Phase Artifacts & Skill index`), lazy-loading `SKILL.md` bodies and deferred MCP tool references strictly into the append-only tail—or exposing MCP capabilities via CLI/sandboxed code execution.
4. **Recursive self-improvement optimizes the harness around frozen weights—and requires a provenance ledger from v0.1 (`Harness²` `arXiv:2610.14224`, `SIM` `arXiv:2611.18856`, `Self-Harness` `arXiv:2606.09498`).** Exposing editable harness artifacts (`systemprompt`, `tool_guidance`, `skills`, `scripts`) separately from **non-editable deterministic invariants** (security policies, sandbox boundaries, budget caps, **Gates**) enables post-v0.1 contrastive *Propose–Probe–Compose* optimization. Crucially, recording rationales, predicted-vs.-observed outcomes, model/task provenance, and failed edits in a **Self-Improvement Memory (SIM)** ledger from v0.1 prevents single-model overfitting and enables cross-model transfer when Glade routes across models via the **Inference Gateway**.

---

## 1. *Freehand*: The Bitter Lesson Comes to Agent Harnesses (`arXiv:2612.02442`)

**Primary Sources:**
- Paper: Microsoft Research et al., [*Freehand: The Bitter Lesson Comes to Agent Harnesses*](https://arxiv.org/abs/2612.02442) (Dec 2026)
- Repository: [`microsoft/FreeHand`](https://github.com/microsoft/FreeHand)

### 1.1 Architecture: Four Primitives, Zero Preset Workflows

Drawing directly on Rich Sutton's *Bitter Lesson*, *Freehand* argues that mainstream harnesses make critical control decisions *before* the model sees the task—prescribing step-by-step workflows in bloated prompts, restricting action to narrow tool suites with fixed timeouts, and running rigid threshold-based context compaction. Freehand replaces all of that with four minimal primitives:

1. **~350-Token Minimal Prompt (~200 words):** Describes the environment and available primitives without dictating planning rituals, retry loops, or problem-solving heuristics.
2. **Single Shell Tool (`bash`):** Replaces large specialized tool catalogs with one general-purpose shell, letting the model choose utilities (`rg`, `git`, `python`, `sed`), compose pipelines, and control its own command timeouts.
3. **Agent-Managed Memory File:** Rather than forcing opaque heuristic truncation or external summarization at fixed token thresholds, the conversation/working history is exposed in the environment as an editable file (in native provider message format) that the model can inspect, prune, condense, or checkpoint via shell commands.
4. **Honest Resource Meter:** After every turn, the harness appends factual telemetry—current context size/token usage, cumulative financial cost, and elapsed wall-clock time—informing model decisions without imposing artificial countdown pressure.

### 1.2 Empirical Benchmarks vs. First-Party & Minimalist Harnesses

Across five domains (including Terminal-Bench 4, Terminal-Bench Science, AutomationBench, Agents' Last Exam, and OSWorld 2.1) and three frontier model families (GPT-6-astra, Claude Opus 5.5, Gemini 4 Carbon), Freehand achieved the highest score at the lowest cost in **all 11 evaluated frontier settings**:

| Model Family | Benchmark | Harness | Score (%) | Cost / Task | Time (min) |
|---|---|---|---:|---:|---:|
| GPT-6-astra | Terminal-Bench 4 | Codex | 72.0 | $8.48 | 20.1 |
| GPT-6-astra | Terminal-Bench 4 | DeepSeek Harness | 66.8 | $20.88 | 27.4 |
| **GPT-6-astra** | **Terminal-Bench 4** | **Freehand** | **76.2** | **$4.51** | **12.0** |
| Claude Opus 5.5 | Terminal-Bench 4 | Claude Code | 74.9 | $4.47 | 28.2 |
| Claude Opus 5.5 | Terminal-Bench 4 | OpenCode | 70.9 | $2.72 | 17.2 |
| Claude Opus 5.5 | Terminal-Bench 4 | Pi | 72.9 | $2.77 | 21.7 |
| Claude Opus 5.5 | Terminal-Bench 4 | DeepSeek Harness | 77.7 | $7.42 | 26.0 |
| **Claude Opus 5.5** | **Terminal-Bench 4** | **Freehand** | **80.1** | **$2.09** | **15.5** |
| GPT-6-astra | AutomationBench | Codex | 44.8 | $0.89 | 2.2 |
| **GPT-6-astra** | **AutomationBench** | **Freehand** | **49.5** | **$0.61** | **2.0** |
| Claude Opus 5.5 | AutomationBench | Claude Code | 47.9 | $0.27 | 1.0 |
| **Claude Opus 5.5** | **AutomationBench** | **Freehand** | **54.4** | **$0.19** | **0.9** |

Aggregate findings from [arXiv:2612.02442](https://arxiv.org/abs/2612.02442):
- **+5.1 percentage points** higher average score than first-party harnesses (Codex, Claude Code, Gemini CLI).
- **-49% average cost per task** (30%–74% reduction range), driven primarily by eliminating bloated upfront system/tool-schema tokens and redundant multi-turn round-trips.
- **17%–62% faster** wall-clock execution in controlled side-by-side reruns.
- Outperformed even a bash-only baseline that still fixed workflows and timeouts, isolating *model autonomy over execution strategy* as the causal lever.

### 1.3 The Model-Strength Boundary ("Crutch vs. Cage")

Crucially for Glade—which targets open-source models alongside frontier BYOK APIs via the **Inference Gateway**—*Freehand* documents a sharp capability boundary:
- **Frontier models:** Rigid workflows, forced compaction, and multi-tool wrappers act as a **cage**, suppressing superior native planning and causing models to fight the harness.
- **Lower-tier / weaker models:** When *Freehand* was paired with weaker models, **first-party harnesses won again**. Less capable models lack reliable self-pacing, shell-composition discipline, and context hygiene; for them, explicit scaffolding acts as a **crutch**.

**Design implication for Glade:** Glade cannot hardcode *either* a bare Freehand prompt for all models *or* heavy scaffolding for all models. The **Built-in Harness** must implement the minimal Freehand baseline, while model-compensating affordances (cascading fuzzy `edit` fallback for models weak at quoting/diffs, structured plan nudges, or explicit retry scaffolds) must live in **Profile Overlays** keyed by model family/tier in the **Inference Gateway** and trivially removable as models upgrade.

---

## 2. Anthropic: *Unhobbling Agent Harnesses* & Subtractive Auditing

**Primary Sources:**
- Playbook: Lance Martin (Anthropic), [*Unhobbling Agent Harnesses*](https://claude.dev/blog/unhobbling-agent-harnesses) (Dec 8, 2026)
- Supporting context: Anthropic, [*Harness design for long-running application development*](https://www.anthropic.com/engineering/harness-design-long-running-apps) (Mar 2026)

### 2.1 Four Anti-Pattern ("Hobble") Families and Measured Cost Penalties

Anthropic's December 2026 playbook formalizes *unhobbling*: auditing and deleting harness scaffolding that was built to patch capabilities modern frontier models (e.g., Claude 5 / Opus 5.5) now execute natively. Controlled benchmarks on a support-desk suite quantified the exact cost tax of four anti-pattern families—all yielding **zero accuracy improvement** while inflating spend:

| Anti-Pattern Family | Concrete Mechanism | Measured Cost Penalty | Why It Hurts Frontier Models |
|---|---|---:|---|
| **1. Closed-Gap Rituals** | Per-tool-call secondary LLM reviewers; mandatory "double-check your work" / self-review prompts | **+89%** (per-call reviewer)<br>**+23%** (verification ritual) | Native interleaved reasoning and self-correction already catch errors; forced review turns duplicate context reads. |
| **2. Over-Managing How to Solve Problems** | Prescriptive step-by-step SOPs; mandatory delegation to specialist sub-agents; overly narrow single-purpose tools | **+55%** (mandatory sub-agent delegation) | Specialist sub-agents re-fetch files/DB records redundantly and fragment reasoning across isolated contexts. |
| **3. Distorted Resource Signals** | Undersized or fake token countdown budgets (e.g., 6k-token cliff); missing working clock | Severe late-shift failure rate | Agents panic-abort early or waste turns writing unread handoff notes when signaled artificial scarcity. |
| **4. Instruction Boosters** | Blanket ALL-CAPS / emphatic modifiers (`IMPORTANT`, `MUST`, `CRITICAL`, *"be extra careful"*) | **+11%** | Acts as an uncalibrated effort multiplier, triggering superfluous lookups on trivial steps instead of using API-level effort knobs. |

Stripping legacy assumptions scales directly to production harnesses: Anthropic reports that the Claude Code team deleted **over 80% of its core system prompt** (including rigid procedural rules) for newer models with **no degradation** on coding evaluations.

### 2.2 What Must *Not* Be Deleted: Deterministic Outer Boundaries

Unhobbling targets **cognitive micromanagement**, never **security or resource governance**:
- **Keep deterministic:** Boundary-enforcing tool definitions, sandbox isolation at the **Runner** layer, human-in-the-loop **Gates** for irreversible/high-risk actions, hard budget/wall-clock caps enforced outside the LLM, and clear domain invariants explaining *when and why* a constraint applies.
- **Delete aggressively:** Rigid internal reasoning templates, per-tool-call LLM rubber-stamping, redundant sub-agent hops, fake countdown warnings, and prose effort boosters.

### 2.3 Automated Subtractive Auditing (`prompt-audit` / `harness-audit`)

Because hobbles creep back into prompts and orchestration code incrementally, Anthropic introduced static audit workflows alongside the playbook:
- **`/doctor prompt-audit`**: Audits workspace instruction files (e.g., `CLAUDE.md` / `AGENTS.md`) for stale rules, blanket `IMPORTANT`/`CRITICAL` boosters, and prescriptive step chains.
- **`/claude-api prompt-audit` & `/claude-api harness-audit`**: Scans API system prompts, tool schemas, `SKILL.md` definitions, and custom harness code for closed-gap verification loops, mandatory sub-agent bottlenecks, distorted resource signals, and bloated tool surfaces.

**Design implication for Glade:** Glade should treat `glade harness-audit` as a first-class subtractive check—auditing **Built-in Harness** prompts, active **Profile Overlays**, **Workflow** YAML phases, and **Memory**/`SKILL.md` packs before they accumulate "scaffold rot."

---

## 3. Google Self-Improving Harnesses: *Harness²*, *Self-Harness*, and *SIM*

**Primary Sources:**
- *Harness²*: [*Harness²: Recursive Agent Harnessing for an Open World*](https://arxiv.org/abs/2610.14224) and [`google-research/harness2`](https://github.com/google-research/harness2) (Google Cloud AI Research & Northwestern University)
- *SIM*: [*Self-Improvement Memory Enables Continual Recursive Self-Improvement*](https://arxiv.org/abs/2611.18856) (Google Cloud AI, Google DeepMind, Penn State)
- *Self-Harness*: [*Self-Harness: Harnesses That Improve Themselves*](https://arxiv.org/abs/2606.09498) (Shanghai AI Lab et al.)

While *Freehand* and *Unhobbling* subtract unnecessary scaffolding, Google's recursive-harnessing line addresses the complementary question: **when an agent encounters open-world failure modes on a specific model or domain, how can the harness systematically improve itself without weight updates or human prompt-tinkering?**

### 3.1 *Harness²* (`arXiv:2610.14224`, `google-research/harness2`)

*Harness²* treats the agent as $\text{Agent} = \text{Model} + \text{Harness}$ with frozen weights and exposes **eight modular, file-mounted runtime components** organized into two loading tiers:
- **Always-in-context components:** `systemprompt.md`, `guardrails.md`, `LongTermMEMORY.md`, and `tool_guidance.md`.
- **On-demand components:** subagents, skills, standalone scripts, and middleware/plugins.

It operates two coupled recursion loops:
1. **Task-Level Recursion (*Propose–Probe–Compose*):** Designed for open-world tasks lacking ground-truth answer oracles:
   - **Propose:** Inspects the current execution trace and proposes targeted edits across the eight components (in `--mode parallel`, explicitly splitting *invariant/general* candidates from *domain-specific* candidates).
   - **Probe:** Executes candidate harnesses against the active task within an explicit recursion budget $k$ (sequential or parallel) to gather empirical behavioral trajectories.
   - **Compose:** Synthesizes an improved harness from **behavioral contrasts** across probed runs rather than requiring labeled answers.
2. **Harnessing-Level Recursion:** Extracts evidence-backed lessons and validated patches into a persistent improvement library so future unseen tasks start from a stronger baseline.

With just one recursion step, *Harness²* reported gains of up to **+11.5 points on WorkBuddy-Bench**, **+4.5 points on JobBench**, and **+11.8 percentage points on LAB** (evaluated on models including GLM-5 and Gemini 3.5 Flash), allowing weaker models with self-evolved harnesses to rival or beat stronger models trapped in static defaults.

### 3.2 *Self-Harness* (`arXiv:2606.09498`): Regression-Gated Harness Evolution

*Self-Harness* reinforces the promotion discipline required before any harness mutation becomes permanent:
1. **Weakness Mining:** Cluster execution traces to isolate recurring failure modes (e.g., malformed tool arguments, edit-format misses, loop stalls).
2. **Bounded Proposal:** Propose minimal, localized edits to harness code or instructions targeting the clustered weakness.
3. **Held-In / Held-Out Regression Gate:** Promote an edit *only* if it clears strict regression checks across validation suites—preventing local task fixes from breaking general capability.

### 3.3 *Self-Improvement Memory (SIM)* (`arXiv:2611.18856`): Solving Single-Model Overfitting

A fatal flaw in naive self-improving harnesses is the **"Reset Bug"**: an evolved harness silently overfits to quirks of the model and dataset that evolved it. When you upgrade or swap the base model (e.g., Claude Opus → Gemini, or frontier → open-weight) and pass only the final mutated code/prompt artifact, downstream optimizers lose *why* each rule existed and either suffer regressions or re-discover the same failures from scratch.

*Self-Improvement Memory (SIM)* solves this via a **structured, append-only provenance ledger for the harness optimizer** (distinct from the task-solving agent's **Memory**). Grouped by recurring harness problem, each SIM entry records:
- **Problem cluster / failure signature** (what broke in execution traces),
- **Edit rationale** (why the modification was proposed—crucial for knowing when a rationale is obsolete under a stronger model!),
- **Predicted vs. observed outcomes** (expected metric delta vs. actual eval result),
- **Evaluation provenance** (round, domain/benchmark, active policy model ID, harness version), and
- **Negative / failed attempts** (rejected or regressed edits, preventing future cycles from repeating dead ends).

In cross-model and cross-dataset transfer benchmarks, "Full SIM" substantially outperformed both harness-code-only continuation and raw root-cause diagnosis baselines. **Notice the deep synthesis with Anthropic's *Unhobbling*:** if a SIM entry records *"Added fuzzy-edit guardrail because Model X missed trailing whitespace,"* then when Glade switches to Model Y (which has closed that gap), the SIM rationale makes it mechanically obvious that the **Profile Overlay** entry can be safely pruned!

### 3.4 Editable Components vs. Non-Editable Safety & Budget Invariants

Allowing an optimizer to freely rewrite `guardrails.md` or execution middleware creates an unacceptable security gap in production. Glade must draw a **hard architectural wall** between what recursive self-improvement may propose vs. what the **Control Plane** and **Runner** enforce deterministically:

| Layer | Examples | Editable by SIM / *Harness²* Propose–Probe–Compose? | Enforcement |
|---|---|---|---|
| **Fixed Safety & Budget Invariants** | **Runner** sandbox isolation (FS/network/egress), credential scoping, **Gate** triggers, hard token/cost/wall-clock caps, **Inference Gateway** privacy-tier routing, static `allow`/`deny` tool rules | **Never.** Immutable outside the LLM and optimizer. | Deterministic **Control Plane** & **Runner** runtime |
| **Editable Harness Surface** | **Built-in Harness** prompt wording (within budget), **Profile Overlay** affordances (e.g., edit-tool flavor, retry hints), `SKILL.md` packs, `tool_guidance`, helper scripts, **Phase** routing hints | **Yes**—via bounded patches, regression **Gates**, and **SIM** provenance tracking (human-reviewed at a **Gate** before promotion to `main` defaults). | Offline/shadow evals + **Gate** approval |

---

## 4. Progressive Skills (`SKILL.md`) & MCP Loading Without Cache Breakage

**Primary Sources:**
- Open Standard: [Agent Skills Specification (`agentskills.io`)](https://agentskills.io/specification)
- Anthropic: [*Advanced Tool Use*](https://www.anthropic.com/engineering/advanced-tool-use), [*Code Execution with MCP*](https://www.anthropic.com/engineering/code-execution-with-mcp), [Claude Code Skills](https://code.claude.com/docs/en/skills), [Claude Code MCP](https://code.claude.com/docs/en/mcp)
- OpenAI Codex: [Codex Skills](https://developers.openai.com/codex/skills), [*Unrolling the Codex agent loop*](https://openai.com/index/unrolling-the-codex-agent-loop/)
- OpenCode & Pi: [OpenCode Skills](https://opencode.ai/docs/skills), [`badlogic/pi-mono`](https://github.com/badlogic/pi-mono), [Pi engineering post](https://mariozechner.at/posts/2025-11-30-pi-coding-agent/)

### 4.1 The Two Bloat Vectors—and How `SKILL.md` + `defer_loading` Solve Them

Upfront loading fails in two distinct ways:
1. **Instruction bloat:** Stuffing domain SOPs (deployment runbooks, migration checklists, review rubrics) into the system prompt wastes tokens on every turn and causes context rot.
2. **Tool-schema bloat:** Connecting multiple MCP servers eagerly dumps 50–100+ JSON schemas (often **50,000+ tokens**) into the static prompt prefix, degrading tool selection accuracy and inflating every turn's uncached/cached input cost.

The **`agentskills.io`** standard solves instruction bloat via **three-stage progressive disclosure**:
1. **Discovery (Startup):** Parse only YAML frontmatter (`name` ≤ 64 chars, `description` ≤ 1024 chars; optional `license`, `compatibility`, `metadata`, `allowed-tools`) into a compact index in the prompt.
2. **Activation (On-Demand):** When task context matches a skill's `description`, load the full `SKILL.md` Markdown body into the active turn stream.
3. **Execution (On-Demand):** Read `./references/`, `./assets/`, or execute `./scripts/` only if invoked by the activated skill.

For tool schemas, Anthropic's **Tool Search + `defer_loading: true`** solves schema bloat while **preserving exact-prefix KV/prompt caching**:
- Deferred MCP tools are omitted from the initial static `tools` prefix; only core tools + a lightweight (~500-token) Tool Search utility sit in the cached prefix.
- When the model invokes Tool Search, matched tools enter the conversation history inline as `tool_reference` blocks at the **append-only tail**, leaving the byte-identical prefix cache untouched.
- Alternatively, **Code Execution with MCP** (and Pi/Freehand's shell-first model) exposes external integrations as CLI binaries or typed library wrappers inside the **Runner**, letting the model filter/loop over large payloads in code rather than stuffing raw MCP JSON responses into LLM context.

### 4.2 Cross-Harness Comparison: Skills, MCP, and KV-Cache Hygiene

| Harness | `SKILL.md` Support | MCP Loading & Discovery Pattern | KV / Prompt-Cache Prefix Strategy | Sharp Edge / Pitfall for Glade |
|---|---|---|---|---|
| **Claude Code** | Native `SKILL.md` progressive disclosure (`code.claude.com/docs/en/skills`) | Native `Tool Search` (`ENABLE_TOOL_SEARCH`) + `defer_loading: true` for MCP tools; on-demand server connection | Static system + core tools + search tool cached; `tool_reference` injected into tail without invalidating prefix | `defer_loading` is an Anthropic API extension; non-Anthropic/OpenAI-compat proxies often reject unknown `tools[].defer_loading` fields |
| **OpenAI Codex** | Native `SKILL.md` 3-stage progressive disclosure (`developers.openai.com/codex/skills`) | Static MCP tool schemas per session; `SKILL.md` teaches when/how to sequence MCP/CLI workflows | Strict `system → developer/AGENTS.md → static tools → append-only turns`; forbids mid-run tool mutation | Adding/removing MCP servers mid-**Phase** invalidates the prefix cache across stateless `/responses` calls |
| **OpenCode** | Native `SKILL.md` via built-in `skill` tool (`opencode.ai/docs/skills`) | MCP tools + ordered `(action, resource, effect)` permission rules + `.opencode/tools/` | Multi-breakpoint cache control (`system` / tools / history) | Forwarding provider-specific `defer_loading` through multi-model routers causes schema validation errors unless stripped/translated |
| **Pi (`pi-mono`)** | Compatible with `SKILL.md` directories (`~/.pi/agent/skills/`, `.pi/skills/`) | **Deliberately omits built-in MCP**; prefers CLI wrappers invoked via `bash` (zero idle schema tax) | Hard-frozen tool list + strict cache boundaries (`system → static tools → tail`) | Pure CLI-over-`bash` bypasses structured MCP auth/policy scopes unless wrapped at the **Runner** or **Inference Gateway** |

**Synthesis for Glade:** Glade's **Built-in Harness** should support **both** progressive mechanisms behind a model-neutral **Control Plane** abstraction:
1. **Universal `SKILL.md` (`agentskills.io`) progressive disclosure** across *all* providers (Index in static frozen prefix → full `SKILL.md` + `./references/` read on demand via tool/file read into tail).
2. **CLI-first + Lazy-MCP bridge inside the Built-in Harness:** Prefer thin CLI wrappers inside the **Runner** where tools already exist cleanly as binaries; where MCP servers are configured for a **Phase**, expose a **provider-agnostic `mcp_search` / `mcp_call` meta-tool** (or map to Anthropic's native `defer_loading: true` *only* when the **Inference Gateway** targets native Anthropic endpoints, stripping `defer_loading` on OpenAI/local routes). Crucially, **never mutate the static `tools` array mid-Phase**—discovered schemas or results must always land in the append-only tail so KV/prompt caches stay warm.

---

## 5. Concrete v0.1 Design Recommendations for Glade

### 5.1 Glade's **Built-in Harness** ("The Doctor") + **Profile Overlays**

Aligning [`GLOSSARY.md`](../../GLOSSARY.md) and [`AGENTS.md`](../../AGENTS.md) with *Freehand*, *Unhobbling*, and our baseline harness synthesis:

1. **Freehand-Minimal Default Core:**
   - **Static Prompt (~300–400 tokens):** Clear environment contract, **Phase** goal + scoped **Artifact** pointers, tool contract, and **Memory** rules. Zero prose effort boosters (`IMPORTANT`/`CRITICAL`), zero hardcoded CoT checklists, zero per-tool-call LLM reviewers.
   - **Minimal Core Toolset:** Start with `bash` (inside the sandboxed **Runner**), plus thin structured file primitives (`read`, `write`, `edit`) *only* where needed for deterministic permission/LSP hooks and **Profile Overlays**—keeping total idle tool tokens tiny.
   - **Agent-Managed Working Memory + Two-Speed Memory:** Within a **Run**/**Phase**, expose a workspace-local working memory/scratchpad file the agent can compact or checkpoint explicitly; across **Runs**, persist **Two-Speed Memory** (fast-capture scratchpads + consolidated long-term notes groomed by silent **Dreaming** **Runs**), injected as a **frozen session-start snapshot** so mid-**Run** writes never bust the prompt cache.
   - **Honest Resource Meter (Not Distorted Countdowns):** Append a factual, deterministic status line after each turn: `ctx_tokens / ctx_limit (%) | phase_cost_usd / phase_budget_usd | elapsed_s / wall_cap_s`. Never inject panicky fake scarcity warnings; let the **Control Plane** enforce hard caps deterministically outside the LLM.

2. **Immutable Prefix Layout (Prompt-Cache Invariant):**
   ```text
   [1. Static Built-in Harness Prompt (~350 tok)]
   [2. Static Core Tool Schemas (+ native defer_loading only on Anthropic)]
   [3. Frozen Profile Overlay (if active for model tier)]
   [4. Frozen Phase Artifacts + Frozen Memory Snapshot + SKILL.md Catalog (name + description)]
   ─────────────────────────────────── CACHE BOUNDARY ───────────────────────────────────
   [5. Append-only Turn History: tool calls, activated SKILL.md bodies, mcp_search refs, meter]
   ```

3. **Removable, Model-Scoped Profile Overlays (`Profile Overlay`):**
   Keep the **Built-in Harness** pure for frontier models, and attach declarative **Profile Overlays** keyed by model family/capability tier in the **Inference Gateway**:
   - **`overlay:weak-edit-fuzzy`**: Enables OpenCode-style cascading fuzzy string replacement (`Simple → LineTrimmed → WhitespaceNormalized → BlockAnchor`) for open-weight/smaller models that struggle with strict exact diffs or Codex `apply_patch` grammars.
   - **`overlay:structured-plan-nudge`**: Adds a lightweight initial plan/verify **Phase** scaffold for lower-tier models (the *Freehand* "crutch") that is automatically disabled when routing to frontier models.
   - **`overlay:strict-tool-guidance`**: Injects `tool_guidance` examples for models prone to malformed JSON/shell escaping.
   - Every **Profile Overlay** carries a `target_models` + `rationale` + `expiry_eval` header so `glade harness-audit` can test and delete it when upgrading models.

4. **Deterministic Control Plane & Runner Boundaries (Non-Editable Invariants):**
   - **Runner** isolation (microVM/container primary, optional local worktree+OS sandbox), ordered `allow`/`deny`/`ask` permission rules, secret redaction, hard token/cost/wall-clock ceilings, and **Gate** pause points live **100% outside the LLM** in the **Control Plane** and **Runner**.

### 5.2 Subtractive `harness-audit` Seam (v0.1)

Ship a lightweight CLI/CI check (`glade harness-audit`) modeled on Anthropic's `/claude-api harness-audit` and `/doctor prompt-audit`:
- **Static checks:** Flag system/overlay/skill files exceeding token budgets, blanket instruction boosters (`IMPORTANT`, `MUST`, `CRITICAL`, `ALWAYS`), mandatory per-tool-call LLM review hooks, rigid multi-hop delegation rules, or eager MCP servers loading >N schemas without deferral.
- **Ablation hook:** Run Inspect AI evals with vs. without a **Profile Overlay** (or `SKILL.md` pack) whenever the **Inference Gateway** promotes a new default model—auto-proposing removal PRs when the delta is zero or negative.

### 5.3 Clean v0.1 Trace & **SIM** Provenance Ledger Seam (Post-v0.1 *Harness²* Ready)

Glade does **not** need full autonomous *Propose–Probe–Compose* self-modification in v0.1—doing so prematurely adds complexity and cost. Instead, v0.1 must lay down **zero-regret structured telemetry and an append-only SIM ledger seam** so post-v0.1 *Harness²* / *Self-Harness* loops plug in cleanly without rewriting **Run State**:

1. **Structured Execution Trace Contract (per Run / Phase):**
   Emit normalized JSONL/OpenTelemetry trace spans linked to `run_id` and `phase_id`:
   - `harness_version` + `built_in_prompt_sha` + active `profile_overlay_ids[]` + activated `skill_ids[]`
   - `model_id` + `provider` + `inference_gateway_route`
   - `turn_metrics[]`: `input_tokens`, `cached_input_tokens` (cache hit rate), `output_tokens`, `cost_usd`, `latency_ms`
   - `failure_signals[]`: tool error codes, edit-mismatch retries, timeout/budget aborts, **Gate** rejections, and hidden Git tree diff refs (`refs/glade/...`).

2. **Minimal v0.1 `sim_ledger` Schema (SQLite / JSONL alongside Run State):**
   Every manual *or* automated change to a **Built-in Harness** prompt, **Profile Overlay**, **Workflow** template, or `SKILL.md` appends a **SIM** record:
   ```json
   {
     "entry_id": "sim_01J...",
     "created_at": "2026-12-13T00:00:00Z",
     "problem_cluster": "edit_whitespace_mismatch",
     "target_component": "profile_overlay:weak-edit-fuzzy",
     "patch_ref": "git:<commit_or_diff_sha>",
     "rationale": "Open-weight 32B model failed 28% of exact edits on indented TS files.",
     "provenance": {
       "source_model": "qwen-coder-32b",
       "benchmark_or_workflow": "swe-phase-impl",
       "harness_commit": "abc1234"
     },
     "predicted_delta": { "score": "+0.08", "cost_pct": "-0.10" },
     "observed_delta": { "score": "+0.11", "cost_pct": "-0.14", "cache_hit_rate": "0.84" },
     "status": "promoted | rejected | pruned",
     "regression_gate": "inspect-ai:core-v1 (pass)"
   }
   ```
   - **Why this pays off immediately in v0.1:** Even when humans or `glade harness-audit` tune overlays manually in v0.1, recording **rationale + provenance + observed delta + negative attempts** prevents regressions across model upgrades and makes post-v0.1 *Harness²* / **Dreaming** meta-optimization drop directly onto an existing data contract.

---

## 6. Best-Tool-First Evaluation & $5–$30/mo Infrastructure Fit

Evaluating engineering quality, security, and production fit *first*:
- **Architecture fit:** A minimal TypeScript/Rust **Built-in Harness** (Shell + thin file/LSP tools + `SKILL.md` loader + honest resource meter) backed by an event-sourced SQLite **Run State** + `sim_ledger` and container **Runners** represents the highest-leverage, most maintainable design in 2026. It avoids both heavyweight framework lock-in (LangGraph/70-tool monoliths) and unsafe zero-sandbox defaults.
- **Cost & resource impact against Glade's $5–$30/month cloud reference tier:**
  - **Zero extra infra services required in v0.1:** Both the progressive `SKILL.md` catalog, CLI/lazy MCP bridge, `harness-audit` static scanner, and `sim_ledger` (SQLite table + JSONL traces) run in-process inside the **Control Plane** on a single $5–$15/mo VPS alongside microVM/container **Runners**.
  - **Direct LLM token savings:** Combining *Freehand* minimalism (**-49% task cost**), *Unhobbling* (**eliminating +11% to +89% wasted-scaffold multipliers**), and prefix-cache-safe progressive `SKILL.md`/MCP loading (**avoiding 50k+ idle schema tokens**) dramatically stretches BYOK budgets—especially critical for users on modest cloud/API budgets.
  - **Budgeting post-v0.1 *Harness²* recursion:** Parallel *Propose–Probe–Compose* with budget $k > 1$ multiplies token spend by $\sim k\times$ during probing. Keeping *Propose–Probe–Compose* **opt-in and off by default in v0.1** (while collecting free production traces + **SIM** entries) respects the $5–$30/mo reference tier, reserving active probing for explicit offline eval runs or high-value **Workflows** with hard **Control Plane** cost caps.

---

## 7. References

1. **Freehand (Microsoft Research et al.):** Zezi Zeng et al., *Freehand: The Bitter Lesson Comes to Agent Harnesses* (Dec 2026) — https://arxiv.org/abs/2612.02442 | Code: https://github.com/microsoft/FreeHand
2. **Anthropic — Unhobbling Agent Harnesses:** Lance Martin, *Unhobbling Agent Harnesses* (Dec 8, 2026) — https://claude.dev/blog/unhobbling-agent-harnesses
3. **Anthropic — Harness Design & Context:** *Harness design for long-running application development* (Mar 2026) — https://www.anthropic.com/engineering/harness-design-long-running-apps
4. **Anthropic — Progressive Tool Loading & MCP:** *Introducing Advanced Tool Use on the Claude Developer Platform* (Nov 2025) — https://www.anthropic.com/engineering/advanced-tool-use | *Code Execution with MCP* (Nov 2025) — https://www.anthropic.com/engineering/code-execution-with-mcp
5. **Google Research — Harness²:** *Harness²: Recursive Agent Harnessing for an Open World* — https://arxiv.org/abs/2610.14224 | Code: https://github.com/google-research/harness2
6. **Google Cloud AI / DeepMind — Self-Improvement Memory (SIM):** *Self-Improvement Memory Enables Continual Recursive Self-Improvement* — https://arxiv.org/abs/2611.18856
7. **Self-Harness:** *Self-Harness: Harnesses That Improve Themselves* — https://arxiv.org/abs/2606.09498
8. **Agent Skills Open Standard:** *Agent Skills Specification* — https://agentskills.io and https://agentskills.io/specification
9. **Claude Code Docs (Skills & MCP):** https://code.claude.com/docs/en/skills | https://code.claude.com/docs/en/mcp
10. **OpenAI Codex (Skills & Loop Architecture):** https://developers.openai.com/codex/skills | *Unrolling the Codex agent loop* — https://openai.com/index/unrolling-the-codex-agent-loop/
11. **OpenCode (Skills & Docs):** https://opencode.ai/docs/skills | https://opencode.ai/docs
12. **Pi (`pi-mono`):** https://github.com/badlogic/pi-mono | Mario Zechner, *What I learned building an opinionated and minimal coding agent* — https://mariozechner.at/posts/2025-11-30-pi-coding-agent/ | https://pi.dev
