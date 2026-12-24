# What Sandboxes Can Undo, and Which Free Checks Can Settle Calls

> **Wayfinder research ticket:** #18 (map: #14, Auto Mode). Sources checked 2026-12-24.
> Builds on the cloud sandbox and security research on `research/cloud-sandboxes-and-proxies` and `research/security-sandboxing-privacy`; it does not repeat them.
> Statements marked **Inference** are our reasoning. Everything else is sourced or measured here.

## Verdict

**Hypothesis: "If effects inside the sandbox can be undone, only calls that leave it need review." Half right. Adopt it for damage, reject it for security.**

It holds for destructive mistakes: deleting files, breaking an install, or a bad migration on a local database, provided a clean checkpoint exists outside the **Agent**'s reach and somebody notices in time.

It fails because "leaving the sandbox" happens in **time** as well as over the network. A file that survives into the next **Run** has left. In DeepMind's red-teaming, their oversight agent cut attack success to 0% of the undefended rate within one session, but only to **80%** of it across sessions, because the attacker staged helper code in one session and triggered it from a benign-looking command in a later one ([paper](https://deepmind.google/documents/63/SecurityOversightAgent.pdf), §6.2, §9.1).

The rule we recommend instead:

> A call needs no **Action Review** if all its effects stay in a disposable **Runner** fork that is destroyed at the end of the **Run**. Review happens at two boundaries: **egress** (network, credentials, MCP) and **promotion** (anything kept after the **Run**: files, commits, **Memory**, **Timers**, services). Sensitive or untrusted *reads* need no approval, but must be recorded in the **Security State**.

How many calls settle without a model? DeepMind reports 65.5% over 30 million calls (§5.1). **We cannot promise that figure for Glade**: it comes from their developers, tools, and allowlists. Their paper says isolated sandboxes permit broader deterministic dispatch than unsandboxed hosts (§3.4.1), and irreversibility checks were their largest sub-check family at 55.6% of volume (Table 5.2), so disposable forks attack the right cost. Glade's share must be measured in log-only mode. "Settled" also does not mean "safe": deterministic rules *allowed* 55.8% of tool calls in the cross-session attack runs (Table 6.3).

## Effect types

"Visible" means visible to an outer proxy **that Glade operates and that decrypts TLS**. The built-in Sprite policy sees less (see section 2).

| Effect | Undoable? | Visible to proxy? | Suggested handling |
| --- | --- | --- | --- |
| Edit or delete files in a disposable fork | Yes, by discarding the fork | No | Allow, no review |
| Local install, build, or test | Disk yes; its network traffic no | Downloads only | Allow in the fork; check packages at the registry proxy |
| CPU, storage, and model spend | No | Partly | Hard budget and **Runner** limits, not review |
| Read a secret or private file | No: once in model context, it is known | No | Keep real secrets out of the **Runner**; mark **Security State** as sensitive |
| Read an untrusted page or repository | No: influence remains | Yes, if fetched | Allow; mark **Security State** as untrusted |
| Files, hooks, or services kept for a later **Run** | Only until used | No | Review the diff at promotion; protected paths are a hard deny or a **Gate** |
| Background process or resumed memory | Yes, by destroying the VM | Only its traffic | Destroy the fork at **Run** end; never resume it |
| **Memory** write | Only if **Memory** is versioned | No; the **Control Plane** sees it | Version it, store provenance, quarantine writes from tainted **Runs** |
| **Timer** or schedule change | Yes, until it fires | No; the **Control Plane** sees it | Deterministic limits; review if tainted |
| **Outbox** message | Yes while held, no after delivery | No; the **Control Plane** sees it | Hold, scan for secrets, then release |
| GET to an allowlisted host | No, but usually harmless | Yes | Allow; scan the URL for secrets; be wary of new subdomains, which can carry data |
| Upload or POST to any host, even an allowed one | No | Yes; intent is not visible | Review unless a narrow rule matches |
| Git fetch or clone | Nothing to undo remotely | Yes | Repository checks; mark as untrusted |
| Git push, new branch | Mostly; the content may be copied | Yes, including ref names | Secret scan, then allow for the agent's own prefix |
| Git force push or branch deletion | Not reliably | Deletion yes; force push needs ancestry | Block with server-side rulesets; otherwise **Gate** |
| Package publish, email, payment, deploy | No, or only partly | Usually | **Action Review** or **Gate** |
| MCP tool call | Depends on the tool | Only if the body is parsed | Broker outside the **Runner**; unknown tools start at review |

