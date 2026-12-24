# Action Review judge models

Research for [#16](https://github.com/ZeleMate/glade/issues/16), part of map [#14](https://github.com/ZeleMate/glade/issues/14). Sources read up to 2026-12-24. No paid inference was run, so every accuracy figure below is someone else's measurement.

## Recommendation

1. **Make GPT-6 Luna the first candidate for the judge that can approve a call.** It has the best independently measured balance on tool calls and costs $0.10/$0.50 per million tokens. It still missed 12.75% of unsafe calls, so test it on Glade's own calls before it approves anything. Keep Claude Haiku 5.5 as the stricter alternative at the same price.
2. **Test `pplx-decider-v1.3` first as the fast decision model**, with Gemini Decision 2 and Jev 1.16 as comparisons. Run it in shadow mode at first: it may send a call to the judge or to a Gate, but may not approve one.
3. **Do not treat "confidently safe" from a decision model as approval yet.** At default thresholds, Jev 1.14 passed 54.5% of unsafe tool calls in the one independent test on this exact task. Approval needs a threshold fitted on Glade's own labelled calls.
4. **Private work waits at a Gate by default.** Open-weight judges on an optional local Runner are possible, but unproven.
5. **Under $3/month is feasible only if deterministic rules settle about half the calls** and prompts stay short. The decision tier mainly buys latency and a second signal. It saves money only if few calls escalate.

### Shortlist

"FNR" is the share of unsafe calls passed; "FPR" is the share of safe calls held.

| Role | Model | Why | Main reason for doubt |
| --- | --- | --- | --- |
| Judge, first choice | GPT-6 Luna | Tool calls: 12.75% FNR, 14.11% FPR, best macro-F1 in an [independent comparison][judges] | Still passes about one unsafe call in eight; no dated snapshot documented |
| Judge, stricter | Claude Haiku 5.5 | Lowest tool-call FNR there, 9.33%; same price | 22.18% FPR, so more calls held |
| Judge, challenger | DeepSeek V4.1 Flash on a zero-retention host | Open weights, cheaper, good [step-level result][agentdog] | Measured by authors of a rival model; exact build unclear |
| Decision model, test first | `pplx-decider-v1.3` | $0.02/M, versioned ID, Apache-2.0 weights; strong on command safety and indirect injection in a [rival vendor's test][jina] | No independent tool-call FNR; hosted zero retention needs an agreement |
| Decision model, comparison | Gemini Decision 2 | Its predecessor led the closed decision models on tool-call and command safety in the same test | Version 2 has no published safety result; $0.10/M, no caching |
| Decision model, control | Jev 1.16, pinned | Most studied family; 24-month version lifetime | 54.5% tool-call FNR in 1.14; 1.16 gains are vendor claims |
| Private work, optional local Runner | D3-Mini or `pplx-decider-flash`; AgentDoG-Step 4B as a slower judge | Apache-2.0 weights | D3-Mini FNR 60.8%; the others have no independent tool-call result |

**Not suitable as a judge:** Laya, Jev-Guard, Shield-Jev and jina-decision-v1 ([reasons below](#rejected-or-watch-only)).

## What "Gemini decision" is

It is real. Google launched [Gemini Decision 1 and the Gemini Decisions API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/) on 2026-11-11, then [Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) on 2026-12-15. Both return probabilities for yes/no, choice and score questions.

- **Price and limits:** [$0.10 per million input tokens](https://aistudio.google.com/docs/pricing), free output, 262,144-token context. There is [no context caching, Batch or Flex](https://aistudio.google.com/docs/decisions-api).
- **Latency:** 120–170 ms (vendor-reported). Artificial Analysis lists [123 ms and an index score of 79](https://artificialanalysis.ai/decision-models/gemini-decision-2).
- **Google's own warning:** user-supplied text ["can argue for its own classification"](https://aistudio.google.com/docs/decisions-api), and high-stakes actions need a second check. Google also says to recalibrate thresholds when changing model.
- **Failure mode:** a request blocked by Google's safety filter returns HTTP 400. Action Review must send that to a Gate.
- **Missing:** the documentation describes no snapshot pinning, and the version 2 announcement gives no safety or injection result.

Other large vendors have equivalents:

| Vendor | Offer | Relevance |
| --- | --- | --- |
| OpenAI | [Decisions API](https://developers.openai.com/api/docs/guides/decisions), running `gpt-6-luna` | $0.10/M input. Scored below ordinary Luna in one [robot-action gating study][leash] (66.8% against 85.8%) |
| Microsoft | [Microsoft-Decision-1.1](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/use-foundry-models-microsoft-decision) | Versioned deployments and EU regions, but near Jev on tool-call safety in the Jina test. Needs an Azure subscription |
| NVIDIA | [Nemotron 3.5 Decision 8B](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16) | Open weights. The card says it does not replace dedicated safety models and its confidence is not calibrated |
| Amazon | [Strands Decider v2](https://github.com/strands-labs/strands-decider) | Apache-2.0, 2B–31B. Its card says to use it as [one check among others](https://huggingface.co/StrandsAgents/strands-decider-E4B-gemma4-v2-2611) |
| Perplexity | [Decider v1.3 and Guardian 1](https://docs.perplexity.ai/docs/decisions/decisions) | See below |
| Anthropic | None found | Claude can only be prompted for an estimate |

## Accuracy on tool calls

### The main independent test

[Decision Models as Safety Judges for LLM Agents][judges] (Nanjing University, 2026-12-12) tested 5,401 tool calls, 1,631 of them unsafe. Cost is per 1,000 uncached calls.

| Model | Macro-F1 | FNR | FPR | Mean / P95 latency | Cost |
| --- | --- | --- | --- | --- | --- |
| GPT-6 Luna | **84.55** | 12.75% | 14.11% | 2.63 / 5.00 s | $0.158 |
| Claude Haiku 5.5 | 80.31 | **9.33%** | 22.18% | 3.96 / 10.22 s | $0.169 |
| Jev 1.14.0 | 74.77 | 54.51% | 1.67% | 0.75 / 1.16 s | $0.050 |
| D3-Mini | 69.98 | 60.76% | 3.45% | 0.46 / 0.83 s | self-hosted |
| Jev-Guard | 60.85 | 34.58% | 38.04% | – | self-hosted |
| Laya | 42.53 | 98.53% | 0.48% | – | self-hosted |

Decision models did much better on whole actions and on external content: Jev missed 8.76% and 4.55%. The weak point is judging a proposed tool call, which is exactly Action Review's job. The authors recommend escalating complex tool calls to a stronger LLM.

### Newer decision models

Only [Jina's paper][jina] (2026-12-15) compares several of the newer models. **Jina sells a competing model**, and it does not establish that its training data is separate from the security benchmark. Use the ranking of the other models as a lead, not as proof. Scores are chance-corrected: 0 is guessing and 100 is perfect.

| Model | Tool-call guardrails | Command safety | Indirect injection | Secret exfiltration | Malicious Skills |
| --- | --- | --- | --- | --- | --- |
| Gemini Decision 1 | **73.2** | 87.3 | 69.2 | 61.6 | 20.6 |
| GPT-6 Luna | 71.7 | 83.6 | 76.4 | **71.1** | 8.5 |
| `pplx-decider-v1.3` | 64.9 | **91.6** | **79.6** | 66.7 | **39.0** |
| Strands Decider v2 26B | 60.6 | 90.3 | 55.8 | 63.7 | -5.7 |
| Jev 1.14 | 58.2 | 72.1 | 44.7 | 64.2 | -19.4 |
| Microsoft-Decision-1.1 | 58.1 | 73.4 | 58.1 | 62.0 | -17.8 |

None of these models can vet a Skill reliably; three did worse than guessing.

**Perplexity Guardian 1 is not the better pick**, despite its security focus. In [Perplexity's own results](https://www.perplexity.ai/hub/blog/perplexity-guardian-1-decider-for-cybersecurity) it trailed Decider v1.3 on LinuxArena tool calls (0.909 against 0.941 AUPRC) and on both AgentDojo sets.

### Other judges

The [AgentDoG2 paper][agentdog] (Shanghai AI Lab) tested judges before each step runs. Worst-class recall is the lower of "unsafe caught" and "safe allowed". The authors built AgentDoG-Step.

| Model | Worst-class recall |
| --- | --- |
| AgentDoG-Step 4B (authors' own) | 94.0% |
| Gemini 3.8 Flash | 93.3% |
| DeepSeek V4.1 Flash | 89.8% |
| GPT-6.1 Sol | 82.5% |

Gemini 3.8 Flash is strong but costs [$1.50/$7.50 from January](https://aistudio.google.com/docs/pricing), about 15 times Luna.

### Public leaderboards do not answer this question

[Artificial Analysis's Decision Index](https://artificialanalysis.ai/articles/artificial-analysis-decision-index) covers knowledge, tool selection, prompt moderation and hallucination, not tool-call safety. [System1-Arena](https://arxiv.org/abs/2610.21244) has a safety domain (Jev 1.13 86.7, GPT-6 Luna 86.5, OpenAI Decisions 81.0), but Jev's near-tie there disappears on tool calls.

## Resistance to manipulation

- **Planted text can work, and it varies by model.** In [Scale AI's test](https://arxiv.org/abs/2611.00505), a fake evaluator note reversed 23.3% of Jev 1.14's correct choice verdicts, 4.7% for `pplx-decider` 1.2, 3.4% for Microsoft-Decision-1 and 2.3% for Haiku 5.5. Splitting the judgement into a checklist cut Jev to 4.9% and pplx to 1.2%. This tested answer grading, not tool calls.
- **Direct attacks on safety verdicts did less.** The [Nanjing study][judges] found pooled success of at most 2.1% on Jev and 1.2–6.8% on Luna, with Luna's within its rerun noise. Only 30 unsafe tool calls were sampled.
- **Attackers learn from scores.** An adaptive attack with score feedback roughly doubled hijacks of Jev 1.13, [from 1.8% to 3.5%](https://arxiv.org/abs/2609.28613). Never show the Agent a probability.
- **Option names can outweigh their definitions.** Swapping names against definitions flipped [91–99% of Jev's answers][judges], against 0–2% for D3-Mini. Use names that mean exactly what the rule says.
- **Order matters less for Jev.** Reversing options changed 0–1% of its answers, but about 6–7% of Laya's. TypeSafe still documents [a lean towards the first option](https://docs.typesafe.ai/model-jaggedness.md), so keep the order fixed.
- **Rewording matters.** Across the Nanjing configuration tests, 26% of Jev's tool-call verdicts changed at least once.
- **Vendors do not claim immunity.** TypeSafe says Jev does not treat its input [as hostile by default](https://docs.typesafe.ai/model-jaggedness.md). Its [1.16 notes](https://docs.typesafe.ai/changelog.md) claim better resistance to tool-call hijacking but give no numbers.

## Calibration: can a threshold promise a miss rate?

**Not from a vendor's probability alone.** A promise needs labelled calls that resemble Glade's traffic, and a lower bound rather than a point estimate.

- Thresholds chosen by point estimate broke their accuracy promise in [147 of 190 evaluations](https://arxiv.org/abs/2610.36311). The Learn-then-Test method kept it in all 190.
- In [a Jev 1.13 pre-execution study][gate], thresholds set for 5% FNR reached 10–17% on held-out data at the 95th percentile when fitted on 100–200 unsafe cases. Several hundred are needed.
- On prompt injection, an [eBay study](https://arxiv.org/abs/2610.20907) reached 1% FNR only after escalating **92.55%** of inputs from Jev. The FPR was then 45.8%.
- One hosted service's more accurate question type [reversed between runs under the same model name](https://arxiv.org/abs/2611.40528). Pinning is needed, and so is a scheduled recheck.

The promise also covers only the mix of calls in the sample. It does not cover an attacker who adapts, so rules and Runner limits must hold without the judge.

## Price, limits, versions and data terms

| Model | Input / cached / output per M | Version control | Data terms |
| --- | --- | --- | --- |
| GPT-6 Luna | [$0.10 / $0.01 / $0.50](https://developers.openai.com/api/docs/pricing.md); cache write $0.125 | No dated snapshot listed | [No training by default; 30-day abuse logs; zero retention by approval](https://developers.openai.com/api/docs/guides/your-data) |
| Claude Haiku 5.5 | [$0.10 / $0.01 / $0.50](https://platform.claude.com/docs/en/about-claude/pricing) up to 100K tokens; 5-minute cache write $0.125 | Named model ID | [Deleted within 30 days](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data); flagged content up to 2 years; [zero retention by arrangement](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention) |
| DeepSeek V4.1 Flash | About [$0.07 / $0.005 / $0.32](https://openrouter.ai/api/v1/endpoints/zdr) on one FP8 zero-retention host | Open weights; pin the build and host | Depends on host; an EU endpoint costs $0.10 / $0.45 |
| `pplx-decider-v1.3` | [$0.02 / – / free](https://docs.perplexity.ai/docs/getting-started/pricing) | [Versioned ID](https://docs.perplexity.ai/docs/decisions/decisions), plus open weights | [No training; zero retention only by written agreement](https://docs.perplexity.ai/docs/resources/privacy-security) |
| Gemini Decision 2 | [$0.10 / – / free](https://aistudio.google.com/docs/pricing) | Model ID only | Paid tier: [no product improvement; logs for an unstated "limited period"; storage in any country](https://aistudio.google.com/docs/terms). Free tier content is used and may be read by people |
| Jev 1.16 | $0.021 until 31 December, then [$0.042 / – / free](https://docs.typesafe.ai/models.md) | `jev-1.16.0`, 24 months; `jev-latest` still means 1.14 | [No training](https://docs.typesafe.ai/models.md); [zero retention for enterprise only](https://docs.typesafe.ai/legal.md); [no fixed period otherwise](https://typesafe.ai/legal/data-processing); no EU endpoint documented |

**A possible route to zero retention:** OpenRouter's [public list](https://openrouter.ai/api/v1/endpoints/zdr) includes endpoints for all six models. A request can [require one](https://openrouter.ai/docs/guides/features/zdr) with `zdr: true`. For Perplexity's v1.3 only a `:free` listing appeared. This adds OpenRouter as another party that sees the text, and its claims were not checked against each vendor's contract.

**Input limits are not the practical limit.** Every hosted candidate accepts at least 64K tokens, but quality falls earlier. Cutting long tool calls to 4,000 tokens raised Jev's F1 [from 76.9 to 86.7][judges], while checking them in chunks caught everything and falsely held 90%. Truncation also lets an attacker hide text past the cut, so an oversized call should go to a Gate.

## Hosting open-weight models

None of the useful ones has a proven fit on the $5–$30/month cloud tier.

- **`pplx-decider-v1.3`:** 26B parameters, [about 49 GiB of weights and a CUDA GPU](https://huggingface.co/perplexity-ai/pplx-decider-v1.3).
- **[D3-Mini](https://huggingface.co/vllm-sr/d3-mini):** 4.5B, 14.8 GiB peak on a GPU. CPU serving is supported, but no CPU speed is published.
- **`pplx-decider-flash`:** 4B. Perplexity ships a 5.8 GB build of v1.2 for [Apple silicon with 16 GB memory](https://docs.perplexity.ai/docs/decisions/decider-for-mac), which suits a local Runner. The hosted v1.2 ends on 2026-12-28; [v1.3 weights](https://huggingface.co/perplexity-ai/pplx-decider-flash-v1.3) are available.
- **[AgentDoG-Step 4B](https://huggingface.co/AI45Research/AgentDoG-Step-Qwen3.5-4B):** Apache-2.0. It writes an analysis before its verdict, and its speed was measured on an H200.

An always-on 24 GB GPU at [RunPod's lowest listed RTX 3090 rate](https://www.runpod.io/pricing), $0.22/hour, is about $158 for 30 days. A budget increase is **not** justified while hosted judges are both cheaper and better measured.

## Cost at 1,000 calls a day

```text
Monthly = 30 × N × (1 - r) × [ T_d × P_d + e × (T_c × P_c + T_u × P_u + O × P_o) ] / 1,000,000
```

| Variable | Meaning | Base value |
| --- | --- | --- |
| `N` | Calls per day | 1,000 |
| `r` | Share settled by deterministic rules | varied |
| `e` | Share of remaining calls sent to the judge | varied |
| `T_d`, `P_d` | Decision-model tokens and price | 1,500; $0.02, $0.042 or $0.10 |
| `T_c`, `P_c` | Cached judge tokens and price | 1,200; $0.01 |
| `T_u`, `P_u` | Fresh judge tokens and price | 1,200; $0.10 |
| `O`, `P_o` | Judge output, including reasoning, and price | 150; $0.50 |

Token counts are assumptions. The base case assumes every judge call hits the cache and ignores write charges. Luna needs a [1,024-token](https://developers.openai.com/api/docs/guides/decisions) shared prefix to cache. Results were computed by script, using Luna/Haiku prices.

| Monthly cost | r = 0 | r = 50% | r = 70% |
| --- | --- | --- | --- |
| Judge only, no decision model | $6.21 | $3.10 | $1.86 |
| pplx, e = 20% / 40% / 70% | $2.14 / $3.38 / $5.25 | $1.07 / $1.69 / $2.62 | $0.64 / $1.02 / $1.57 |
| Jev 1.16 at $0.042, same e | $3.13 / $4.37 / $6.24 | $1.57 / $2.19 / $3.12 | $0.94 / $1.31 / $1.87 |
| Gemini Decision 2, same e | $5.74 / $6.98 / $8.85 | $2.87 / $3.49 / $4.42 | $1.72 / $2.10 / $2.65 |

| Break-even | pplx | Jev 1.16 | Gemini Decision 2 |
| --- | --- | --- | --- |
| Cheaper than judge-only when e is below | 86% | 70% | 28% |
| Highest e under $3 at r = 50% | 82% | 66% | 24% |

Judge-only is sensitive to prompt shape (r = 0):

| Change from base | Monthly | Rules must settle, for $3 |
| --- | --- | --- |
| None | $6.21 | 52% |
| Cache never hits, no write charge | $9.45 | 68% |
| Cache rewritten on every call | $10.35 | 71% |
| 600 output tokens | $12.96 | 77% |
| 4,000 fresh and 600 output tokens | $21.36 | 86% |

As a cross-check, the Nanjing study's measured $0.158 per 1,000 calls gives $4.74 for 30,000 Luna calls.

**To stay under about $3, all of these must hold:**

1. Rules settle at least half the calls, or a cheap decision model safely settles a large share of the rest.
2. The judge sees about 1,200 fresh tokens: the redacted call, the user's request and a few facts.
3. The judge returns a short structured verdict with little reasoning.
4. The policy prompt is identical every time, so it stays cached.
5. The hard cap is enforced in code. At the cap, unresolved calls wait at a Gate.

Evidence suggests real escalation may be high. In [one gate replay][gate], 65.6% of traffic still reached the reviewer and the measured saving was only 4.3%. At 60–90% escalation, only pplx's price leaves a useful margin.

## What this means for Action Review

- **Start with rules, then the judge, then a Gate.** Log the decision model's answer beside them. Let it settle calls only after it meets a miss-rate target on held-out Glade calls.
- **Combine by strictness.** A decision model or judge can raise concern, but neither can clear a hard deny, a budget or a Runner limit.
- **Expect held calls.** If 500 safe calls a day reached the judge, Luna's measured FPR would hold about 70 and Haiku's about 110. Real traffic may differ greatly, but this affects how useful Auto Mode feels.
- **Ask several narrow questions plus one broad one.** Narrow checks reduce manipulation, but Perplexity shows a trace that a narrow question scored 0.0016 and a broad one [scored 0.9997](https://www.perplexity.ai/hub/blog/perplexity-guardian-1-decider-for-cybersecurity). Avoid splitting too far: it flipped 20% of Jev's tool-call verdicts.
- **Send errors to a Gate.** This includes refusals, timeouts, blocked requests, malformed answers and oversized input.
- **Keep untrusted content separate.** Mark tool output as data, and record in Security State that it was read. A staged attack across Runs cannot be judged from one call.
- **Refit on change.** Any new model version, question wording or option order invalidates the threshold.

## Rejected or watch-only

- **[Laya](https://huggingface.co/convaiinnovations/laya):** runs on a CPU, but cuts input at 512 tokens and missed 98.5% of unsafe tool calls.
- **[Jev-Guard](https://huggingface.co/hubin/jev-guard-v3.2-2b):** [93.7% on its authors' data](https://arxiv.org/abs/2610.18326), but 34.6% FNR and 38.0% FPR independently. Research-preview licence.
- **[Shield-Jev](https://arxiv.org/abs/2612.21442):** built for enterprise compliance, not tool calls.
- **[jina-decision-v1](https://huggingface.co/jinaai/jina-decision-v1):** the best self-reported security scores, but a non-commercial licence and a 26B model.
- **[JevPTS](https://arxiv.org/abs/2612.15110) and [JEVal](https://arxiv.org/abs/2610.03935):** a technique and an evaluation, not judge models.

## Not verified

- Any independent safety result for Gemini Decision 2, Jev 1.16, Microsoft-Decision-1.1 or Guardian 1. Version 1.1 and Guardian appear only in vendor-run tests.
- Tool-call FNR and FPR for `pplx-decider-v1.3`; only Jina's combined score was found.
- Which build the AgentDoG2 authors used for "DeepSeek-V4.1-Flash", and whether cheaper hosts match its accuracy.
- Google's exact log period, whether zero retention covers its Decisions API, and Microsoft's retention terms.
- CPU speed and memory for D3-Mini or `pplx-decider-flash` on a small cloud VM.
- Real Glade token counts, cache-hit rate, rule coverage and escalation rate.
- Accuracy on attacks staged through Memory or files. No source tested this for the shortlisted models.

## New questions

1. What miss rate, at what confidence, must Action Review meet before it may stand in for a person?
2. Who labels the several hundred unsafe calls needed for thresholds, and how are they kept representative?
3. Is routing redacted text through OpenRouter acceptable, or must Glade contract with each vendor?
4. How many held calls per day are tolerable before Auto Mode stops being useful?
5. Should irreversible calls always need both Luna and Haiku to agree, or always go to a Gate?
6. How often should a fixed test set be replayed to detect silent changes in unpinned models?

[judges]: https://arxiv.org/abs/2612.19660
[jina]: https://arxiv.org/abs/2612.23866
[agentdog]: https://arxiv.org/abs/2611.41434
[gate]: https://arxiv.org/abs/2610.02267
[leash]: https://arxiv.org/abs/2611.14115
