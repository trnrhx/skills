# Phase 1: Triage, Deployment Profile & Usage Audit

Execute Phase 1 in two steps: **1A (Fast Agent-Led Initial Triage)** followed by **1B (Quick Opinionated Interview)**, ending with `discovery-brief.md` for user approval.

---

## Step 1A: Fast Agent-Led Initial Triage

Before interviewing for features, evaluate the target SaaS (or overlapping SaaS tools being consolidated) across these five triage steps and present a concise upfront assessment:

### 1. Disqualifier & High-Friction Check
* **Network / multi-org effects:** Does the core value require external people or organizations to be on the same platform?
* **Proprietary moats & regulated rails:** Does it rely on maintained external datasets (maps, market data), proprietary ML models, or regulated financial/legal liability (payroll, tax filing, HIPAA, payment processing)?
* **Licensed content catalogs & physical logistics:** Does value come from copyrighted media/music/curricula, filmed instructors, stock asset libraries, or physical fulfillment rather than software?
* **Security-critical cryptography & global infra:** Password vaults, cross-OS autofill crypto, and multi-region VPN exit networks must not be hand-rolled as an SSA (prefer audited OSS like Vaultwarden/KeePassXC/WireGuard or Keep SaaS).
* **Downtime blast radius:** Would a 2-hour outage on a workday directly block revenue or violate client SLAs?
* **External API fragility:** Does core value depend on brittle third-party syncs (bank feeds, OAuth email/calendar proxies, scraping) that create ongoing maintenance? *(Not always a disqualifier, but changes ops expectations from "set-and-forget" to "active maintenance".)*
* **Data exportability:** Can the user's historical data actually be exported (API, CSV, JSON, Markdown) without heroic scraping?

### 2. Motivation Check
Identify the user's primary driver(s):
* **Cost savings** (high monthly/annual or per-seat small-business pricing)
* **Data sovereignty & privacy** (keeping financial, client, or personal records on owned infra)
* **Workflow customization** (eliminating friction, adding bespoke one-click shortcuts)
* **AI / MCP operability** (exposing clean APIs/MCP tools that the SaaS vendor locks down)

### 3. The 3-Way Decision Gate
Compare **Keep SaaS** vs. **Self-Host OSS** vs. **Build SSA**:
* If mature, lightweight open-source self-hosted alternatives exist (e.g., Forgejo for GitHub, Actual Budget for YNAB, BookStack/Outline for Confluence, Vikunja for Trello), **explicitly name 1–2** and state whether hosting OSS beats building custom.
* Recommend **Build SSA** only when OSS is too heavy/bloated, mismatches the user's workflow, or lacks bespoke shortcuts/suite/MCP integration.
* **Conditional Go — BYOK AI Wrapper / Narrow Scope:** Flag this high-ROI archetype when a paid SaaS charges recurring fees primarily as a thin UI wrapper over frontier LLM, vision, or STT APIs (where a personal SSA + BYOK API key or local open model replaces the subscription for pennies/month), or when only a narrow personal slice of a larger app is needed.
* If the verdict is **No-Go (Keep SaaS or Self-Host OSS)**, present the reasoning clearly and stop unless the user explicitly overrides.

### 4. Problem-First Stack Evaluation
Evaluate what stack would be **ideal for this specific SSA** (considering data model, UI interactivity like drag-and-drop/rich text, background jobs, real-time needs, single-binary/container simplicity, and deployment target) and note **what—if anything—would be lost by using a different stack**.
* **Precedence Rule:** If the user specifies a preferred stack or has existing `SUITE.md` defaults, **adopt that stack** unless there is a concrete incompatibility or major tradeoff—in which case flag it clearly during Round 1.

### 5. Complexity Tier Estimate
Classify the probable scope:
* **Small:** Focused CRUD / single-user tool, straightforward schema, one-shot build candidate.
* **Medium:** Rich interactive UI (Kanban, WYSIWYG, calendar, invoicing/PDFs) or small-business multi-user; benefits from a mid-build checkpoint.
* **Large:** Multi-module platform, complex state machines/integrations; requires mid-build checkpoints and optional parallel subagent execution.

---

