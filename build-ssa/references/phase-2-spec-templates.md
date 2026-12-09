# Phase 2: Pre-Build Spec Suite & Prerequisites

Transform the approved `discovery-brief.md` into a durable, version-controlled `spec/` directory **before writing any application code**.

## Rules for Phase 2
* **Always generate all 5 files** inside `spec/`: `requirements.md`, `design-system.md`, `technical-design.md`, `test-plan.md`, and `build-plan.md`.
* **Surface-Aware Generation Mode:**
  * *With filesystem access:* Generate and write all 5 files to `spec/` directly in one pass, then present the Phase 2 Exit Gate handoff.
  * *Without filesystem access (web/chat UI):* Step through generating **one file per turn** in order (`spec/requirements.md` → `spec/design-system.md` → `spec/technical-design.md` → `spec/test-plan.md` → `spec/build-plan.md`, and `SUITE.md` first if creating one), pausing after each file so the user can save it and reply to continue—preventing long-response truncation and broken markup. Present the Phase 2 Exit Gate handoff after the final file.
* **Scale depth proportionally:** Keep the 5 files concise and tight for Small apps; expand detail for Medium/Large apps. Never omit a file.
* **Evolution-ready default:** Specify real versioned schema migrations and clean modular boundaries so live user data can evolve safely. Only design for clean-room full regeneration if the user explicitly opted in.
* **Suite integration:** If `discovery-brief.md` specifies `SUITE.md`, inherit its surface profile rules, `design` / `--suite-*` tokens, 3-lane auth, backup/export mode, optional `/.well-known/suite-app.json` discovery, RFC 9457 error envelope, and AI/BYOK `.env` vars (or generate a lean `SUITE.md` + `suite-tokens.css` if creating a new suite), and record the pinned `suite_version`.

---

## The 5 Spec Files

### 1. `spec/requirements.md` — Functional & Domain Contract ("What")
Must include:
* **Scope & Explicit Non-Goals:** Explicitly list every stripped Feature Tax item and dropped SaaS module as *forbidden in v1* so coding agents do not hallucinate login walls, org IDs, or settings bloat.
* **Core Workflows & Acceptance Criteria:** Every Must-Have v1 workflow and Bespoke Superpower as concrete, testable behaviors—explicitly covering **empty states, loading states, error states, and destructive-action confirmations**.
* **Domain Entities & Invariants:** Entities, relationships, delete semantics (cascade vs. orphan—e.g., deleting a parent page orphans children), numeric/currency precision (integer cents), and timezone handling.
* **Data Migration Spec (if migrating):** Incumbent SaaS export format, field-by-field mapping, attachment handling, and idempotent re-run rules.
* **MCP / Agent Surface Spec:** Either explicitly marked **Disabled** (per Phase 1) or listing exact read/write tool names, inputs, outputs, and safety/confirmation rules.
* **BYOK / Local-Model Wrapper Rules (if applicable):** Treat system prompts/rubrics as editable config (config file or settings UI, never buried hardcoded strings); specify AI latency/failure UX (streaming or progress indicators, graceful timeout/429 handling, and manual user override of AI outputs); and state the data-leaving-machine privacy boundary (what may go to cloud APIs vs. what must stay strictly local).

### 2. `spec/design-system.md` — Visual & Interaction Anchor ("Look & Feel")
Prevents visual drift across iterations and keeps multi-app suites cohesive:
* **Suite & Design Inheritance:** Reference `SUITE.md` (and `DESIGN.md` if linked) when applicable. For web apps using `SUITE.md`, specify vendored-first `suite-tokens.css`, OS `prefers-color-scheme` default, `>= 44×44px` mobile touch targets, quiet operator chrome (tucking export/backup/MCP/`suite_version` into Settings or palette), and an optional zero-CORS `SUITE_APPS` switcher.
* **Layout Shell:** Fixed navigation structure (sidebar, header, modals, drawers) for web/UI apps, or command/window layout for CLI and desktop apps.
* **Design Tokens:** Concrete CSS custom properties (light/dark themes, typography, spacing, border radii, semantic status colors) for web apps; for non-web apps (CLI, menu-bar/tray, native desktop/mobile), specify output formatting, UI conventions, and system integration rules instead.
* **Interaction & Keyboard Contract:** Preserved UX anchors (`Cmd+K` palette, `/` search, inline editing, auto-save debounce timing, optimistic UI rules, global hotkeys, responsive breakpoints).

