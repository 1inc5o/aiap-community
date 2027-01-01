# AIAP v2.0 User Guide

[**简体中文**](USER_GUIDE.md) | **English** · [Back to Repository Home](../README.en.md)

> This guide is written for security engineers and administrators deploying and operating **AIAP (Autonomous Intelligent Attack Platform) v2.0** for the first time. It covers initial setup, model & node onboarding, autonomous pentesting workflows, Human-in-the-Loop Copilot configuration, egress relay, behavior governance, version management & online upgrades, and FAQ troubleshooting.

---

## Table of Contents

1. [First-Time Deployment & Quick Start (4 Essential Steps)](#1-first-time-deployment--quick-start-4-essential-steps)
2. [Model Gateway Configuration (Settings → Gateway Config)](#2-model-gateway-configuration-settings--gateway-config)
3. [Execution Node Onboarding & Capacity Management](#3-execution-node-onboarding--capacity-management)
4. [Human-in-the-Loop Copilot Setup & Usage (Important: Configure Sidecar Worker First)](#4-human-in-the-loop-copilot-setup--usage-important-configure-sidecar-worker-first)
5. [Creating & Running Autonomous Pentest Projects](#5-creating--running-autonomous-pentest-projects)
6. [Authorized Target Scope, Strict Scope & Built-in Sandbox](#6-authorized-target-scope-strict-scope--built-in-sandbox)
7. [Behavior Management & Sample Budget (Settings → Behavior)](#7-behavior-management--sample-budget-settings--behavior)
8. [Egress Relay & Exit IP Verification (Settings → Egress Relay)](#8-egress-relay--exit-ip-verification-settings--egress-relay)
9. [Infrastructure & Capability Libraries (Vuln DB / KB / Memory / MCP / OOB / Mailbox)](#9-infrastructure--capability-libraries-vuln-db--kb--memory--mcp--oob--mailbox)
10. [Finding Verification, Visual Evidence Cards & Report Export](#10-finding-verification-visual-evidence-cards--report-export)
11. [Version Management, Online Updates & Internal License (System → Version Management)](#11-version-management-online-updates--internal-license-system--version-management)
12. [Troubleshooting & FAQ](#12-troubleshooting--faq)

---

## 1. First-Time Deployment & Quick Start (4 Essential Steps)

After installing the offline bundle (`./bin/install.sh`), open `https://<CONTROL_PLANE_HOST>:8088` in your browser:

1. **Initialize Administrator Account**: On first visit, set the `admin` display name and a strong password (at least 12 characters).
2. **Configure Model Key Pools (Required)**: Navigate to **System → Settings → Gateway Config** (`系统 → 设置 → 网关配置`), create a Key Pool, and verify connectivity with **Test** (used by primary pentest Workers and Fast Models).
3. **Configure Human-in-the-Loop Copilot Model (Strongly Recommended)**: Navigate to **System → Settings → Sidecar Worker** (`系统 → 设置 → 协同 Worker`) and bind a verified model for the Copilot chat panel, side tasks, and post-engagement memory review. **Without configuring this page, the in-project Copilot chat will not be able to respond.**
4. **Connect an Execution Node (Required)**: Navigate to **Infrastructure → Execution Nodes** (`执行节点`), copy the one-command node installer, and run it on a Linux `x86_64` Docker host (Community Edition supports up to **3 nodes** with a **node capacity cap of 10 per node**). Once the node status shows **Online**, go to **Operations → Projects** (`作业 → 项目`) to launch your first engagement.

---

## 2. Model Gateway Configuration (Settings → Gateway Config)

AIAP includes a unified Model Gateway that proxies, sanitizes, and accounts for all Worker LLM calls, supporting multi-key rotation and automatic failure cooldowns.

- **Create a Key Pool**:
  - Choose the upstream protocol (OpenAI-compatible or Anthropic-compatible) and specify the API Base URL.
  - Add one or more API Keys (configure failure thresholds, cooldown durations, and rotation policy).
  - Add available model IDs under **Model Mapping** (e.g., a primary reasoning model plus a low-cost fast model).
- **Connectivity Test**: Click **Test** (`测试`) and confirm green status before selecting the pool in Projects or Sidecar Worker settings.
- **Dual-Model Cost Optimization**: When creating a project, assign both a **Primary Reasoning Model** and a **Fast Model**. Routine exploration and summarization steps automatically route to the Fast Model, substantially reducing token cost.

---

## 3. Execution Node Onboarding & Capacity Management

The Control Plane handles scheduling and storage, while pentest Workers, MITM Traffic Gateways, Forensics Sandboxes, and Experience Memory run on **Execution Nodes**.

- **Add a Node**:
  1. Open **Execution Nodes** (`执行节点`) and click **Add Node** (`接入节点`) to copy the generated install command.
  2. Run the command on a Linux `amd64` host with Docker `>= 24.0`. The script pulls the offline node bundle directly from your Control Plane and loads `aiap-node`, `aiap-worker`, and `aiap-sandbox`.
  3. Within seconds, the node registers and appears as **Online** with its version info.
- **Dynamic Node Capacity Adjustment**: Adjust a node's concurrency capacity (`max_workers`) directly on its card — changes take effect immediately without restarting the node.
  - **Community Edition**: Free with no license required; supports up to **3 execution nodes** and a **per-node capacity cap of 10**.
  - **Internal Edition**: Importing a valid offline Ed25519 License removes both the node count cap and the per-node capacity cap.
- **Single-Host Deployment Tip**: When the Control Plane and Execution Node run on the same host, ensure the node's `docker-compose.override.yml` exposes port `8085` on loopback (e.g., `127.0.0.1:18085:8085`) and always start it via `docker compose up -d aiap-node` (without `-f docker-compose.yml`). Verify `AIAP_NODE_HTTP_URL` and `AIAP_NODE_HTTP_TOKEN` match between Control Plane `.env` and Node `.env` so Memory, Traffic, and Egress Relay management work seamlessly.

---

## 4. Human-in-the-Loop Copilot Setup & Usage (Important: Configure Sidecar Worker First)

AIAP's Human-in-the-Loop workflow consists of three integrated features: the **Copilot Chat Panel**, **Side Tasks**, and **Proactive Auth Handoff / Help Requests**.

### 4.1 Required First-Time Setup
> ⚠️ **Common New-User Pitfall**: Configuring API keys in **Gateway Config** alone does **not** automatically enable the Copilot chat panel!

1. Navigate to **System → Settings → Sidecar Worker** (`系统 → 设置 → 协同 Worker`).
2. Under **Copilot & Review Model** (`人机协同与复盘模型`), select a tested Key Pool and Model. This configuration powers both the in-project Copilot chat and post-engagement Experience Memory review.
3. Under **Side Task Configuration** (`支线任务配置`), optionally assign a dedicated model for independent side-task Workers dispatched from chat, then click **Save**.

### 4.2 Effective In-Project Copilot Workflows
- **Open the Panel**: On any Project detail page, click the bottom-right **Copilot** floating button or the top-right toggle.
- **Reference Blackboard Nodes with `@`**: Type `@` in the chat input and use arrow keys to reference specific `Findings`, `Facts`, or `Intents` for targeted analysis (e.g., asking Copilot to evaluate exploit chains or design verification tests).
- **Dispatch Side Tasks**: Ask Copilot to inspect a specific endpoint or audit a code path. Copilot generates a **Side Task Draft Card**; once approved, a standalone Sidecar Worker executes it without interrupting the main pentest loop.
- **Auth Handoff (Interactive Login Takeover)**: When a Worker hits SSO, CAPTCHA, SMS OTP, or MFA, it raises an **Auth Handoff** request in the top notification bar. Click **Open Sandbox Login** (`打开沙箱登录`) to complete authentication manually in the built-in browser and save Cookies/Tokens — the Worker automatically resumes with the authenticated session.
- **Pending Requests & Notifications**:
  - The pending-items strip at the top of Copilot supports one-click **Collapse / Expand** (`收起 / 展开`) and **Dismiss All** (`全部忽略`) so it never obscures chat output.
  - **Dismiss All** only clears reminders (finding review, auto-pause, start failure, node offline). Login handoffs, Worker questions, and model failures need your answer, so they stay until you handle them one by one.
  - The top-bar notification dropdown supports **Click-to-Mark-Read**, **Mark All Read** (`一键已读`), and **Dismiss All** (`全部忽略`). Manually paused or completed projects no longer generate stale review prompts.
  - After a manual pause, login handoffs and Worker questions stay open and do not expire, so you can fetch an account and answer later. Answering does not start the project; Workers use the answer once you click Start.

---

## 5. Creating & Running Autonomous Pentest Projects

Go to **Operations → Projects** (`作业 → 项目`) and click **New Project** (`新建项目`):

1. **Basic Info & Mission Brief**: Provide a project name, target context, and clear testing objectives.
2. **Operation Mode**:
   - `Red Team (redteam)`: Default mode focused on asset discovery, vulnerability chaining, and privilege escalation.
   - `Bug Bounty / SRC (src)`: Focuses on high-impact reportable findings, clear reproduction evidence, root-cause deduplication, and milestone output.
   - `CTF (ctf)`: Tuned for reverse engineering, pwn, web, and crypto flag solving.
   - `General (general)`: General-purpose source code auditing, firmware analysis, and custom assessments.
3. **Engine & Concurrency**: Uses the pure-Go single-binary **Elden** reasoning engine by default; configure Worker concurrency and reasoning effort (`low / medium / high / max`).
4. **Initial File Uploads**: If your engagement involves source archives, firmware images, APKs, or target lists, upload them to `inputs/` during creation — the platform waits until all files are synced before starting the first Worker.
5. **Live Control & Steering**: Pause, resume, inject live **Project Hints** (`项目提示`) to steer focus, and enforce hard Token / Cost budgets at any time.

---

## 6. Authorized Target Scope, Strict Scope & Built-in Sandbox

### 6.1 Authorized Target Scope (`Traffic Scope`)
- Supports exact domains (`app.example.com`), wildcards (`*.example.com`), explicit ports (`api.example.com:8443`), and CIDR subnets (`10.0.0.0/24`, `10.0.0.0/24:443`).
- In-scope HTTPS traffic is losslessly decrypted and logged by the project MITM gateway; out-of-scope HTTPS only records tunnel metadata without decryption or active testing.

### 6.2 Strict Scope (`严格作用域`)
- Once a Target Scope is configured, you can toggle **Strict Scope** ON.
- The Execution Node creates an isolated Docker network (`--internal`, zero direct internet routing) for the project. The project gateway becomes the **sole network exit** for Workers and Sandboxes; any out-of-scope IP, domain, or port (including direct `nc`, `nmap`, or `nuclei` connections) is blocked at the network layer with HTTP `403`.

### 6.3 Built-in Simulation & Forensics Sandbox
- Each project launches a lightweight isolated sandbox container on demand (equipped with Headless Chromium, QEMU user-mode multi-arch emulation, `gdb-multiarch`, `binwalk`, `squashfs-tools`, etc.) for:
  - Real Web/XSS visual impact screenshots;
  - Firmware & binary exploit simulation terminal captures;
  - Running untrusted target samples inside disposable zero-privilege containers to protect Workers and the host.

---

## 7. Behavior Management & Sample Budget (Settings → Behavior)

Go to **System → Settings → Behavior Management** (`系统 → 设置 → 行为管理`) to inspect or tune Elden Worker runtime guardrails (changes apply to newly started Workers):

| Rule | Default | Description |
| --- | --- | --- |
| **Reasoner Skill Catalog** | Enabled | Exposes the platform skill catalog to Reasoner for global planning |
| **Opening Experience Seeding** | Enabled | Automatically retrieves up to 3 relevant playbooks from Experience Memory at mission start |
| **Evidence Verification** | Disabled | Validates referenced `traffic:` and `file:` evidence in real time before committing Facts/Findings |
| **Coverage Ledger** | Disabled | Requires explicit conclusions for every in-scope asset before mission wrap-up |
| **Repetition Steering** | Disabled | Injects a corrective steering hint when identical tool calls repeat within a window (default threshold: `5`) |
| **Sample Execution Budget** | Enabled | Caps untrusted sample execution per project; default: **40 runs / 60 minutes / 1024 KB context** (`0` = unlimited) |
| **Project-Local New Memory** | Enabled | Newly distilled experiences stay scoped to the current project until verified or promoted globally |

---

## 8. Egress Relay & Exit IP Verification (Settings → Egress Relay)

To mask the source IP of your execution node or route traffic through a specific egress region, go to **System → Settings → Egress Relay** (`系统 → 设置 → 流量中转`):

1. Paste a Clash/Mihomo subscription URL or upload a YAML profile and fetch the node list.
2. Choose an exit node and enable **Egress Relay** (enabling **Auto Failover** is recommended).
3. Click **Probe Exit IP** (`实测出口 IP`) to verify the live public IP address and geolocation exiting through the relay.
4. **Real-IP Leak Prevention**: Whenever Egress Relay is enabled in Docker mode — regardless of whether Strict Scope is on — the Execution Node automatically places project Workers and Sandboxes onto an internal-only isolated network, forcing every outbound connection through the Project Gateway → `mihomo` core so raw-socket tools (`curl`, `nuclei`, `sqlmap`, `nmap`, `nc`) can never leak the host's real IP. Project containers that cannot be isolated are stopped, and the toggle reports it.
5. **Effect on testing**: While the relay is on, UDP, ICMP, and raw-socket scans do not work, and a port only counts as open once the target actually returns data, so broad port sweeps are unreliable. Workers are told about this. Turn the relay off before running a port survey.

---

## 9. Infrastructure & Capability Libraries (Vuln DB / KB / Memory / MCP / OOB / Mailbox)

- **Vulnerability Library (`漏洞库`)**: Preloaded with **680+ high-precision fingerprint rules** (enterprise OA/ERP, Java middleware, DevOps, security gateways, AI/LLM stacks) and a PoC template library supporting online sync and incremental offline bundle imports, automatically synced to Execution Nodes. Fingerprint rules are synced too: nodes use them to identify the traffic passing through the gateway, and the asset list shows the tech stack per port. Adding or disabling a rule re-identifies past traffic.
- **Knowledge Base (`知识库`)**: Pre-bundled with **93 ready-to-use security skills** (auto-seeded on first boot). Administrators can upload custom `.zip` skill packages or toggle skills on/off at any time.
- **Experience Memory (`记忆库`)**: Stores evidence-verified offensive playbooks organized by mode (`redteam / src / ctf / general`), supporting search, version history & rollback, and one-click cross-project promotion.
- **MCP Servers (`MCP & Tools`)**: Register external Streamable HTTP / SSE MCP servers and selectively attach them to projects for Worker tool calls.
- **OOB Platform & Temp Mailbox (`反连平台` / `临时邮箱`)**: Built-in `interactsh-server` listeners for blind SSRF/RCE/deserialization callbacks and temporary inbox aggregation for registration/password-reset OTP flows.

---

## 10. Finding Verification, Visual Evidence Cards & Report Export

- **Independent Blind Verification**: Whenever an Explorer reports a high-value vulnerability, the platform dispatches an independent **Verifier** to reproduce and classify it (`verified / failed / inconclusive`), automatically consolidating duplicate/same-root-cause findings into **M3 / M2 / M1** attack milestones.
- **Rich Visual Evidence**: Finding detail pages automatically render **Burp-style HTTP Request/Response packet cards**, **terminal screenshots of real sandbox executions**, and **Headless Chromium live screenshots** (e.g., XSS alert interception or unauthorized admin panels). Commands and output written in the reproduction steps are shown as plain text only, and a `verified` verdict must cite evidence the platform can look up (traffic, workspace file, sample run, or OOB record).
- **Report Export**: Export **self-contained offline HTML reports**, **Markdown reports**, or **ZIP bundles** with embedded vector/real-world evidence images — ready for direct delivery with zero external image hosting required. The HTML report groups findings of the same class on the same host; every finding in a group keeps its own reproduction steps and evidence.

---

## 11. Version Management, Online Updates & Internal License (System → Version Management)

Located at the bottom of the left sidebar under **System → Version Management** (`系统 → 版本管理`, admin-only):

### 11.1 Community Edition vs. Internal Edition
- **Community Edition (Default, Free, No License Needed)**:
  - Ready immediately upon installation — **no license key required**.
  - Quota: up to **3 Execution Nodes** and a **node capacity cap of 10 per node**, with full access to the Elden engine, built-in sandbox, MITM traffic capture, vulnerability/fingerprint/knowledge libraries, Copilot, and egress relay.
- **Internal Edition (Frontier Feature Preview — stabilized capabilities are synced back to Community Edition)**:
  - Copy your instance's **Machine ID** (`本机指纹`) from the Version Management page, then paste your `AIAP1.xxxxx.yyyyy` license string or upload a `.lic` file and click **Verify & Activate** (`验证并激活`).
  - Verified completely offline via embedded Ed25519 public key (no phone-home required). Raises the node count and per-node capacity limits as licensed; connected nodes pick up the change within seconds, without reconnecting. The `features` listed in a license are informational only.
  - When a license expires or is removed, quotas fall back to Community defaults and no data is lost. Enrolled nodes keep working; nodes configured above `10` are scheduled up to `10` (running Workers are not stopped) and the Execution Nodes page says so. Importing a license again restores the configured value.

### 11.2 Online Update Check & Safe Upgrade
1. Click **Check for Updates** (`检查更新`) to query the release repository (defaults to `1inc5o/aiap-community`; configurable to an internal mirror in Source Settings).
2. When a newer release is available, click **Download & Verify Package in Background** (`后台下载并校验安装包`). The Control Plane downloads the package for its own architecture (joining split parts automatically), checks its SHA-256 against `SHA256SUMS-*.txt` or `*.sha256` from the release, and saves it to `./upgrades/<tag>/` on the Control Plane host. If the release has no checksum file, the file does not list the package, or the checksum differs, the download fails and no upgrade command is shown.
3. Run the command shown on screen from the Control Plane installation directory on the host (root on Linux). It checks the SHA-256 once more and preserves your PostgreSQL database and `.env` configuration:
   ```bash
   ./bin/apply-upgrade.sh upgrades/v<VERSION>/aiap-control-plane-<VERSION>-linux-amd64.tar.gz
   ```
   The same command works for a package you downloaded yourself: put the release's checksum file next to it. Old packages under `./upgrades/` can be deleted after the upgrade.

---

## 12. Troubleshooting & FAQ

1. **Copilot chat says no model is configured or fails to reply**
   - Go to **System → Settings → Sidecar Worker** (`系统 → 设置 → 协同 Worker`) and bind a verified Key Pool + Model. Configuring only **Gateway Config** is not sufficient for Copilot.
2. **Experience Memory or Egress Relay shows "Memory node temporarily unreachable" or "Execution node service unreachable"**
   - Check that container `aiap-node-1` is healthy and running;
   - For single-host deployments, start the node from its directory with `docker compose up -d aiap-node` (do **not** pass `-f docker-compose.yml`, which skips `docker-compose.override.yml`'s `18085:8085` port mapping);
   - Confirm `AIAP_NODE_HTTP_URL` and `AIAP_NODE_HTTP_TOKEN` in Control Plane `.env` match Node `.env`.
3. **HTTP 403 error when raising a node's capacity above 10**
   - Community Edition caps per-node capacity at `10` and total nodes at `3`. Import an Internal Edition License under **System → Version Management** (`系统 → 版本管理`) to lift these limits.
4. **How do I merge the split offline installer archives and verify integrity?**
   - Place all `.part*` files and `SHA256SUMS-2.0.1.txt` in the same directory and run:
     ```bash
     cat aiap-control-plane-2.0.1-linux-amd64.tar.gz.part* > aiap-control-plane-2.0.1-linux-amd64.tar.gz
     sha256sum -c SHA256SUMS-2.0.1.txt
     ```
   - Confirm every entry reports `OK`, then extract and execute `./bin/install.sh`.