## Step 1B: Quick Opinionated Interview (2–3 Tight Rounds)

Do **not** ask the user to fill out a blank page. Map the target SaaS's real feature modules first and propose a **pre-filled Strip / Keep / Drop draft** for fast refinement.

### Round 1 — Deployment, Tenancy, Suite, Stack & VCS
Confirm or clarify:
1. **Tenancy & Users:**
   * **Solo Local:** 1 user on `localhost` (zero app auth).
   * **Solo Remote:** 1 user across devices (Tailscale / Cloudflare Tunnel + Access, or lightweight auth).
   * **Small Business / Household:** 2–15 trusted users, single-tenant, simple login + Admin/Member roles + `created_by`/`updated_by`.
2. **Host Target, Client Surface & Offline Needs:** Local Docker Compose, home server/mini-PC, cheap VPS, or cloud serverless; desktop web vs. mobile/PWA; always-online vs. offline needs. For non-local hosts, also ask for the SSH host/IP + username and sudo model (passwordless vs. password-prompted).
3. **Data Criticality:**
   * **Low** (scratchpads, bookmarks)
   * **Medium** (tasks, personal wiki)
   * **Critical** (invoicing, accounting, client CRM — mandates versioned DB migrations + automated off-machine backups)
4. **Suite Conventions (`SUITE.md`):** Ask whether the user:
   * Already has a `SUITE.md` ([trnrhx/suite-md](https://github.com/trnrhx/suite-md)) to inherit (shared stack defaults, `--suite-*` / `DESIGN.md` tokens, 3-lane auth, `/healthz`, safe backups/export, optional discovery & MCP conventions),
   * Wants to **create** a reusable `SUITE.md` during this project (or via the `suite-md` skill if installed), or
   * Wants this SSA to be **standalone**.
   * When inheriting or creating `SUITE.md`, also confirm the app's `surface` (`web-app` | `static-web` | `native-client` | `cli` | `service`) and whether its datastore is `isolated` (default) or a shared-store / multi-lens store (requiring 1 declared Schema Owner + 1 Backup Owner).
5. **Stack & VCS Confirmation:** Present the problem-first stack evaluation (respecting any `SUITE.md` / user preference and noting any tradeoffs) and confirm version control preference (Git initialized by default for Medium/Large/Critical apps; optional for tiny scratchpads).

### Round 2 — Usage Audit & Feature Pruning
1. **Confirm Default Strip List (SaaS Feature Tax):** Multi-tenancy (`org_id` isolation), billing/plans/metering, public signup/onboarding, enterprise SSO (SAML/SCIM), granular RBAC, admin dashboards, cookie banners, compliance scaffolding (GDPR/SOC2 plumbing), API versioning, i18n.
2. **Weekly Loops:** Ask for the **3–5 concrete tasks** the user actually performs in the SaaS each week.
3. **Module-by-Module Pruning:** Refine the agent's pre-filled module table into **Must-Have (v1)**, **Later (v2)**, and **Drop**.
4. **UX Anchors & Pain Points:** Identify must-preserve interactions (inline editing, `Cmd+K`, `/` search, drag-and-drop, auto-save) and current SaaS annoyances to fix.

### Round 3 — Bespoke Superpowers, MCP & Migration
1. **Bespoke Superpowers:** Ask what repetitive multi-click workflow should become a one-click button or automation.
2. **MCP / Agent API Integration (Explicit Opt-In):** Ask whether the user wants to expose an MCP server / agent-friendly API for this app (and if so, read-only vs. read/write + safety confirmations), or prefers to **omit it** for privacy, security, or simplicity.
3. **AI Inference Mode (if BYOK / Local-Model Wrapper):** Ask whether inference should use a **Cloud BYOK API** or a **Local-Only model** (e.g., Ollama, `whisper.cpp`), and capture any privacy constraint against data leaving the machine.
4. **Mandatory External Touchpoints:** PDF/CSV exports, email sending, webhooks, ICS calendar feeds, or cross-tool APIs.
5. **Data Migration & Domain Edge Cases:** Export format, approximate volume, attachments/images, currency precision (integer cents), timezones, soft vs. hard delete, and parent-delete semantics (cascade vs. orphan).

---

## Step 1C: Target Host Probe (Non-Local Hosts)

Skip for `Solo Local`. When targeting a remote/home host that the agent can reach over SSH, run **one read-only probe command** before finalizing `discovery-brief.md` to record real facts:
* CPU arch (`uname -m`), OS & version (`/etc/os-release`)
* Free RAM & disk (`free -m`, `df -h`)
* Container runtime, Compose, and `buildx` versions (if applicable)
* Cgroup memory accounting status (whether container `mem_limit` / `docker stats` work)
* Existing listeners on planned ports (`ss -tlnp`)
* DNS resolver & Tailscale / tunnel status
* Deploy user `uid`/`gid` (`id`) and presence of required CLIs (e.g., `rclone`, `sqlite3`, `python3`)

Record the results under `## 7. Host Facts` in `discovery-brief.md` so `spec/technical-design.md` cites verified facts rather than guesses. If the host is not reachable yet, flag `"Run Target Host Probe"` as `[Blocking before Phase 3]` in Phase 2.

---

## Phase 1 Exit Artifact: `discovery-brief.md`

Write `discovery-brief.md` in the project root (or output it as a standalone document if on a web/chat surface without filesystem access) and ask the user to approve it before entering Phase 2:

```markdown
# Discovery Brief: <App Name> (Replacing <Target SaaS(s)>)

## 1. Triage Verdict & OSS Check
- **Verdict:** Go | Conditional Go (BYOK Wrapper / Narrow Scope) | No-Go
- **Primary Motivation:** Cost | Sovereignty | Customization | AI/MCP Operability
- **OSS Alternatives Considered:** <1–2 alternatives & why custom SSA wins>
- **Complexity Tier:** Small | Medium | Large

## 2. Stack Evaluation & Choice
- **Chosen Stack:** <Frontend / Backend / DB / Packaging>
- **Source of Choice:** Problem-First Ideal | SUITE.md | User Preference
- **Tradeoffs / What Would Be Lost Otherwise:** <Concise note>

## 3. Deployment, Tenancy, Suite & VCS Profile
- **Tenancy:** Solo Local | Solo Remote | Small Business (N users)
- **Host & Access Boundary:** <e.g., Local Docker, Tailscale, CF Access, JWT>
- **Client & Offline Needs:** <Desktop / Mobile PWA / Offline>
- **Data Criticality & Backup Tier:** Low | Medium | Critical
- **Suite Mode:** Standalone | Inherit SUITE.md (pin suite_version: <ver>, surface: <profile>) | Create SUITE.md
- **Data Ownership:** Isolated (default) | Shared-Store (shared:<id>, role: owner | reader-writer)
- **VCS Preference:** Git | None | Other

## 4. Scoped Feature Matrix
- **Strip (SaaS Feature Tax):** <List>
- **Drop (Unused SaaS Features):** <List>
- **Keep (Must-Have v1):** <List>
- **Later (v2):** <List>
- **Bespoke Superpowers:** <List>
- **MCP / Agent API:** Enabled (Read-Only | Read/Write) | Disabled (reason)

## 5. UX Anchors, Pain Points & Domain Edge Cases
- **UX Anchors:** <List>
- **Pain Points to Fix:** <List>
- **Domain Rules:** <Precision, timezones, delete semantics, etc.>

## 6. Data Migration & External Integrations
- **Migration Source & Format:** <None | CSV/JSON/API + volume + attachments>
- **External Integrations:** <PDF, email, webhooks, fleet APIs, etc.>
- **AI Inference Mode (if BYOK/Local Wrapper):** Cloud BYOK API | Local-Only (Ollama/Whisper) | N/A *(note privacy boundary)*

## 7. Host Facts (Non-Local Targets)
- **Arch / OS / Resources:** <N/A for Solo Local | e.g., arm64, Debian 13, 1.1 GB free RAM, disk>
- **Runtime & Capabilities:** <Docker/Compose/buildx, cgroup memory accounting, uid/gid, existing port listeners>
- **Network & Installed CLIs:** <DNS/Tailscale status, presence of rclone/sqlite3/python3; or "Pending Probe">
```
