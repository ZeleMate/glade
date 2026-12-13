# Glade

**Glade** is a cloud-first (local-capable), general-purpose, always-on minimal-harness agent factory and control plane. It provides a durable, secure runtime where autonomous **Agents** and declarative **Workflows** run across open-source and frontier models (**BYOK** + dynamic routing) as well as officially sanctioned subscriptions (**BYOS** + **ACP**).

## Core Pillars

- **Always-On & Persistent Runtime ("The Hospital"):** Durable **Event Inbox**, **Timers** / heartbeats, **Two-Speed Memory + Dreaming** consolidation, deterministic **Gates** (deferred tool approvals & `lplan`-style alignment), and a quiet-by-default **Outbox** across **Channels**.
- **Minimal, Unhobbled Built-in Harness ("The Doctor"):** Inspired by *Freehand* (`arXiv:2612.02442`) and *Unhobbling Agent Harnesses*—shell execution, agent-managed **Memory**, honest resource meters, progressive Skills/MCP discovery, and removable **Profile Overlays**, with trace/ledger seams for **SIM / Harness²** self-improvement.
- **Model, Router & Harness Agnostic:** Provider-neutral **Inference Gateway** compatible with NVIDIA **NeMo Switchyard**, OpenRouter, open-weight API providers, local inference, and sanctioned **Subscription Harness Adapters** (Claude Code, Codex, ACP).
- **Security & Isolation First:** Sandboxed cloud/local **Runners**, deny-by-default network egress, credential-injecting proxies, and deterministic outside-the-LLM budgets and circuit breakers.

## Status

Currently in the **Wayfinding & Architecture Specification** phase. See the repository's [GitHub Issues](https://github.com/ZeleMate/glade/issues) (`wayfinder:map`) for the live decision map, research streams, and open design tickets.

## Key Documents

- [GLOSSARY.md](./GLOSSARY.md) — Canonical domain vocabulary for Glade.
- [AGENTS.md](./AGENTS.md) — Standing constraints and Wayfinder issue-tracker conventions.
- [SECURITY.md](./SECURITY.md) — Vulnerability reporting and security architecture posture.
- `docs/research/` — Primary-source research syntheses (on `research/*` branches during wayfinding).
- `docs/adr/` — Architecture Decision Records (created as hard-to-reverse decisions lock).