## 1. Undo

### Fly Sprites

Sprites changed since our earlier research: **Sprites 2 is now the current version**, and organizations new to Sprites start on it ([overview](https://docs.fly.io/sprites/sprites-2/overview.md)).

**What is restored.** A checkpoint holds the whole filesystem and managed service definitions. It does not capture memory; running processes are not frozen. Network policy and URL settings are left unchanged by a restore ([checkpoints](https://docs.fly.io/sprites/concepts/checkpoints)). Restore is all-or-nothing: everything written since the checkpoint is gone.

**Speed.** Fly's product page says about 300 ms to create a checkpoint and "seconds" to restore ([Fly](https://fly.io/sprites/checkpoint-restore.md)). One customer's logs from April 2026 showed successful restores taking **13–47 seconds**, and 15 restore failures across 13 Sprites in 30 days ([forum report](https://community.fly.io/t/unrecoverable-sprites-after-checkpoint-restore-failed-to-start-overlay-service-tree/27918)). That is one user, on the earlier version, so it is a warning and not a benchmark. We did not test Sprites.

**Cost and limits.** Checkpoints count as cold storage at $0.02 per GiB-month. Limits are 30 checkpoint, restore, and fork operations per minute and the **last 100 checkpoints per Sprite** ([limits and pricing](https://docs.fly.io/sprites/sprites-2/overview.md#limits)).

**Inference:** at 1,000 calls a day, one checkpoint per call keeps only about 2.4 hours of history. Take one per **Run**, plus one before a risky step. Also, code inside a Sprite can create checkpoints itself with `sprite-env`, so a hostile process might push the clean one out of the last 100. Keep the clean copy on a separate template Sprite that the **Agent** never runs in.

**Best fit: ephemeral forks.** A template can be forked with `--ephemeral-disk`. Its disk resets to the template on every *cold* start, but survives warm stops, and it cannot be checkpointed ([disks](https://docs.fly.io/sprites/sprites-2/disks.md)). Idle Sprites are suspended *with memory* by default, and processes then carry on where they were ([lifecycle](https://docs.fly.io/sprites/concepts/lifecycle.md)). So Glade must cold-stop or delete the fork after each **Run**; sleeping is not enough. Forks also copy services and enabled automations from the checkpoint, so the template itself must be reviewed.

**Constraint to weigh:** Sprites 2 runs only in Virginia and is not yet covered by Fly's SOC 2 report or EU data processing terms ([overview](https://docs.fly.io/sprites/sprites-2/overview.md#get-access)).

### Other backends and Git

| Option | Restores | Key limits |
| --- | --- | --- |
| [E2B snapshots](https://docs.e2b.dev/sandbox/snapshots.md) | Files and memory; files-only optional | Full snapshots drop open connections; [pausing takes about 4 s per GiB of RAM, resuming about 1 s](https://docs.e2b.dev/sandbox/persistence.md) |
| [Modal snapshots](https://modal.com/docs/guide/sandbox-snapshots) | Filesystem, directory, or memory | Expire after 30 days (files, by default) or 7 days (memory); mounted Volumes are not covered |
| [Daytona snapshots](https://www.daytona.io/docs/en/snapshots.md) | Containers: files. VMs: files and memory | The page is inconsistent on whether containers can snapshot a live sandbox; verify before use |
| [Cloudflare backups](https://developers.cloudflare.com/sandbox/sdk/guides/backup-restore/) | One directory under allowed paths | 3-day default lifetime; not a whole-machine undo |
| Git checkpoint | Tracked project files | [Ignored files are untracked](https://git-scm.com/docs/gitignore); nothing outside the repository |

Git-based undo is a convenience, not a security boundary. Claude Code's rewind does not track files changed only by Bash commands ([docs](https://code.claude.com/docs/en/checkpointing)). Gemini CLI keeps a shadow Git repository, but of project files only ([docs](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/checkpointing.md)). Use Git for reviewable diffs and VM forks for undo.

### What can never be undone

- **Disclosure.** For a leaked secret, GitHub's advice is to revoke or rotate it first; pushed data may survive in clones, forks, and cached views ([GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)).
- **Publication.** An npm name and version can never be reused, even after unpublishing ([npm](https://docs.npmjs.com/policies/unpublish)).
- **Anything a third party acted on**: messages, payments, deployments, and triggered webhooks.
- **Consistency with the outside.** Restoring the disk does not restore a remote database or branch. The **Agent** may then repeat an external action it no longer remembers. **Inference:** the log of external actions must live in **Run State**, never only on the **Runner** disk.

## 2. Leaving the sandbox

### What the built-in Sprite controls see

Our earlier research described egress rules as DNS-based. In Sprites 2, they go further ([egress policies](https://docs.fly.io/sprites/sprites-2/egress-policies.md)):

- With rules set, HTTPS is **decrypted and re-signed**, and rules can match domain, method, and path. Path rules never see the query string.
- Only DNS, HTTP, and HTTPS pass by default, so Git over SSH is blocked unless opened. Address rules bypass inspection.
- A Sprite cannot change its own policy.
- Fly itself warns that a policy limits **where** a Sprite connects, **not what data leaves**, and that presets such as `source-hosting` accept pushes and gists.

Connectors keep tokens out of the Sprite, and their documented access policy filters by Sprite and **path** ([connectors](https://docs.fly.io/sprites/concepts/connectors.md)). We found no method or body filter. **Inference:** reading and creating GitHub issues use the same path, so a connector rule cannot separate them. The pages we read also describe no per-request log or decision callback for Glade.

**Conclusion:** use Sprite policy as the hard outer wall and allow only Glade's own proxy through it. Glade's proxy holds the credentials and classifies requests. Avoid broad presets and address rules.

### What Glade's proxy can and cannot classify

- **Git over HTTPS: good.** Fetches and pushes use different services; a push POSTs to `git-receive-pack` ([HTTP protocol](https://git-scm.com/docs/http-protocol)). Each update lists the old ID, new ID, and ref name, and a zero new ID means deletion ([pack protocol](https://git-scm.com/docs/pack-protocol)). The proxy can enforce repository and branch rules. Detecting a force push also needs commit ancestry, so rely on GitHub rulesets, which can [block force pushes and restrict deletions](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets).
- **REST: fair.** Method and path usually show the action, not whether the user wanted it.
- **GraphQL: poor without body parsing.** GitHub uses one endpoint, and queries and mutations are both POST ([docs](https://docs.github.com/en/graphql/guides/forming-calls-with-graphql)).
- **MCP: poor at the network layer.** Remote servers use one endpoint, with each message a POST ([transport spec](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports)). Broker MCP in the **Control Plane**, where the tool name and arguments are plain. `readOnlyHint` and `destructiveHint` are hints that clients must not trust from untrusted servers ([schema](https://modelcontextprotocol.io/specification/2025-11-25/schema)); use them only to raise risk, never to lower it.
- **Encoded or encrypted payloads: invisible.** A secret scanner misses a secret the **Agent** has encoded. This is why recording sensitive *reads* matters.
- **Memory and Outbox: not network effects.** Both belong to the **Control Plane**, so a **Runner** restore does not touch them, and they need their own checks.

## 3. Where the hypothesis breaks

1. **Persistence.** Poisoned scripts, hooks, dependency caches, CI files, agent instruction files, and **Memory** act in a later **Run**. Claude Code's docs warn that a script written by a sandboxed command can later run outside the sandbox ([setup](https://code.claude.com/docs/en/sandbox-setup)), and that files planted in `.git` may run the next time Git does ([reference](https://code.claude.com/docs/en/sandbox-reference)).
2. **Reads.** The dangerous step may be reading a secret; the later request can look ordinary.
3. **Allowed destinations.** Exfiltration to an allowed host leaves through an approved door.
4. **Undo needs detection.** Without a trigger, nobody restores. And a restore also destroys all good work since the checkpoint.
5. **Promotion of results.** The useful output must leave eventually. If the user merges and runs it, the sandbox no longer protects anyone.
6. **Local Runners.** An OS-sandboxed local **Runner** has no equivalent whole-machine checkpoint, so the shortcut must be off there.
7. **Budgets.** Compute and model spend cannot be refunded by a rollback.

**What others do.** OpenAI's Codex is closest to the hypothesis: most actions already permitted by the sandbox run without separate review, and Auto-review handles escalations, unapproved network access, out-of-bounds edits, and some MCP calls ([Auto-review](https://learn.chatgpt.com/docs/sandboxing/auto-review)). It still protects `.git`, `.codex`, and `.agents` inside the writable area ([security docs](https://learn.chatgpt.com/docs/agent-approvals-security)). Anthropic moved the other way: from Claude Code v2.1.345, "sandboxed, so auto-allow" no longer approves commands in auto mode, where a classifier reviews actions ([setup](https://code.claude.com/docs/en/sandbox-setup)). The page does not give the reason.

## 4. Rules

### Shell parsers

We parsed 30 harmless sample strings with four libraries, executing none of them. Timing is for one short command on one laptop, and is only an order of magnitude.

| Parser | Use from | Observed | Verdict |
| --- | --- | --- | --- |
| [tree-sitter-bash](https://github.com/tree-sitter/tree-sitter-bash) 0.25.1 (MIT) | Rust, TS (WASM) | About 5 µs. Leaves quoting undecoded (`c""u'r'l`). Errors on valid Bash such as `{curl,…}` and `<>/dev/tcp`, which is safe if errors mean "not settled" | **Recommended gatekeeper**; Codex uses it the same way |
| [unbash](https://github.com/webpro-nl/unbash) 6.0.6 (ISC) | TS | About 1 µs. Decodes `$'\x63…'` and split quotes to `curl`; typed tree, finds nested commands | **Recommended extractor** in TS; young, small project |
| [sh-syntax](https://github.com/un-ts/sh-syntax) 0.8.7 (MIT) | TS (WASM of Go's [mvdan/sh](https://github.com/mvdan/sh)) | About 10 µs. Rejects broken input; mature Go core | Good second opinion |
| [shell-quote](https://github.com/ljharb/shell-quote) 1.12.0 (MIT) | TS | A tokenizer: turns `$a$b` into an empty string and leaves `"$(curl …)"` as plain text | Not sufficient alone |
| [brush-parser](https://github.com/reubeno/brush) 0.5.0 (MIT) | Rust | Not tested (no Rust toolchain) | Candidate if the checker is written in Rust |

Avoid `mvdan-sh` ([deprecated in favour of `sh-syntax`](https://github.com/mvdan/sh/issues/1145)) and `destructive_command_guard`, whose [licence rider](https://github.com/Dicklesworthstone/destructive_command_guard/blob/main/LICENSE) denies rights to OpenAI, Anthropic, and those acting for them, which is unsuitable for a public project.

**The design matters more than the parser.** Copy Codex's allowlist approach: split a script only if it contains plain words joined by `&&`, `||`, `;`, or `|`. Variables, substitutions, redirections, wildcards, and control flow make the whole script unsplittable ([rules](https://learn.chatgpt.com/docs/agent-configuration/rules), [source](https://github.com/openai/codex/blob/main/codex-rs/shell-command/src/bash.rs)).

Our approximate port rejected 20 of the 30 samples, including every expansion trick, and passed 10. **Six of those ten hid their real action behind a launcher:** `eval '…'`, `bash -c '…'`, `python3 -c '…'`, `trap '…'`, `make test`, and `npm test`. (The samples were chosen to be hard; this is not a coverage rate.) So a plain parse is necessary but not enough. Each program also needs an **option grammar**, and launchers and unknown programs or flags must never count as settled.

**Blind spots no parser closes:**

- **Text is not behaviour.** Adversa AI reported that 10 of 11 open-source agents could be bypassed because guards check text that Bash later rewrites. Even the best design left quoted substitutions and unusual flags open ([GuardFall](https://adversa.ai/blog/opensource-ai-coding-agents-shell-injection-vulnerability/)).
- **Different shells.** A Claude Code flaw came from misreading Zsh-only redirection ([CVE-2026-24053](https://nvd.nist.gov/vuln/detail/CVE-2026-24053)). Our Bash parsers also accepted `>!` with Bash meaning. Run exactly the shell you parse: a pinned Bash, no user startup files.
- **State and time.** DeepMind lists dynamic indirection, obfuscated interpreters, values split across steps, delayed background shells, and nested containers (§9.1).
- **Programs that run code.** Tests, build files, and package scripts execute whatever the **Agent** just wrote.

This is where the disposable fork pays off: an opaque `npm test` can be allowed there *without understanding it*, because egress and promotion are still checked. Claude Code's docs likewise say Bash rules are not a security boundary around a program ([permissions](https://code.claude.com/docs/en/permissions)).

### Secret scanners

- **[Kingfisher](https://github.com/mongodb/kingfisher) is the best fit** (Apache-2.0): it embeds in both Rust and Node.js, and its SDK detection runs offline in-process. Keep live validation off; it contacts the provider.
- **Gitleaks** remains fine for pre-push checks, but its README now says it is [feature complete, with security patches only](https://github.com/gitleaks/gitleaks); its author moved to [Betterleaks](https://github.com/betterleaks/betterleaks) (MIT, Go).
- Also check for **exact matches** of secrets Glade holds. **Inference:** this catches custom tokens patterns miss, but still not encoded ones.

### Policy engines

[Cedar](https://github.com/cedar-policy/cedar) (Apache-2.0) is the best match: a Rust crate, an official [WASM package for TypeScript](https://www.npmjs.com/package/@cedar-policy/cedar-wasm), default deny, and `forbid` always overriding `permit` ([semantics](https://docs.cedarpolicy.com/auth/authorization.html)). [Regorus](https://github.com/microsoft/regorus) runs Rego in Rust, with a WASM binding example. Neither parses shell commands; both only decide on facts Glade has already extracted. **Start with typed rules in code** and "strictest result wins". Add Cedar when users need to write their own policies.

## 5. Lookups

| Service | Free limit and terms | Reveals | Use |
| --- | --- | --- | --- |
| [OSV API](https://google.github.io/osv.dev/faq/) | No rate limit today; target p50 ≤300 ms, p95 ≤1 s for a query; 99.9% availability target | Package, version, IP | **Default for known-bad packages** |
| [OSV data dump](https://google.github.io/osv.dev/data/) | Free download; licences vary by source. Zips today: npm 226 MB, PyPI 39 MB, crates.io 4 MB | Nothing per lookup | **Best for private work** |
| [deps.dev v3](https://docs.deps.dev/api/v3/) | No key in examples; **no published quota found**; Google API terms; caching expressly allowed | Package, version, IP | Age, deprecation, advisories for 7 ecosystems |
| [Safe Browsing](https://developers.google.com/safe-browsing/terms) | Free, but **non-commercial only** ("not for sale or revenue generating") | Full URL, or a 4-byte hash prefix with `hashes.search` | **Not as a built-in default** |
| [Google Web Risk](https://cloud.google.com/web-risk/pricing) | Commercial use. Lookup: 100,000 calls/month free, then $0.50 per 1,000. Hash-based lookups cost **$50 per 1,000** | Full URL; [no latency guarantee](https://cloud.google.com/web-risk/docs/overview) | Optional; host only, query removed |
| [Cloudflare 1.1.1.2](https://developers.cloudflare.com/1.1.1.1/setup/) | Free malware-blocking DNS, no key; no quota found | Domain name; [logs deleted within 25 hours](https://developers.cloudflare.com/1.1.1.1/privacy/public-dns-resolver/) | **Default for domains**, set as the proxy's resolver |
| [URLhaus](https://abuse.ch/terms-of-use/) | Free for not-for-profit use; commercial use may need a paid plan | URL or host | Optional, user's own key |
| [VirusTotal public API](https://docs.virustotal.com/reference/public-vs-premium-api) | 500/day, 4/minute; **no commercial products** | URL or hash | No |
| [GitHub REST](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api) | 60/hour without login, 5,000/hour with a token | Repository name | Repository age, forks, commit reachability |

At 1,000 calls a day, even one URL lookup per call is about 30,000 a month, inside Web Risk's free tier. The issue is privacy, not price.

**Measured once, from one location:** after a 3.3 s first call, deps.dev took 0.11–0.51 s; OSV took 0.30–0.36 s (six new connections each). DeepMind saw a 59 ms median but **15.2 s p99** for its package checks because of retries (Table 5.2). Use a cache and a timeout of about 2 seconds, then treat the call as unsettled.

**Rules for using lookups:**

- **A clean result is not proof of safety.** New domains and packages have no record. A lookup may deny a call or raise its risk; it should allow only together with an allowlist or minimum-age rule.
- **Missing means unsettled.** deps.dev returned "version not found" for `event-stream` 3.3.6, a release OSV still flags. Never read 404 as clean.
- **Check at the registry proxy, not only the command.** `npm install` names no packages, and transitive dependencies never appear in the command. [Aikido Safe Chain](https://github.com/AikidoSec/safe-chain) shows the pattern: a proxy that blocks known malware and packages under 48 hours old. It is AGPL-3.0, so treat it as a reference or a separate process pending a licence decision.
- **Add an age rule.** npm has `min-release-age`, and `strict-allow-scripts` for install scripts, but command-line settings override project settings ([npm config](https://docs.npmjs.com/cli/v11/using-npm/config)). The **Agent** could therefore switch them off; enforce age at the proxy too.
- **Never look up private names.** Query only packages from public registries, and strip paths and queries from URLs.

## 6. Recommended starting design

1. **Fork per Run** from a reviewed template; delete or cold-stop it at the end. No checkpoint per call.
2. **Hard denies** in code: protected paths, known secrets in outgoing data, forbidden hosts, budget caps.
3. **Settle inside the fork:** allow local effects, even opaque ones, while real credentials stay outside.
4. **Settle at egress:** Glade's proxy applies host, method, path, Git-ref, and package rules, then lookups. Anything else goes to **Action Review**.
5. **Settle at promotion:** export a diff, never the disk. Scan it, stop on protected paths, and attach provenance. Plain source changes go to the normal human or CI review.
6. **Persist the Security State** across **Runs**: origin and taint of each kept file and **Memory** entry, plus past denials. This targets the exact gap DeepMind names as future work (§9.1).
7. **Log-only first.** Record which layer would settle each call, and replay cross-**Run** attacks in the prototype.

This does not remove taint tracking or the model tiers. It shrinks what reaches them. The whole design is **Inference** from the evidence above and needs the prototype to test it.

## 7. Not verified

- Sprites 2 restore time and reliability under load; whether failures reported on the earlier version persist; whether code inside a Sprites 2 Sprite can restore or delete checkpoints.
- Whether connector traffic is subject to, or logged by, a Sprite's network policy.
- Any quota for deps.dev or 1.1.1.2, and whether 1.1.1.2's general website terms suit automated product use.
- Whether Glade would count as "non-commercial" for Safe Browsing. An open-source tool run by a business user is unclear; we assume not.
- Kingfisher's accuracy and speed on tool calls, and brush-parser's behaviour.
- Glade's own settle rate. No source gives one for a design like this.
- DeepMind's and Adversa's results, which are self-reported; we did not reproduce them.
