<div align="center">

# AIAP 2.0 — Autonomous Penetration Testing & Security Research Platform (Community Distribution)

[**简体中文**](README.md) | **English**

**Pure-Go Single-Binary Elden Agent Engine · Multi-Role Blackboard Coordination · Per-Project Simulation & Forensics Sandbox · Full-Traffic MITM & Leak-Proof Egress Relay · Cross-Project Experience Memory**

![Version](https://img.shields.io/badge/Release-v2.0.1-10B981?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Linux%20amd64%20(Docker)-00ADD8?style=flat-square)
![Engine](https://img.shields.io/badge/Agent%20Engine-Elden%20(Pure%20Go)-F97316?style=flat-square)
![Distribution](https://img.shields.io/badge/Distribution-Offline%20Installer-6366F1?style=flat-square)

> This repository is the **official public distribution channel for AIAP 2.0 offline installers** (pure hardened offline installers, built-in knowledge base, and documentation only — no source code is hosted here).
>
> 👉 [**Download v2.0.1 Offline Installer (Releases)**](https://github.com/1inc5o/aiap-community/releases/tag/v2.0.1) ｜ 📖 [**Complete User Guide (USER_GUIDE.en.md)**](docs/USER_GUIDE.en.md)

</div>

---

## Overview

**AIAP (Autonomous Intelligent Attack & Assessment Platform)** is an **end-to-end autonomous penetration testing platform** purpose-built for authorized red-team engagements, bug bounty / SRC hunting, source-code auditing, and binary reverse engineering.

Unlike single-prompt wrapper scripts, AIAP 2.0 adopts a production-grade distributed architecture — **Control Plane + Execution Nodes + Pure-Go Elden Workers + Per-Project Sandboxes** — uniting autonomous reconnaissance, vulnerability discovery, independent blind verification, visual forensics, traffic governance, real-IP leak prevention, and cross-project experience distillation into an observable, human-steerable, reproducible workflow.

<p align="center">
  <img src="docs/images/01-dashboard.png" alt="AIAP 2.0 Command Center" width="96%" />
  <br />
  <em>Command Center: Global engagement posture, 14-day output trends, model gateway health, and real-time threat score</em>
</p>

---

## Core Capabilities

### 1. Pure-Go Single-Binary Elden Engine & Multi-Role Blackboard Coordination
- **Zero Python/Node Runtime Dependencies**: Workers ship as a single pure-Go binary (**Elden**) featuring a 6-state deterministic agent loop, `COLD-N` large-output disk offloading to prevent context blowup, Batch-Epoch compression, asynchronous background tasks, Deferred Tools, a live Steering inbox, and a native Streamable HTTP MCP client.
- **Reasoner / Explorer / Verifier Separation of Duties**:
  - **Reasoner**: Plans prioritized `Intents` from bounded blackboard projections and the coverage ledger — avoiding idle loops and duplicate work.
  - **Explorer**: Loads knowledge-base skills and historical experience on demand to perform asset discovery, Web/API exploitation, code auditing, and binary reversing, writing verifiable `Facts` and `Findings` to the project blackboard.
  - **Verifier**: Performs independent blind reproduction and counterfactual validation for every finding to eliminate false positives, capturing visual evidence via the sandbox and emitting `verified / failed / inconclusive` verdicts.

<p align="center">
  <img src="docs/images/02-project-warroom.png" alt="Project War Room & Built-in Sandbox" width="96%" />
  <br />
  <em>Project War Room: Operational loop, 14 asset clue categories & coverage ledger, built-in sandbox status, and Human-in-the-Loop Copilot</em>
</p>

### 2. Milestone Finding Consolidation + Data-Driven Evidence Cards + Offline Reports
- **Root-Cause Deduplication & Milestone View**: Organizes findings into **M3 Deep Exploitation & Control → M2 Auth & Boundary Bypass → M1 Exposure & Misconfiguration** with one-click flat-list toggle. HTML reports group by class while preserving full reproduction steps and evidence for every individual finding; write-time checks only reject definite duplicates.
- **Data-Driven Visual Evidence (No Manual Burp Screenshots Needed)**:
  - Automatically renders **Burp-style dual-pane Request / Response packet cards** from captured traffic (with payload highlighting and 2× PNG export);
  - Captures **real sandbox terminal screenshots** (`sandbox-ev cmd` / `run`) instead of drawing terminal cards from prose;
  - Captures **Headless Chromium live screenshots** with `alert/confirm/prompt` interception, verification banners, and highlight boxes for XSS and visual impact, exporting **self-contained offline HTML / Markdown / ZIP pentest reports**.

<p align="center">
  <img src="docs/images/03-findings-milestones.png" alt="Findings Milestone View" width="96%" />
  <br />
  <em>Findings Center: Focus on M3/M2/M1 attack milestones with automatic deduplication and verification pass rates</em>
</p>

### 3. Per-Project Forensics Sandbox + Anti-Agent Sample Isolation + Auth Handoff
- **Per-Project Sandbox**: Runs Headless Chromium visual evidence capture, terminal screenshots, QEMU multi-arch emulation, and local verification services.
- **Ephemeral Sample Execution Containers**: Untrusted binaries, firmware, and scripts from targets execute inside disposable containers with zero credentials, zero host mounts, and bounded in-memory filesystems, supporting multi-condition differential runs (network / user / tracer).
- **Human-in-the-Loop Auth Handoff & Copilot**: When a Worker encounters SSO, SMS OTP, QR login, CAPTCHA, or scope ambiguity, it requests human help. Operators log in directly inside the built-in sandbox browser and save session state back to the Worker, or steer the mission and dispatch side tasks via the embedded Copilot panel.

### 4. Full-Traffic MITM Capture + Zero-Token Exoskeleton + Leak-Proof Egress Relay
- **Always-On Project MITM Gateway**: Losslessly streams and logs all Worker and Sandbox HTTP(S) traffic (decrypting in-scope hosts with credential masking + HMAC-SHA256 credential fingerprints, while recording tunnel metadata for out-of-scope HTTPS).
- **Zero-Token Passive Exoskeleton**: Asynchronously inspects captured traffic out-of-band at zero LLM token cost to uncover hidden APIs, SourceMaps, hardcoded secrets, and unauthenticated / cross-identity IDOR diffs.
- **Strict Scope & Real-IP Leak Prevention**:
  - Target scopes support wildcard domains, explicit ports (`example.com:8443`), and CIDR subnets (`10.0.0.0/24`).
  - Built-in `mihomo` egress relay supports Clash/Mihomo subscriptions, automatic failover, and **one-click live exit IP & geolocation checks**. When egress relay is enabled in Docker mode, Workers and Sandboxes are automatically placed on an internal-only Docker network with no direct internet route — blocking `nmap`, `nuclei`, `nc`, and raw sockets from ever leaking the node's real IP.

<p align="center">
  <img src="docs/images/06-egress-relay.png" alt="Egress Relay & Live Exit IP Verification" width="96%" />
  <br />
  <em>Egress Relay: Built-in mihomo core, automatic failover, network-level leak isolation, and live exit IP probe</em>
</p>

### 5. 680+ Built-in High-Precision Fingerprints + 93 Preloaded Skills + Experience Memory
- **680+ Built-in Fingerprints (Node-Side Unified Identification)**: Offline zero-extra-packet fingerprinting once per `host:port` as traffic is stored — covering web servers, API gateways, Java middleware, enterprise OA/ERP suites, DevOps/cloud-native stacks, VPN/bastion/security appliances, databases/BI, and **AI/LLM infrastructure (Ollama, Dify, FastGPT, ComfyUI, vLLM, Ray, One API, etc.)**, supporting icon hashes and non-2xx pages, compatible with EHole / 0x727 Finger / Wappalyzer JSON imports.
- **PoC Template Library**: Supports online `nuclei-templates` sync and incremental offline bundle imports, protecting custom templates and pushing updates to execution nodes automatically.
- **93 Out-of-the-Box Security Skills**: Pre-bundled directly inside the installer covering Web/API, cloud-native, containers, CI/CD, mobile, reverse engineering, code auditing, and WAF bypass — automatically seeded on first boot.
- **Evidence-Verified Experience Memory**: Distills only blackboard-verified methodologies into reusable playbooks partitioned by `redteam / ctf / src / general`, with version history, rollback, and automatic opening-turn seeding.

<table>
  <tr>
    <td width="50%">
      <img src="docs/images/04-vuln-fingerprints.png" alt="Vulnerability & 289 Built-in Fingerprint Library" />
      <p align="center"><em>Vulnerability Library & 289 High-Precision Built-in Fingerprints</em></p>
    </td>
    <td width="50%">
      <img src="docs/images/05-knowledge-base.png" alt="93 Preloaded Security Knowledge Base Skills" />
      <p align="center"><em>93 Preloaded Security Knowledge Base Skills</em></p>
    </td>
  </tr>
</table>

### 6. Built-in Offensive Infrastructure & Version Governance
- **Pure-Go OOB / OAST Platform**: Built-in HTTP / DNS / TCP·LDAP / SMTP out-of-band listeners with one-click console self-test.
- **Public Disposable Mailbox Aggregator**: Automatically fetches temporary inboxes and extracts registration/reset OTP codes.
- **Multi-Model Gateway & Key Pool Failover**: Anthropic & OpenAI-compatible protocols, lossless streaming passthrough, per-key cooldown rotation, and project-level token/cost accounting.
- **Version Management & Online Updates (Left Sidebar `System → Version Management`)**:
  - **Community Edition (Free, No License Required)**: Works out of the box with up to **3 Execution Nodes** and a **node capacity cap of 10 per node**, including all core capabilities.
  - **Internal Edition (Frontier Feature Preview — stabilized capabilities are synced back to Community Edition)**: Uses an offline Ed25519 signed license to unlock unlimited nodes/capacity and early-access previews; `Version Management` also provides one-click update checks, SHA-256 verified background downloads, and lossless host upgrades.

---

## System Architecture

```mermaid
flowchart LR
    Web["aiap-web<br/>Web Console"] -->|HTTPS / SSE| API["aiap-api<br/>REST · Model Gateway · Embedded Copilot<br/>Vuln DB · 680+ Fingerprints · 93 Skills"]
    API --> PG[(PostgreSQL 17)]
    API -->|gRPC| Disp["aiap-dispatcher<br/>Project / Epoch Scheduler<br/>Embedded Storage gRPC"]
    Disp <-->|gRPC BiDi Stream| Node["aiap-node<br/>SQLite Blackboard · Local LLM Proxy<br/>MITM Gateway · Exoskeleton · mihomo<br/>Memory · OOB / Mailbox"]
    Node -->|Isolated Net aiap-scope-*| Worker["aiap-worker (Elden)<br/>Pure-Go Autonomous Agent"]
    Node -->|Isolated Net aiap-scope-*| Sandbox["aiap-sandbox<br/>Chromium Forensics · Auth Handoff<br/>Ephemeral Sample Containers"]
    Worker -->|Sole Egress HTTP_PROXY| Node
    Sandbox -->|Sole Egress HTTP_PROXY| Node
    Node -->|mihomo / Direct| Target(("Authorized Target Assets"))
```

---

## Quick Installation & Deployment

### Prerequisites
- **OS**: Linux `x86_64` (`amd64`), Ubuntu 22.04+ / Debian 12+ / Rocky Linux 9+ recommended
- **Docker**: Docker Engine `>= 24.0` + Docker Compose v2 plugin
- **Hardware**: For single-host Control Plane + Execution Node deployment, `>= 8 vCPU`, `>= 16 GB RAM`, and `>= 40 GB` free disk space are recommended

### Download & One-Command Install (`v2.0.1`)

Download all release artifacts from [**Releases v2.0.1**](https://github.com/1inc5o/aiap-community/releases/tag/v2.0.1) (the installer bundles all Control Plane images, the `amd64` Execution Node package, the Elden Worker image, the Forensics Sandbox image, and all 93 security skills):

```bash
# 1. Merge split archives and verify SHA-256 checksums
cat aiap-control-plane-2.0.1-linux-amd64.tar.gz.part* > aiap-control-plane-2.0.1-linux-amd64.tar.gz
sha256sum -c SHA256SUMS-2.0.1.txt

# 2. Extract and run the installer (auto-generates random secrets, initializes DB, and seeds 93 skills)
tar -xzf aiap-control-plane-2.0.1-linux-amd64.tar.gz
cd aiap-control-plane-2.0.1-linux-amd64
./bin/install.sh
```

After installation, follow these 4 steps to launch your first autonomous pentest (see the [**Complete User Guide**](docs/USER_GUIDE.en.md) for details):
1. Open `https://<SERVER_IP>:8088` in your browser and complete initial admin setup (or check the install log for credentials).
2. Go to **Settings → Gateway Config** (`设置 → 网关配置`) and add your LLM API Key pool (Anthropic or OpenAI-compatible).
3. Go to **Settings → Sidecar Worker** (`设置 → 协同 Worker`) and configure the **Human-in-the-Loop Copilot & Side-Task model** *(required before using the in-project Copilot chat panel)*.
4. Go to **Infrastructure → Execution Nodes** (`执行节点`) to copy the one-command node installer and connect your first node; optionally configure **Settings → Egress Relay** (`设置 → 流量中转`) and click **Probe Exit IP** to verify exit routing.

> **📖 Recommended Reading**: New users should read the [**AIAP 2.0 User Guide**](docs/USER_GUIDE.en.md), covering model gateways, Sidecar Worker (Copilot) setup, node capacity, target scope & sandbox auth handoff, behavior management, vulnerability/fingerprint/skill/memory libraries, online upgrades, and troubleshooting.
>
> **Standalone Knowledge Base Archive**: All 93 skills are pre-bundled and auto-imported by the installer. `aiap-knowledge-base-2.0.1.tar.gz` is provided separately in the Release for upgrading older instances or selective import.

---

## Disclaimer & Legal Compliance

This software is strictly intended for **explicitly authorized** security assessments, red-team exercises, bug bounty / SRC research, and defensive security studies. Users must comply with all applicable laws and engagement scope boundaries. Unauthorized scanning, exploitation, or attack activity is strictly prohibited.
