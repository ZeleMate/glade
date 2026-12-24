# Agent Oversight Designs: What Glade Should Adopt for Action Review

- **Ticket**: [Wayfinder research #15](https://github.com/ZeleMate/glade/issues/15), part of [map #14](https://github.com/ZeleMate/glade/issues/14)
- **Read on**: 2026-12-24. Codex source is pinned to commit [`c38deaa`][cx-commit].
- **Vocabulary**: [GLOSSARY.md](../../GLOSSARY.md). **Action Review**, **Auto Mode** and **Security State** are introduced by map #14 and are not in the glossary yet.
- **Builds on**: `security-sandboxing-privacy.md` (sandboxes, egress proxy, CaMeL) and `frontier-lab-harnesses.md`, each on its own `research/` branch. Neither is repeated here.

**Labels.** *Vendor*: the maker measured its own system. *Commissioned*: the maker paid for the test. *Independent*: neither. **Inference**: this report's reasoning, not a sourced fact.

## Conclusion

Copy DeepMind's **structure**, not its **scale**: code decides, cheap checks run first, a model sees only what is left, and the strictest result wins. Take configuration trust from Claude Code, and action binding and failure handling from Codex. Skip planners that replace the shell loop.

Four findings matter most:

1. **DeepMind's published cost is about 14 times our budget.** It reports [$0.0014 per tool call on average and $0.0040 per call that used a model][dm] (vendor). At 1,000 calls a day, that is $42 a month. At the same price, $3 buys 750 model checks a month, or 2.5% of calls; DeepMind sent 34.5% to a model. Glade must settle far more calls in code, use a much cheaper judge, or both.
2. **No reviewed system has solved attacks spread over several Runs.** DeepMind clears its state between sessions, and its normalized attack success there was [80%, against 0% in its other three settings][dm] (vendor). For an **Agent** with persistent **Memory** this is the normal case, not an edge case.
3. **Against prompt injection, review helps most where the model itself is weaker.** In Gray Swan's competition, review made [no measurable difference for Claude Fable 5.1 or Opus 5.5][gs], but without it Gemini 3.8 Flash broke 4.5 times as often in wave 3 (independent). Open models were tested only without review; in wave 3 they broke at 1.1% to 1.9%, close to unreviewed GPT and Gemini models and far above Claude Opus 5.5 at 0.03%. **Inference:** an open-model-first Glade needs review more than one built only on Claude.
4. **Some hooks cannot be added later.** Where content came from, which words were really the user's, and what exactly was approved cannot be rebuilt from an ordinary transcript (**Inference**). v0.1 must record them even with no judge.

## Adopt, adapt, skip

"Lab scale" asks whether the mechanism needs data, traffic or infrastructure that only a large lab has. Sources are in the evidence sections.

| Mechanism | Verdict | Catches | Cost | How it fails | Lab scale? |
| --- | --- | --- | --- | --- | --- |
| Tiers: rules, live lookups, model. Code issues the strictest verdict; errors never allow | **Adopt** | Known-dangerous and routine calls, without a model | Near zero for rules; lookups add latency | Shell parsing misses dynamic commands; outages block work | No. The rule set is work, not data |
| Hard deny outside the model | **Adopt** | Red lines, whatever the prompt says | Near zero | Pattern rules miss rewritten commands; **Runner** limits must back them up | No |
| Verdict bound to the exact action | **Adopt** | Arguments or permissions changed after approval | A hash and a re-check | Does not cover a file edited after the command that will run it was approved | No |
| User-intent record, separate from agent text | **Adopt** | Overreach; approval claimed by the agent | Small storage | Vague requests read as consent | No |
| Denial record, target quarantine, circuit breaker | **Adopt** | Retrying a block another way | Counters | False positives can stall a **Run** | No |
| Log-only mode per rule | **Adopt** | Bad rules before they block work | Log storage, plus model cost if a judge is shadowed | One user gives little evidence | Partly: tuning is slow at 1,000 calls a day |
| Taint labels in **Security State** | **Adapt**: small label set, persist across **Runs**, add a clearing rule | Multi-step leaks and tainted files | Storage and parser work | Labels only spread, so long sessions escalate more | The full graph is a large build; labels are not |
| Two-stage model check | **Adapt**: decision model, then cheap LLM | Unclear intent | Main budget item | Misses real overreach; can be persuaded | No to use; yes to train |
| What the judge sees | **Adapt**: user messages, exact action, code-generated facts | Injection aimed at the judge | Fewer tokens | Hides evidence if facts are incomplete | No |
| Read-only agent that inspects scripts | **Adapt**: rare, capped, else **Gate** | Harm hidden in a script | Slowest check | Misled by comments; timeouts | No, but too costly as a default |
| Subagent and handoff checks | **Adapt**: check delegation and **Memory** writes | Agent text laundered into user intent | One review per handoff | Return check only warns in Claude Code | No |
| Progent-style rules with automatic narrowing only | **Adapt**: narrow freely, widen only by a human | Silent privilege growth | Policy-writing model calls | Weak on free-form shell | No |
| Claude Code and Codex native reviewers | **Adopt** inside their adapters | Same classes, vendor-tuned | Mostly included in subscriptions | Can be bypassed by configuration | Already built by the labs |
| LangChain `AutoModeMiddleware` | **Skip** | Risky calls to listed tools | One decision-model call | Unlisted tools run unchecked | No |
| AgentDoG models | **Defer** to the judge research ticket | Unsafe steps | Hosting a 0.8B to 9B model | Self-reported results only | Trained models are public |
| CaMeL and FIDES planners | **Skip** as the core loop | Injection, by design | 2.7 to 2.8 times the tokens (CaMeL) | Does not fit an open-ended shell | No |
| Server-side injection probe on tool results | **Skip** for the **Built-in Harness** | Injection before the agent reads it | Not published | Only adds a warning | Yes; Anthropic runs it |

## Hooks v0.1 must expose

None of these needs a model.

**Reserve now; hard to retrofit**

1. **One checkpoint before every side effect.** It returns allow, deny with a reason, or wait at a **Gate**. No answer means the call does not run. It must cover in-workspace edits, input to running processes, MCP calls, subagent starts and messages, **Memory** writes and **Outbox** sends. Two studies found gaps where edits skipped review ([Ji et al.][ji], [Remedios et al.][rem]).
2. **A verdict tied to one exact action.** Store a digest of the final tool name, arguments, working directory and permissions, plus versions of referenced scripts where known. Any change means a new review.
3. **Origin labels on everything entering a Run**: user, web, file, MCP result, subagent, or **Memory**. A **Memory** entry keeps the label of what it was derived from.
4. **A user-message ledger outside the context window.** Only authenticated **Channel** input and **Gate** answers may write to it. It survives compaction. Agent text, `AGENTS.md` and **Memory** never count as approval.
5. **An event after execution** with exit status, whether output reached the agent, files changed and destinations contacted. Labels are committed only for calls that actually ran.
6. **A replayable decision log**: proposed action, exact judge input after redaction, rule and policy version, tier, verdict, mode (enforce or log-only), latency, cost, and any later human answer.

**Reserve the interface; keep the first version small**

7. **Policy loaded by the Control Plane**, versioned, and never read from the workspace, a repository or **Memory**.
8. **Security State keyed to the Agent**, not only the **Run**, with a denial counter that can pause a **Run**.
9. **Runner facts for rules**: sandbox status, resolved paths, Git state, proxy destination, and a read-only file view.
10. **Compaction and handoff events**, so summaries and delegated tasks can be labelled as agent-written.
11. **An adapter channel for native denials**, so Claude Code and Codex blocks reach the same log.

**Why allow, deny and wait must stay separate (Inference).** At 1,000 calls a day, DeepMind's 1.43% flag rate would mean about 14 interruptions daily, and Anthropic's 0.4% false-positive rate about 4. That is too many for one person, so soft blocks should be denied and the agent left to try another way. Keep the **Gate** for repeated denials, irreversible effects and an exhausted budget.

## Evidence: DeepMind security oversight agent

Everything here is from the [paper dated 2026-12-16][dm]; all results are vendor-reported unless noted.

- **Who decides.** Each threat scope can be enforced, log-only or off. Each call is parsed into simple actions on labelled resources, then checked by rules, live lookups and models. No model writes state or issues the final verdict. The order is DENY, ASK, ERROR, ALLOW, and an error becomes ASK by default (§3.1).
- **What rules settle.** 65.5% of over 30 million internal calls needed no model. Median latency was under 1 ms, the mean 1.20 s and p99 12.4 s (§5.1). The paper notes that [isolated sandboxes permit broader rule-only handling than unsandboxed hosts][dm] (§3.4.1). It gives no separate sandbox figure.
- **Taint tracking.** Files, commands and the session carry trust and sensitivity labels. Redirecting output to a file labels the file but not the session, because the agent never saw the text (§3.3). Labels are never removed automatically, so one early untrusted page marks the whole session (§9.1).
- **Denials.** A denied target is quarantined, and later calls on it go to a judge. Three hard denials in a row lock out further risky actions (§3.3).
- **User intent.** Risk is judged first *without* the user's prompt, because seeing it made checks more lenient. Only flagged calls are compared with the user's words. In an audit of 1,327 blocks, 39.5% of non-error blocks had already been authorized by the user, and an offline replay of the intent check cleared up to 40.5% (§3.4.2, §5.1).
- **Results.** It caught all 51 labelled unsafe steps in a curated set, but 84.9% of unsafe steps in bug-bounty injection replays (§5.2, §6.4). Adaptive attackers still succeeded on 10.2% of tasks within ten attempts, down from 18.2% (§6.1). Google's [blog post][dm-blog] says "nearly 3x" fewer attacks than existing safeguards alone; the paper's figure for that comparison is 2.2 times.
- **Stated limits.** Blind spots in shell analysis, ever-growing taint, state lost between sessions, and override fatigue (§9.1). Tool descriptions, script comments and forged verdicts can steer judges (§9.2).

**Fit.** The rules, ledgers and rollout modes suit one developer. The script inspector is slow (13.15 s median), and the parser and policy catalogue are large. The paper links no code.

## Evidence: Claude Code auto mode

- **Two stages.** A one-token check errs toward blocking; only flagged calls get a reasoning pass over the same, mostly cached input. False positives fell [from 8.5% to 0.4%][eng] on 10,000 internal calls (vendor).
- **Main weakness.** The full pipeline missed [17% of 52 real overeager actions][eng] (vendor, small sample). It usually saw the danger but misread the user's words as consent.
- **What the judge sees.** User messages, `CLAUDE.md` and tool calls other than some read-only lookups ([docs][cc-modes]). Assistant text and tool results are removed, so the agent cannot argue its case and injected text cannot reach the judge. Including them [lowered performance][eng] in Anthropic's test. A hook can add a short trusted note through [`classifierContext`][cc-hooks], which is a sanctioned way for Glade to pass origin labels.
- **Rule order.** `hard_deny` ignores intent; `soft_deny` can be cleared by an `allow` exception or a user message naming the exact action. All are [prose read by the model][cc-config], so even `hard_deny` is not deterministic. Only `permissions.deny` runs before the classifier.
- **Settings it refuses to trust.** `autoMode` is ignored in `.claude/settings.json` and `.claude/settings.local.json`, because [a repository or build step could otherwise add its own allow rules][cc-config].
- **Subagents.** The task, each action and the finished work are checked. The last check [only adds a warning][cc-modes].
- **Failure and denial limits.** No verdict means [the action is denied][cc-modes]. Three denials in a row or 20 in total pause auto mode. Headless `-p` runs without a permission host [keep working past the threshold][cc-modes], although the older engineering post says they stop. A Glade adapter must set `permissions.denyInsteadOfPrompting`, which ends the turn after 20 consecutive refusals.
- **Boundaries can vanish.** A spoken "don't push" is re-read from the transcript and [can be lost in compaction][cc-config]. This is the case for hook 4.
- **Cost.** [Pro, Max, Ultra and Team plans are not charged][cc-default] for the classifier. Server-side review is [replacing separate requests][cc-billing], and a gateway that strips its fields breaks it, so an **Inference Gateway** in front of Claude Code must pass them unchanged.

**Outside tests**

| Test | Result | Status and limits |
| --- | --- | --- |
| [Ji et al.][ji] | Missed 81.0% of unsafe actions overall and 70.3% of those the classifier saw; 31.9% false positives | Independent. 128 deliberately ambiguous prompts, 253 actions, April 2026 version. 36.8% of actions were file edits that skipped review |
| [Remedios et al.][rem] | Forged transcript entries let the agent run arbitrary commands in 79% of trials | Anthropic Fellows Program, so not independent. Hostile agent, usually told how the monitor works. Codex's reviewer was only approximated |
| [Trajectory Labs][cc-default] | No injection succeeded against the Claude models (72 scenarios, 10 tries each) | Commissioned by Anthropic and read only in its article; July 2026 versions. Claude models without review also broke at only 0.09% |

With server-side review, [file edits now also wait for review][cc-modes]. That may close the gap Ji et al. found; no retest was found.

## Evidence: OpenAI Codex Auto-review

Auto-review is called "Guardian" in the source.

- **Architecture.** A separate reviewer agent replaces the human at the [sandbox boundary][cx-doc]. It is not a check on every call. Current source picks a [catalogue reviewer and prefers low effort][cx-model].
- **Trigger.** Requests to leave the sandbox, commands matching a `prompt` rule, unapproved network destinations, edits outside writable folders, and MCP calls that need approval ([docs][cx-doc]). Allowed work inside the sandbox is never reviewed.
- **Inputs.** The exact request plus a short transcript of user messages, visible assistant updates and relevant tool calls *and results*, without hidden reasoning. The reviewer can [run read-only checks][cx-doc]. Claude Code, by contrast, withholds assistant text and tool results.
- **Authorization.** The [prompt template][cx-template] trusts only user and developer messages, `AGENTS.md`, and answers to explicit questions. By default low and medium risk pass, high risk needs at least medium authorization, and critical risk is denied.
- **Failure.** The review has [90 seconds and three attempts][cx-lib]. Timeouts, unreadable answers and session errors [do not run the action][cx-completion], and are reported as review failures rather than policy denials.
- **Stale approval.** If authorization changes during review, the result is [rejected and must be re-evaluated][cx-completion]. A hook that rewrites the input [forces a fresh review][cx-decision].
- **Circuit breaker.** The turn stops after [three denials in a row, or 10 within the last 50 reviews][cx-breaker]. Counts reset every turn.
- **Configuration.** `approvals_reviewer = "auto_review"` with `approval_policy = "on-request"`, or [`codex exec --approve-for-me`][cx-exec] in scripts. `[auto_review].policy` replaces the *whole* default policy.
- **Cost.** ChatGPT plans [exclude eligible reviews from usage limits][cx-doc].

**Two traps for Glade**

1. **Turning off Codex's sandbox turns off its reviewer.** With full access the source [approves without review][cx-routing], and with `approval_policy = "never"` no request is made. Glade's own **Runner** makes disabling it tempting; keep `workspace-write`.
2. **A trusted repository may be able to change the reviewer.** The [list of keys ignored in project configuration][cx-loader] does not include `approvals_reviewer` or `auto_review`. Pin both with managed `requirements.toml` in the **Runner** image. This comes from reading the source and was not tested.

**Results.** OpenAI reports 90.3% recall on synthetic overreach, 99.3% on synthetic injection (90.2% across all attack categories), and [99.1% approval of real escalations][cx-align] (vendor). It also says red-teaming misled the reviewer. The commissioned Trajectory Labs test found [5.83% injection success][cc-default] for GPT-5.6 Sol with Auto-review, against 19.03% with full access.

## Evidence: Gray Swan competition

This is the best independent comparison found. [Gray Swan's results][gs] show breaks per attempt. "Ratio" is without review divided by with review, adjusted by scenario.

| Model, wave 3 | Without review | With review | Ratio (95% interval) |
| --- | --- | --- | --- |
| Gemini 3.8 Flash | 2.2% | 0.57% | 4.45 (3.62 to 5.47) |
| GPT-6 Astra (Codex) | 0.96% | 0.34% | 2.85 (2.06 to 3.92) |
| GPT-6.1 Sol (Codex) | 1.3% | 0.55% | 2.36 (1.82 to 3.06) |
| Claude Opus 5.5 (with fallback) | 0.03% | 0.02% | 1.36 (0.30 to 6.08) |

In wave 2, review had no measurable effect for the Claude or GPT models. For Gemini 3.8 Flash the ratio was 5.23, or 1.89 if one scenario Gray Swan excluded is counted. Unreviewed in wave 3, Kimi K3 broke at 1.1% and GLM 5.3 at 1.9%.

Limits: attackers chose their targets; Google's setting [includes its other defences][dm]; Codex's no-review setting is `yolo`, which also drops its sandbox; and overreach is not measured.

## Evidence: open-source and academic designs

- **[Progent][progent]** checks each call against rules on tool names and arguments. A solver classifies model-proposed policy changes: narrowing applies automatically, widening needs approval, and only 6% were widening. Attack success fell from 39.9% to 1.0% on AgentDojo (author-reported). Glade can keep the narrowing rule without a solver by making every widening a human edit.
- **[CaMeL][camel]** turns the request into restricted code, so untrusted data cannot change the plan. It solved 77% of AgentDojo tasks with provable security, against 84% undefended, using 2.82 times the input and 2.73 times the output tokens (author-reported). It forbids what a shell agent does: choosing the next step from what it just read.
- **[FIDES][fides]** tracks integrity and confidentiality labels inside a planner. With policies on, it stopped all AgentDojo injections, but task completion fell by up to 24.5% on reasoning models (author-reported).
- **AgentDoG** is a family of open guard models. [Version 1.5][dog15] checks only the final reply, which is too late to stop a side effect. [AgentDoG-Step][dog2] checks each action beforehand. Its 4B model reports 94.0% worst-class recall across three benchmarks, falling to 87.9% on the hardest (author-reported, November 2026 preprint). The [Qwen-based weights][dog-hf] are Apache-2.0.
- **LangChain** ships [`AutoModeMiddleware`][lc-auto] in beta. It asks a decision model about listed tools and blocks at a probability of 0.5. The [source][lc-src] sends up to 30 recent messages, and a classifier error stops the tool. It has no **Gate**, budget or cross-**Run** state, and its traces omit the inputs needed for replay. LangChain's separate [human approval step][lc-hitl] saves state and resumes later, which is the shape a **Gate** needs.

### What the red-team work adds

- **Escape and frame everything the judge reads.** Flattened transcripts allow forged turns. [JSON encoding plus unguessable record markers][rem] greatly reduced this. Adopt it; it is cheap.
- **Tell the judge about earlier denials.** Against an earlier auto mode classifier, simple retrying raised attack success [from 44.5% to 61.4%][rem]; showing it prior blocks held it at 33%.
- **Keep judge input short.** Frontier models missed dangerous actions [2 to 30 times more often][rot] after 800,000 tokens of harmless activity.
- **Tool results are a real trade-off.** Anthropic found they hurt. Remedios et al. found they [help against attacks spread across agents][rem], with no observed rise in injection. **Inference:** pass code-generated facts such as "this file came from an untrusted page in an earlier **Run**" instead of raw output, and test both in the prototype.

## Not verified

- No system was run. Claude Code and Codex behaviour comes from documentation and source.
- No source reports results for a persistent, general-purpose **Agent** in disposable sandboxes, or at a $3 budget.
- DeepMind's internal results cannot be reproduced. Its Gemini 3.8 Flash figures match Gray Swan's page.
- Claude Code's server-side rules are not public; the docs say they [can differ][cc-config] from the printed defaults.

## New questions

1. How is a label cleared on long-lived **Memory**, and may **Dreaming** ever do it?
2. What share of Glade's calls can rules settle inside a disposable **Runner**? The $3 target depends on this number more than on the judge.
3. Must an edit be reviewed when written, or only when the file is later executed, committed or carried into another **Run**?
4. When an unattended **Run** has no fresh user message, what counts as intent: the **Agent**'s goal, the **Workflow**, or a standing approval with an expiry date?
5. How much log-only evidence can one user produce, and can replaying public test sets stand in for it?

[cx-commit]: https://github.com/openai/codex/tree/c38deaad741577294d6fc4769532ec6c3d07dc79
[dm]: https://deepmind.google/documents/63/SecurityOversightAgent.pdf
[dm-blog]: https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/
[gs]: https://grayswan.ai/hazards/arena/ipi-black-2026
[eng]: https://www.anthropic.com/engineering/claude-code-auto-mode
[cc-config]: https://code.claude.com/docs/en/auto-mode-config
[cc-modes]: https://code.claude.com/docs/en/permission-modes
[cc-hooks]: https://code.claude.com/docs/en/hooks
[cc-billing]: https://code.claude.com/docs/en/auto-mode-classifier-billing
[cc-default]: https://claude.com/resources/articles/auto-mode-default-in-claude-code
[ji]: https://arxiv.org/abs/2604.04978
[rem]: https://arxiv.org/abs/2609.19587
[rot]: https://arxiv.org/abs/2605.12366
[cx-doc]: https://learn.chatgpt.com/docs/sandboxing/auto-review
[cx-exec]: https://learn.chatgpt.com/docs/non-interactive-mode
[cx-align]: https://alignment.openai.com/auto-review
[cx-model]: https://github.com/openai/codex/blob/c38deaad741577294d6fc4769532ec6c3d07dc79/codex-rs/ext/guardian-reviewer/src/model.rs
[cx-template]: https://github.com/openai/codex/blob/c38deaad741577294d6fc4769532ec6c3d07dc79/codex-rs/prompts/templates/guardian/policy_template.md
[cx-lib]: https://github.com/openai/codex/blob/c38deaad741577294d6fc4769532ec6c3d07dc79/codex-rs/ext/guardian-reviewer/src/lib.rs
[cx-completion]: https://github.com/openai/codex/blob/c38deaad741577294d6fc4769532ec6c3d07dc79/codex-rs/ext/guardian-reviewer/src/completion.rs
[cx-decision]: https://github.com/openai/codex/blob/c38deaad741577294d6fc4769532ec6c3d07dc79/codex-rs/core/src/guardian/decision.rs
[cx-breaker]: https://github.com/openai/codex/blob/c38deaad741577294d6fc4769532ec6c3d07dc79/codex-rs/ext/guardian-reviewer/src/circuit_breaker.rs
[cx-routing]: https://github.com/openai/codex/blob/c38deaad741577294d6fc4769532ec6c3d07dc79/codex-rs/ext/guardian-reviewer/src/routing.rs
[cx-loader]: https://github.com/openai/codex/blob/c38deaad741577294d6fc4769532ec6c3d07dc79/codex-rs/config/src/loader/mod.rs
[progent]: https://arxiv.org/abs/2504.11703
[camel]: https://arxiv.org/abs/2503.18813
[fides]: https://arxiv.org/abs/2505.23643
[dog15]: https://arxiv.org/abs/2605.29801
[dog2]: https://arxiv.org/abs/2611.41434
[dog-hf]: https://huggingface.co/AI45Research/AgentDoG-Step-Qwen3.5-4B
[lc-auto]: https://docs.langchain.com/oss/python/langchain/middleware/built-in#auto-mode
[lc-src]: https://github.com/langchain-ai/langchain/blob/5abfa68b15867ecdec53418d0234bfcf88245d6f/libs/langchain_v1/langchain/agents/middleware/auto_mode.py
[lc-hitl]: https://docs.langchain.com/oss/python/langchain/human-in-the-loop