### 3. `spec/technical-design.md` — Architecture, Schema & Ops Contract ("How")
Defines all cross-layer seams *before* coding:
* **Stack & Packaging Topology:** Chosen stack from `discovery-brief.md`; prefer single-port packaging (backend serving compiled frontend + `/api/*` + `/healthz`) for web apps to eliminate CORS/proxy friction, or a clean native binary / installable bundle for desktop and CLI apps.
* **Database Schema & Migrations:** Exact tables, PKs, foreign keys (`ON DELETE` behavior), indexes, and a **versioned migration mechanism** (e.g., numbered SQL migrations, Alembic, Drizzle) for Medium/Critical data.
* **API Contract:** Complete route list, request/response shapes, and standard error envelope (use RFC 9457 `application/problem+json` and authenticated `GET /.well-known/suite-app.json` with `lifecycle` hint when using `SUITE.md` Discovery). If MCP is enabled, specify how MCP tools call the REST API or shared service layer (never bypassing validation with raw SQL).
* **Auth & Security Boundary:** Exact implementation matching Phase 1's tier (`127.0.0.1` local bind, Tailscale/Cloudflare Access headers, single-user passkey/session, or small-team JWT), input validation, and upload/HTML sanitization rules. When using `SUITE.md`, enforce the 3-lane split: Lane A (Interactive browser), Lane B (non-browser `/api/*`, `/mcp`, `/api/export` returning `401`/`403` JSON—never HTML login redirects), and optional Lane C (`/share/<token>` scoped share routes).
* **Backup & Restore Contract:** Automated backup target/schedule matching data criticality plus restore procedure (using `SUITE.md`'s `local-snapshot`, `remote-export`, or `provider-native` mode—and declaring Schema/Backup Owner if sharing a store).
* **BYOK / Local-Model Adapter & Guardrails (if applicable):** Isolate all model calls behind a thin provider adapter configured via `.env` (`AI_PROVIDER`, `AI_BASE_URL`, `AI_MODEL`, `AI_API_KEY`) for 1-line model/provider swapping; enforce strict structured-output validation (Zod/Pydantic) with bounded retries (1–2 max); specify cost/input guardrails (file size/audio duration caps, timeouts, `max_tokens`, lightweight local usage/cost logging); and keep BYOK keys strictly server-side (never in client bundles).

### 4. `spec/test-plan.md` — Verification Contract ("Proof It Works")
Maps requirements to automated proof:
* **Backend, Domain & Migration Tests:** Clean-DB migration boot, CRUD/validation/error tests, cascade/orphan behavior, domain math.
* **Importer Tests (if migrating):** Automated round-trip test using a sanitized fixture matching the incumbent SaaS export format.
* **E2E Tests (against packaged artifact):** Playwright E2E (for web/PWA) or equivalent end-to-end CLI/desktop integration tests (for non-web) running against the packaged container, binary, or bundle—covering critical weekly loops, Bespoke Superpowers, empty/error states, keyboard shortcuts, and dark mode, asserting **zero uncaught console errors and zero unexpected 4xx/5xx responses**.
* **Upgrade Gate (N → N+1):** Test app upgrade (load build N → deploy N+1 → reload → assert N+1 activates, including PWA Service Worker activation / stale lazy-chunk recovery) and data upgrade (start N+1 against a data dir created by N once >1 migration exists).
* **Optional Visual Verification (UI apps):** Key routes/viewports to screenshot and check against `spec/design-system.md` if visual verification is requested.
* **MCP Smoke Tests (if enabled):** Tool discovery + read/write round-trip against an isolated test DB.
* **BYOK / Local-Model Two-Tier Testing (if applicable):** Run default unit, API, and Playwright E2E suites against a deterministic `mock` provider (returning canned structured JSON plus simulated timeout/429/malformed-JSON failures), paired with a separate opt-in live smoke test (1–3 real calls) against the actual BYOK key or local model endpoint.
* **Suite Conformance Checks (if using `SUITE.md`):** Verify minimal unauthenticated `GET /healthz`, Lane B `401`/`403` JSON (no HTML redirects), authenticated `GET /.well-known/suite-app.json` (if enabled), vendored CSS / OS dark mode, and pinned `suite_version`.
* **Definition of Done:** Exact commands that must pass before Phase 3 completes.

### 5. `spec/build-plan.md` — Execution Playbook ("Order of Operations")
* **Execution Strategy:**
  * *Small SSA:* Single-agent autonomous one-shot execution through the phases below.
  * *Medium / Large SSA:* Phased execution with **explicit mid-build checkpoints**, a mandatory **per-phase Review Gate**, and optional parallel subagent lanes with **strict non-overlapping file ownership**.
* **Phase 0/1 — Contract-First Foundation (Always Sequential):** Repo layout, VCS setup, manifests, lint/typecheck, `.env.example`, initial DB migration, shared types/API contract, `/healthz` server, container/packaging skeleton.
* **Dependency-Ordered Feature Phases:** Logical slices with explicit file lists and per-phase smoke checks.
* **Seam Integration Pass (if parallelized):** Full typecheck, build, and cross-layer contract check before E2E.
* **Final Phase — Importer, Backups, Hardening, Step 3E Deploy & Verify on Target (non-local hosts), & `CUTOVER.md`.**
* **Required Section — `## Known Issues & Deferred Items`:** Include this section at the bottom of `spec/build-plan.md` (updated at every checkpoint and read first in Post-Launch Evolution Mode so deferred items never live only in chat).

---

## Phase 2 Exit Gate (Mandatory User Handoff)

After all 5 files in `spec/` are generated, present **both** of the following in chat and wait for user approval before starting Phase 3:

### 1. 1-Page Spec Review Brief
A concise, scannable summary so the user can approve without reading thousands of lines:
* **Scope Snapshot:** Kept v1 workflows + Bespoke Superpowers vs. Explicitly Stripped/Dropped items.
* **Data & Architecture:** Entity/table list, chosen stack, migration strategy, and auth/backup approach.
* **Interfaces:** Key API endpoints + MCP tools (if enabled).
* **Build Strategy:** Complexity tier, one-shot vs. mid-build checkpoints, and phase outline.

### 2. User Prerequisites Checklist (Human-Only Actions)
List everything the agent **cannot** do autonomously, grouped by timing:
* **`[Blocking before Phase 3]`** — Items needed before coding/testing can start: required agent permissions (`shell`, `file writes`, `SSH` if deploying), Target Host Probe output (if host was unreachable in Phase 1), Docker/runtime installed, external API keys/secrets for `.env`, cloud provider dashboard spend cap or local model runtime (`ollama`/`whisper.cpp` with pulled weights & RAM/GPU headroom), hosting/VPS/Tailscale/Cloudflare account setup, and sample SaaS export file for fixture testing.
* **`[Needed at Checkpoint]`** — Items needed for mid-build review (e.g., user available to test localhost URL at Checkpoint 1, live BYOK key or local model running if opting into the live smoke test).
* **`[Needed before Cutover]`** — Items needed for final migration & go-live (e.g., full production SaaS export, S3/R2/Drive backup credentials, DNS cutover).
* **Target Host Access (if non-local):** Include SSH alias/IP + username, authorized key setup (give the 1-line OS-appropriate copy command), sudo availability, and **one consolidated copy-paste batch of all `sudo` commands** handed over early.
* **External Service / Backup Auth Lifecycle:** Verify non-expiring token lifecycles (especially Testing-mode expiry and shared-client rate limits) and publish before first OAuth authorize:
  * *Google Drive (rclone):* own OAuth Desktop client + Drive API enabled + branding/policy URLs + **published** (not Testing, which expires refresh tokens in 7 days) + `drive.file`; authorize *after* publishing.
  * *S3 / Cloudflare R2:* bucket + least-privilege scoped key.
  * *Backblaze B2:* bucket + scoped application key.
