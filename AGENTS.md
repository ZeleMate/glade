# Agent Instructions

## Vocabulary

Read [GLOSSARY.md](./GLOSSARY.md) before designing, writing specs, or naming concepts. Use canonical terms consistently and challenge fuzzy synonyms.

## Issue Tracker

This repository uses **GitHub Issues** (`ZeleMate/glade`) via the `gh` CLI as its Wayfinder tracker:

- **Wayfinder map**: labelled `wayfinder:map`.
- **Wayfinder child tickets**: linked as GitHub sub-issues of the map, labelled with `wayfinder:research`, `wayfinder:grilling`, `wayfinder:prototype`, or `wayfinder:task`.
- **Blocking dependencies**: use GitHub's native issue dependencies (`blocked_by`).
- **Research outputs**: saved in `docs/research/<topic>.md` on throwaway `research/<name>` branches (pushed, no PR) unless explicitly promoted to `main`.
- **ADRs**: saved in `docs/adr/NNNN-<slug>.md` only for hard-to-reverse, non-obvious trade-offs.

## Standing Constraints

1. **Best tool for the job first**: Evaluate libraries, frameworks, sandbox runtimes, and providers on engineering quality, professionalism, security, modernity, and production fit *first*. Once the best tool is identified, evaluate its cost against our \$5–\$30/month cloud infrastructure reference tier and explicitly flag whenever expanding the budget is warranted.
2. **Minimal, unhobbled harness by default**: Keep our **Built-in Harness** Freehand-minimal (shell, agent-managed **Memory**, honest resource meter, progressive Skills/MCP discovery) with optional, removable **Profile Overlays** for weaker models. Enforce security and budgets deterministically outside the LLM, and design clean trace/ledger seams from v0.1 for subtractive `harness-audit` and post-v0.1 **SIM / Harness²** recursive self-improvement.
3. **Always-on & persistent core**: Build on the five always-on primitives (**Event Inbox**, **Timers**, **Memory**, **Gates** / deferred approvals, **Outbox**), LangChain's "Doctor vs. Hospital" separation, heartbeats, and **Two-Speed Memory + Dreaming** in v0.1 core—unified with declarative multi-phase **Workflows**.
4. **Cloud-first, local-capable**: Design the **Control Plane** and primary **Runners** for cloud-first always-on operation, while supporting an optional local **Runner** behind the same contract for local BYOS subscriptions and private models.
5. **Strictly sanctioned BYOS + BYOK**: Support both BYOK (open-source-model-first + Switchyard-compatible routing) and **Subscription Harness Adapters** (Claude Code, Codex, Antigravity, ACP) using official sanctioned interfaces only—never unofficial token extraction or ToS workarounds.
6. **Public-from-day-1 security hygiene**: Never commit secrets, API keys, private URLs, personal emails, or internal environment paths to git, issues, or research docs. Run `gitleaks` before pushing.
7. **Repo template baseline (`ZeleMate/repo-template`)**: Once the TypeScript + Rust stack split and template answers are locked in their dedicated grilling ticket, adopt `ZeleMate/repo-template` (CI, SHA-pinned security scanning, OWASP LLM/Agentic Top 10 threat model, `docs/agent-policy.md`, and Inspect AI evals) while preserving `GLOSSARY.md`, `AGENTS.md`, `docs/adr/`, and Wayfinder history.
