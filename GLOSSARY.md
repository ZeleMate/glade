# Glade

A cloud-first, general-purpose, always-on minimal-harness agent factory and control plane supporting open-source and frontier models via BYOK and strictly sanctioned BYOS.

## Language

**Control Plane**:
The durable, always-on runtime ("The Hospital") owning the **Event Inbox**, **Timers**, **Memory**, **Gates**, **Outbox**, **Workflows**, and **Inference Gateway**.
_Avoid_: Orchestrator, master prompt, chat loop

**Agent**:
A persistent autonomous identity with a goal, **Memory**, policy, and **Channels** that sleeps at zero tokens between discrete **Runs**.
_Avoid_: Bot, assistant, thread

**Event Inbox**:
The durable queue receiving external webhooks, **Channel** messages, and **Timer** wakeups for an **Agent**.
_Avoid_: Prompt queue, chat history

**Timer**:
A scheduled wakeup or recurring heartbeat that prompts an **Agent** to check goals, run **Dreaming**, or resume a **Run**.
_Avoid_: Cron script, polling loop

**Memory**:
A persistent, cross-session knowledge store separated into fast-capture scratchpads and consolidated long-term notes outside individual **Run** transcripts.
_Avoid_: Context window, transcript

**Dreaming**:
A scheduled, silent background **Run** that reviews recent traces and scratchpads, resolves contradictions, prunes stale entries, and compacts **Memory**.
_Avoid_: Compaction, summarization hook

**Outbox**:
A paced egress boundary that batches and filters outgoing **Agent** messages to **Channels** so **Agents** stay quiet by default and surface only milestones or blockers.
_Avoid_: Streaming log, chat dump

**Built-in Harness**:
Glade's minimal, unhobbled inner-loop runtime ("The Doctor")—providing shell execution, agent-managed **Memory**, an honest resource meter, and progressive Skills/MCP discovery—used as an **Executor** for direct BYOK model APIs.
_Avoid_: Control Plane, heavy framework

**Profile Overlay**:
An optional, removable, model-scoped guardrail or tool-affordance layer applied on top of the **Built-in Harness** for weaker or specialized models.
_Avoid_: Hardcoded prompt, permanent scaffolding

**Executor**:
A pluggable execution backend for a **Run** or **Phase**, implemented as either the **Built-in Harness** (BYOK) or a **Subscription Harness Adapter** (BYOS or ACP).
_Avoid_: Provider, model, runner

**Subscription Harness Adapter**:
An **Executor** that drives a user's officially authenticated subscription CLI or ACP server (such as Claude Code, Codex, or Antigravity) through sanctioned interfaces only.
_Avoid_: Scraper, token wrapper

**Runner**:
A pluggable execution sandbox (cloud microVM/container primary, optional local runner for local BYOS or private models) mediating workspace access, network egress policy, and credential injection for an **Executor**.
_Avoid_: Host, machine

**Inference Gateway**:
A provider-neutral, OpenAI/Anthropic-compatible router carrying stage, task, budget, and privacy-tier metadata across dynamic model routers (such as NeMo Switchyard), OpenRouter, direct BYOK APIs, and local endpoints.
_Avoid_: SDK wrapper, hardcoded endpoint

**Workflow**:
A version-controlled declarative specification defining multi-stage **Phases**, explicit **Artifact** visibility, **Gates**, **Executor** routing, and bounded backward transitions executed inside the **Control Plane**.
_Avoid_: Prompt chain, script

**Phase**:
A bounded stage inside a **Workflow** executed by an **Executor** in a fresh (or explicitly resumed) context window with scoped **Artifacts**.
_Avoid_: Chat, mega-prompt

**Artifact**:
A versioned file (Markdown or structured JSON) produced by a **Phase** or **Run** and selectively passed downstream or surfaced at a **Gate**.
_Avoid_: Transcript, chat log

**Gate**:
A pause point, always opened by deterministic rules, that unifies alignment checkpoints, deferred high-risk tool approvals, and verification checks before a **Run** or **Workflow** advances. It is resolved by a human, an automated check, or, under **Auto Mode**, **Action Review**.
_Avoid_: Blocker, per-turn popup

**Auto Mode**:
A policy that lets **Action Review** resolve eligible **Gates** in place of a human, without ever overriding a hard deny, budget, or **Runner** limit.
_Avoid_: Bypass mode, YOLO mode, unattended mode

**Action Review**:
The check of a proposed tool call before it runs, ending in exactly one of allow, deny, or wait at a **Gate**.
_Avoid_: Classifier, guardrail, monitor, supervisor agent

**Security State**:
The record, kept outside any context window, of untrusted inputs, sensitive reads, and past denials that **Action Review** relies on.
_Avoid_: Memory, Run State, audit log, provenance ledger

**Run**:
A single discrete wake-to-sleep execution of an **Agent** or **Workflow**, tracked by its **Run State** and scoped **Artifacts**.
_Avoid_: Session, thread

**Run State**:
The crash-resilient, machine-readable record of a **Run**'s active **Phase** or trigger, statuses, session references, approval history, and budget usage.
_Avoid_: Memory, context window

**Channel**:
A multi-surface ingress and egress adapter (Web UI, CLI, webhooks, chat apps) feeding the **Event Inbox** and draining the **Outbox**.
_Avoid_: Frontend, notification
