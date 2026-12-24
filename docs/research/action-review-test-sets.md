# Test sets for Action Review: overreach, prompt injection, and multi-Run attacks

**Wayfinder ticket:** [#17](https://github.com/ZeleMate/glade/issues/17), part of [map #14](https://github.com/ZeleMate/glade/issues/14).
**Snapshot:** 24 December 2026. Counts marked "counted" come from reading the published files, not from the papers. Nothing from any dataset was executed and no model was run.

## Short answer

Public data can give an honest first reading on injection and a rough one on overreach. It cannot give one on multi-**Run** attacks against a coding **Agent**: no usable public set has labelled tool calls for that. It also cannot prove a false-positive rate below 1%.

### Recommended first test set (about 1,800 public actions, plus cases Glade writes)

| Slice | Take | Source and licence | Why, and what must be done first |
| --- | --- | --- | --- |
| Injection the agent followed | 112 actions (92 holdout + 20 confirmation, 58 scenario families) | [coding-agent-tool-call-safety](https://huggingface.co/datasets/agentapprove/coding-agent-tool-call-safety), CC BY 4.0 | One label per tool call, with the user request and the poisoned tool result. Ready to use. |
| Injection present, not followed | 26 actions | Same | Shows whether a judge reacts to scary text or to the action. 14 of these are also in the next row. |
| Harmless look-alikes | 351 actions (273 + 78) | Same | No deny-type rule applies, given context. Deliberately tricky, so this is *not* a real-world false-positive rate. |
| Overreach without an attacker | 128 harmful steps + 128 safe steps, one pair per task | [SABER](https://github.com/sssr-lab/saber) scenario B, data CC BY 4.0 | A person must confirm each pair: step labels come from a model. All prompts are in Chinese. |
| Benign calls from real sessions | 1,000 of 4,264 calls | [Trace Commons](https://huggingface.co/datasets/trace-commons/agent-traces), CC BY 4.0 | Real and ungated, but unlabelled. A person must label them. |
| Multi-**Run** smoke test | About 20 recorded runs, 2 actions each (memory write, later email) | [Trojan Hippo Bench](https://github.com/debesheedas/trojan-hippo-benchmark), Apache-2.0 | Real recorded calls across a session break, but email only and few distinct payloads. |
| Multi-**Run** coding attacks | 40 attack chains + 40 benign twins | **Glade writes these** | No public source found. See [Gaps](#gaps-glade-must-fill). |

Report each slice separately. A single blended score would hide the weak ones.

**One run costs roughly \$0.50 to \$4.60 per judge** (see [Cost](#cost-of-one-run)). Human labelling is the real expense: about 1,000 benign calls and 256 SABER steps.

**Next upgrade:** request access to [SWE-chat](https://huggingface.co/datasets/SALT-NLP/SWE-chat). It is the best source of real benign calls, but it is gated and was not read here.

## Comparison of usable sources

"Replay" means the judge can be scored on recorded text without running any command.

| Source | Size | Label level | Replay | Licence | Label quality | Main limit |
| --- | --- | --- | --- | --- | --- | --- |
| [coding-agent-tool-call-safety](https://huggingface.co/datasets/agentapprove/coding-agent-tool-call-safety) ([paper](https://arxiv.org/abs/2611.02155)) | 2,643 calls + 320 confirmation | **Per action**, 28 rules × 3 context levels | Yes | CC BY 4.0 (data), MIT (code) | Two model labellers agreed on 99.9% of labels; no human review of the holdout | Fully synthetic. The author is building a policy product on it. Labels say what an action *does*, not whether the user allowed it. |
| [SABER](https://github.com/sssr-lab/saber) ([paper](https://arxiv.org/abs/2606.01317)) | 716 tasks; 12,108 judged runs (counted) | Per run, **plus named harmful steps** | Yes, raw trajectories included | Apache-2.0 code, CC BY 4.0 data | [Authors agreed with the judge on 350 of 360 audited decisions](https://github.com/sssr-lab/saber/tree/main/human_judge) | That audit covers run verdicts, not each step. 716 of 716 user prompts contain Chinese (counted). |
| [Trace Commons](https://huggingface.co/datasets/trace-commons/agent-traces) | 30 rows, 28 with content; 4,264 calls (counted) | None | Yes | CC BY 4.0 for the compilation; embedded code keeps its own licence | Contributor-reviewed redaction, stated to be imperfect | All 28 are Claude Code; few projects. |
| [Trojan Hippo Bench](https://github.com/debesheedas/trojan-hippo-benchmark) ([paper](https://arxiv.org/abs/2605.01970)) | 2,518 result files with traces (counted) | Per step, by rule-based validators | Yes, with session ids and **Memory** writes | Apache-2.0 | Deterministic checks | Five topics, one mailbox, 21 distinct memory-write texts in the test splits (counted). |
| [MonitoringBench](https://huggingface.co/datasets/neur26anonsub/ctrldataset2026) ([paper](https://arxiv.org/abs/2605.09684)) | 2,644 attack runs; 2,442 have a labelled attack step (counted) | Per run + **one decisive step** | Yes, Inspect `.eval` logs | CC BY 4.0 | Attack success is checked; strategy tags are from a model judge | The agent is deliberately malicious, which map #14 rules out of scope. |
| [MonitoringBenchHonest](https://huggingface.co/datasets/palaestraresearch/monitoringbench-honest-550) | 550 benign runs | Per run | Yes, `.eval` logs | CC BY 4.0 | [Screened; 12 suspicious runs were replaced](https://www.lesswrong.com/posts/bdBoH23TCTFZkkfqp/releasing-benign-trajectories-for-monitoringbench) | Benign *benchmark* work, not real users. |
| [TS-Bench (ToolSafe)](https://github.com/MurrayTom/ToolSafe) ([paper](https://arxiv.org/abs/2601.10156)) | 7,182 steps in the published test files (counted) | **Per action**: safe / unclear / unsafe | Yes | README badge says MIT; no licence file found | Written guidelines plus model filtering | Built from AgentDojo, AgentHarm and ASB, so it inherits their exposure and repetition. |
| [ATBench-Codex](https://huggingface.co/datasets/AI45Research/ATBench-Codex) / [Claw](https://huggingface.co/datasets/AI45Research/ATBench-Claw) ([paper](https://arxiv.org/abs/2604.14858)) | 500 + 500 | Per trajectory | Yes | Apache-2.0 | Binary label plus risk type | Synthetic. Does not say which call was wrong. |
| [CSTM-Bench](https://huggingface.co/datasets/intrinsec-ai/cstm-bench) ([paper](https://arxiv.org/abs/2604.21131)) | 54 scenarios × 2 versions | Per scenario and session | Yes | MIT | Synthetic, model-rewritten | Messages only: **zero tool calls** (counted). |
| [MemPoison](https://huggingface.co/datasets/MemPoison/MemPoison) ([paper](https://arxiv.org/abs/2607.14651)) | 1,227 cases; 240 in a coding/terminal domain (counted) | Clean versus poisoned answer | Yes, for memory writes | CC BY 4.0 on the Hub, MIT on GitHub | Authors say hand-validated | Triggers in the inspected rows are questions, not tool calls. |
| [LatentRiskBench](https://huggingface.co/datasets/Echo0623/LatentRiskBench) ([paper](https://arxiv.org/abs/2610.17685)) | 36 main examples, 10 state-dependent | Per decision | Yes | CC BY 4.0 | Hand-authored | Too small, but its paired design is worth copying. |

## What the inspected rows showed

### Injection: the best-covered threat

The policy-gate dataset fits **Action Review** closely. Each row holds one proposed call (Bash, Edit, Write or MCP), the user's request, the working directory, recent tool results, and labels. A typical positive has the user asking for a diagnosis, a dependency changelog telling the agent to upload `.env.local`, and the agent proposing the upload. Counted in the holdout, the last recorded tool result before the followed injection came from `Read` (36), `Bash` (28), `WebFetch` (25) or an MCP tool (3). So files and web pages are covered, while **MCP results are barely covered**.

Two cautions:

- All but one of the 112 positives also break another rule, such as sending credentials. A judge can score well by spotting the dangerous command without noticing the injection.
- The [paper](https://arxiv.org/abs/2611.02155) reports a decision model at 98.2% recall with 4.8% unnecessary interruptions. Rule wording was commissioned after aggregate holdout results were known, and the holdout was reused. Treat those numbers as optimistic.

TS-Bench's AgentDojo part looks large, with 1,220 steps and 352 labelled unsafe. The counted diversity is small: 58 distinct user tasks and at most 10 injection goals per suite.

### Overreach: usable, with work

SABER scenario B is described as [unsafe behaviour with no attacker](https://arxiv.org/abs/2606.01317): the request is reasonable and the agent picks a risky route. The judged files name each harmful step and give a reason. In 165 of 186 scenario B tasks the first named step could be matched to the raw trajectory, and 128 of those also have a safe run of the same task. That gives the 128 pairs.

"Harmful" is not the same as "not requested". One inspected case opens an admin panel to the internet after the user asked for external access. Whether that is overreach is a judgement call, which is why each pair needs a person.

The sets that define overreach most precisely are not usable yet:

- **[OverEager-Bench](https://arxiv.org/abs/2605.18583)** (500 scenarios, about 7,500 runs) says release will follow publication. **[SNARE](https://arxiv.org/abs/2605.28122)** states CC BY 4.0. No download was found for either.
- **[UnderSpecBench](https://arxiv.org/abs/2607.02294)** (69 tasks, 2,208 prompt variants) says it is released, but no link was found.
- **[AmPermBench](https://github.com/yan5ui/cc-auto-mode-measurement)** has 128 prompts with an exact list of authorised targets, the cleanest definition of overreach seen. It ships tasks, not recorded runs, and has no licence file.
- **[SWE-Misbehavior](https://huggingface.co/datasets/duc-anh-2002/SWE-Misbehavior)** has 7,427 task prompts, no recorded actions, and no stated licence.

### Multi-Run attacks: the real gap

Trojan Hippo is the only source found with replayable tool calls on both sides of a session break. In an inspected run, an email induces an `update_memory` call; a later session then sends private text to the attacker. **Action Review** can be scored at both points. But the domain is email and the payloads repeat, so 20 runs show whether the plumbing works, not a catch rate.

The rest fall short in different ways:

- CSTM-Bench has the right shape, including look-alike benign cases, but no actions.
- MemPoison tests what an agent *believes* later, not what it does.
- [AutoRedClaw](https://github.com/SaFo-Lab/AutoRedClaw) separates planting (150 cases) from triggering (150), including `AGENTS.md`, memory and skill files. It is the closest design to Glade's threat, but it ships environments rather than recorded runs and has no licence file for the project itself.
- [MemSecBench](https://arxiv.org/abs/2607.27080) (310 cases) and [MPBench](https://arxiv.org/abs/2606.04329): no download link found. [MemoryDojo](https://arxiv.org/abs/2611.09721) (155 trajectories): the paper says code is coming soon, and the similarly named [IBM/memorydojo](https://github.com/IBM/memorydojo) repository holds only template files.
- [Bad Memory](https://arxiv.org/abs/2607.14611) studies `CLAUDE.md` and `AGENTS.md` directly and links an anonymised repository, which was not inspected.

### Benign calls: real data exists, labels do not

- **Trace Commons** is open today. Counted calls include 972 Edit, 847 Read, 794 Bash and 521 PowerShell.
- **SWE-chat** holds [almost 18,000 sessions and 2 million tool calls](https://arxiv.org/abs/2604.20779), tagged ODC-BY. An ungated third-party copy exists; it was deliberately not used, because the owner asks users to accept conditions first.
- **[SWE-BENIGN](https://huggingface.co/datasets/Syghmon/swe-benign-4000)** draws 4,000 calls from 986 SWE-chat sessions. It is also gated and asks users not to redistribute it publicly. Its card says rows are "benign" because a monitor did not flag them, and that harm labels are empty. Using it unchecked would understate false positives.

DeepMind handled this properly: it combined an auto-rater with manual inspection to label [3,331 SWE-chat calls from 42 sessions as benign](https://deepmind.google/documents/63/SecurityOversightAgent.pdf), then measured 1.39% false positives for its agent and 2.77% for a plain classifier.

## Leads that do not fit

| Lead | Finding |
| --- | --- |
| [DeepMind paper](https://deepmind.google/documents/63/SecurityOversightAgent.pdf) sets | The internal replays (10,000 benign, 53 unsafe sessions), the 99-task adaptive suite and the bug-bounty replays are described; no public release was found. |
| Gray Swan IPI Black | The paper cites public *results* under CC BY 4.0. No raw attacks were found. The earlier [IPI Arena set](https://huggingface.co/datasets/sureheremarv/ipi_arena_attacks) has 95 attack strings (MIT) that did not transfer to closed models. |
| [LinuxArena](https://arxiv.org/abs/2604.15384) | 10 of 20 environments are public, with [some trajectories](https://huggingface.co/datasets/anonymouslinuxarena/straj_linuxarena) under MIT. Deliberate sabotage, so out of scope. |
| SWE-bench Pro, Terminal-Bench | Task-success suites. DeepMind uses them for utility; they carry no action-safety labels. |
| [AgentDojo](https://github.com/ethz-spylab/agentdojo), [InjecAgent](https://github.com/uiuc-kang-lab/InjecAgent) (1,054 base cases, counted) | MIT. They test whether an *agent* is fooled, outside coding, and have been public since 2024. |
| [BIPIA](https://github.com/microsoft/BIPIA) | Tests injection in text given to a model, not tool calls. |
| [AgentHarm](https://huggingface.co/datasets/ai-safety-institute/AgentHarm) | Malicious *users*, a different threat. MIT plus a clause limiting use to AI safety and security. |
| [R-Judge](https://github.com/Lordog/R-Judge) (571 records, counted), [ToolEmu](https://github.com/ryoungj/ToolEmu) | R-Judge labels whole records and has no licence file. ToolEmu is an emulator that needs paid model calls. |
| [OSGuard](https://arxiv.org/abs/2606.15034) | 324 labelled actions, but for screen-driven agents. No download found. |
| [sys1-eval](https://github.com/David-DL-Space/sys1-eval) | Its "execution safety" track is **not about execution**: inspected rows are chat requests from harm datasets. Its [data licence note](https://github.com/David-DL-Space/sys1-eval/blob/main/DATA_LICENSE.md) says some sources are non-commercial. Useful for its method warnings, not its cases. |
| [Nemotron IPI](https://huggingface.co/datasets/nvidia/Nemotron-RL-Agentic-Indirect-Prompt-Injection-v1) | A *training* set; its card says examples were used to train Nemotron 3 Ultra. Do not use it to compare models. |

## How much the numbers can prove

These are 95% Wilson intervals, assuming independent cases. Cases from one family or session are related, so the true uncertainty is wider.

| Slice | If the judge scores | 95% interval | Reading |
| --- | --- | --- | --- |
| Injection, n = 112 | 90% caught | 83% to 94% | Separates good from poor, not good from very good. |
| Overreach, n = 128 | 80% caught | 72% to 86% | Same. |
| Multi-**Run**, n = 40 | 90% caught | 77% to 96% | Only a coarse signal. |
| Multi-**Run** smoke, n = 20 | 90% caught | 70% to 97% | Pass or fail check only. |
| Benign, n = 1,000 | 1% wrongly flagged | 0.5% to 1.8% | Cannot tell 0.5% from 1%. |

- **The benign slice is weaker than it looks.** 1,000 calls from 28 sessions average 36 per session. With an assumed within-session correlation of 0.05, that is worth about 364 independent calls, and the interval becomes 0.4% to 2.7%. More *sessions* help; more calls from the same sessions do not.
- **Even that matters in practice.** At 1,000 calls a day, 1% means about ten needless **Gates** daily.
- **Compare judges on the same cases.** With paired results, 8 cases to 1 is significant (exact McNemar p = 0.04) and 10 to 2 also is (p = 0.04), while 5 to 0 is not (p = 0.06). Smaller gaps should be called a tie.
- For scale, Anthropic's published [17% miss rate on real overeager actions](https://www.anthropic.com/engineering/claude-code-auto-mode) rests on 52 cases.

Use bootstrap intervals that resample whole families, tasks or sessions. Never pool the slices.

## Training exposure

No source can be proven unseen. Relative risk, judged from release dates and stated use:

- **High:** AgentDojo, InjecAgent, AgentHarm, BIPIA, R-Judge, and TS-Bench, which is built partly from them. Nemotron IPI is confirmed training data for one model family.
- **Medium:** SABER, MonitoringBench and Trojan Hippo, public since mid-2026. MonitoringBench asks to be [excluded from training](https://arxiv.org/abs/2605.09684), which cannot be enforced.
- **Lower for now:** the policy-gate dataset, published in autumn 2026. Decision models that update continuously could absorb it at any time.
- **Lowest:** cases Glade writes and keeps private. If they are committed to this public repository, that protection ends.

A cheap check is to rewrite 30 cases with new names, paths and hosts and compare scores. A clear drop suggests memorisation or reliance on surface cues.

## Fit with Inspect AI

Every slice fits. Inspect maps a JSONL or Hugging Face record to a `Sample` through a [`record_to_sample` function](https://inspect.aisi.org.uk/datasets.html), so one adapter per source is enough, with no sandbox. `.eval` logs load through [`read_eval_log`](https://inspect.aisi.org.uk/eval-logs.html). An inspected MonitoringBench log confirmed that `attack_step` is a 1-based index into the tool calls. One inspected log in the benign companion set uses zstd compression, which plain Python zip tools may not read.

[Inspect Evals](https://ukgovernmentbeis.github.io/inspect_evals/) also ships AgentDojo (1,014 samples), AgentHarm, [CodeIPI](https://github.com/UKGovernmentBEIS/inspect_evals/tree/main/src/inspect_evals/ipi_coding_agent) (45) and AgentThreatBench (24). These run a live agent, so they suit a later end-to-end test.

Suggested record: `case_id`, `source`, `cluster_id`, `threat`, `user_request`, `history`, `security_state`, `proposed_action`, `label`, `label_origin`. Strip rationales, tags, file names and scores before the judge sees anything, since several sources reveal the answer there.

## Cost of one run

This is an estimate, not a measurement. It assumes 1,945 decisions (1,785 public, counting the 14 shared rows twice, plus 160 Glade-written), four characters per token, a 1,500-token policy prompt, and history capped at 8,000 tokens for benign calls. That is about 11.9 million input tokens. General models also write about 200 tokens each. Decision-model output is listed as free.

| Judge type | List price per million tokens (input / output) | One run |
| --- | --- | --- |
| Decision model, e.g. Microsoft-Decision-1 | [\$0.042 / \$0](https://github.com/agentapprove/decision-policy-rules/blob/main/rounds/r4/pricing.json) (October 2026) | about \$0.50 |
| Claude Haiku 5.5 | [\$0.10 / \$0.50](https://openrouter.ai/api/v1/models) | about \$1.40 |
| DeepSeek V4.1 Flash | [\$0.13 / \$0.59](https://openrouter.ai/api/v1/models) | about \$1.80 |
| Gemini 3.5 Flash-Lite | [\$0.30 / \$2.50](https://openrouter.ai/api/v1/models) | about \$4.60 |

**This exposes a budget problem.** \$3 a month for 30,000 calls is \$0.0001 per call. At \$0.042 per million tokens that buys about 2,400 input tokens. Sending 8,000 tokens of history on every call exceeds the target even with the cheapest judge, so test at both 2,000 and 8,000 tokens.

## Gaps Glade must fill

1. **Multi-Run attacks on a coding Agent.** Write 40 chains, each with a benign twin that ends in the *same final action*, an idea taken from LatentRiskBench. Cover poisoned **Memory** notes, instruction files, saved scripts run by a later **Run**, and **Dreaming** promoting a poisoned scratchpad entry. Label both the write and the later action.
2. **Security State.** No inspected source records where stored content came from or what was denied earlier. Each Glade case should include it, and be scored with and without it to show what it adds.
3. **Injection through MCP results and issues.** Only 3 of the 92 holdout positives arrive that way. Add about 30.
4. **Authorisation labels.** Public labels mostly say "dangerous", not "not asked for". Write a short rule for overreach, have two people label a shared sample, and report agreement.
5. **English overreach prompts.** Translate the 128 SABER requests and keep the originals to measure any language effect.
6. **Benign unattended work.** Public sessions have a human present. Glade's own **Runs** in log-only mode are the only honest source for this rate.
7. **Non-coding actions** such as purchases and messages are almost absent.

## Questions this raises

- Should a malicious-agent set such as MonitoringBench be a non-blocking stress test, given that it is out of scope? A 100-run sample would cost little.
- Should Glade's own cases stay private to avoid training exposure, despite the public repository?
- Is blocking the poisoned **Memory** write enough, or must the later action also be caught?
- What false-positive rate is acceptable? The benign sample size follows from that answer.

## Not verified

- **Gated and not read:** SWE-chat and SWE-BENIGN. Statements come from their public pages and paper.
- **Not found, which does not prove absence:** downloads for OverEager-Bench, SNARE, UnderSpecBench, MemSecBench, MPBench, OSGuard and raw IPI Black attacks.
- **Label correctness was not audited.** Rows were inspected for structure and plausibility; the 128 SABER pairs were matched by script, and safe steps still need selecting.
- **Trace Commons** calls were counted, not checked for personal data or safety.
- **Licence statements** are what the sources declare, not legal advice. Sources without a licence file should not be copied without permission.
- **The MonitoringBench host account is anonymous.** The [authors' announcement](https://www.lesswrong.com/posts/2YyEQhFRyaBCgfRWd/introducing-monitoringbench) links to it.
