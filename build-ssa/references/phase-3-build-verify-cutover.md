# Phase 3: Build, Verify, Migrate & Harden

Execute from `spec/build-plan.md` and `spec/test-plan.md`. Never improvise past `spec/` silently—keep specs and code synchronized.

---

## Step 3A: VCS Setup & Contract-First Build

### 1. Version Control Initialization
Per `discovery-brief.md` (default for Medium/Large/Critical apps; optional for tiny scratchpads):
* Initialize Git (or user's preferred VCS) if not already initialized.
* Create `.gitignore` excluding `.env`, local database files, raw SaaS exports, `node_modules`/venv/build artifacts, and temporary test screenshots.
* Commit `discovery-brief.md` and `spec/` as the baseline commit before writing application code, then commit cleanly at each phase or checkpoint boundary.

### 2. Contract-First Foundation (Always Sequential)
Before building UI pages or fanning out parallel work, establish and verify the spine:
* Project skeleton, dependency manifests, linter/typecheck config, `.env.example`.
* Initial versioned DB migration + clean-start migration runner.
* Shared types / API contract (and MCP tool stubs if opted in).
* Minimal server exposing `/healthz` + container/packaging configuration.
* **If using `SUITE.md`:** Add the 1-line `SUITE.md` pointer (`surface`, pinned `suite_version`) to `AGENTS.md` (or `README.md`), vendor `suite-tokens.css` locally (for web surfaces), and keep `GET /healthz` unauthenticated and minimal (`{"status":"ok"}`).
* **Foundation Gate:** Confirm a fresh DB migrates cleanly and the packaged app boots and responds `200` on `/healthz`.

### 3. Adaptive Autonomy & Mid-Build Checkpoints
* **Small SSA (One-Shot Autonomous):** Execute `spec/build-plan.md` end-to-end autonomously, pausing only on real blockers, missing user prerequisites, or spec ambiguities.
* **Medium / Large SSA (Checkpointed + Optional Parallelism):**
  * Execute independent modules (e.g., backend routes, frontend views, MCP layer, importer) either sequentially or via parallel subagents strictly bound to the file-ownership lists in `spec/build-plan.md`.
  * If parallelized, run a mandatory **Seam Integration Pass** (full typecheck, build, and API contract check) immediately after merging module work.
  * **Pause at declared mid-build checkpoints** (e.g., once Core MVP boots and passes initial E2E) and share the running URL + summary so the user can validate direction before building secondary modules, importers, and hardening.

### 4. Spec-Sync Discipline
If a library quirk or runtime constraint requires changing an architectural or API detail during implementation, update the relevant `spec/` file immediately. If it alters user-facing behavior, pause and confirm with the user.

---

## Step 3B: Verification & Coverage Gate

Run verification against the **actual packaged artifact** (container, binary, or bundle—not just dev mode):
1. **Backend, Domain & Migration Tests:** Clean-DB migration boot, all API routes, validation/4xx cases, cascade/orphan delete rules, and domain math.
2. **End-to-End Suite:** Playwright E2E (for web/PWA) or equivalent end-to-end CLI/desktop integration tests (for non-web) exercising every Must-Have v1 workflow, Bespoke Superpower, empty/error state, keyboard shortcut, and theme toggle against the running artifact—asserting **zero uncaught console errors and zero unexpected 4xx/5xx responses**.
3. **MCP Verification (if enabled):** Tool discovery + read/write smoke tests and safety checks against an isolated test DB.
4. **BYOK / Local-Model Verification (if applicable):** Run the full API and E2E suite in deterministic `mock` provider mode first, then run the opt-in live smoke test once (if the user provided credentials or local model weights) to verify real latency and structured parsing.
5. **Optional Visual Verification (UI apps):** When helpful or requested, capture Playwright screenshots of key routes (light/dark, desktop/mobile) and inspect against `spec/design-system.md` for layout breaks, clipping, or contrast issues.
6. **Suite Conformance Check (if using `SUITE.md`):** Verify against the app's `surface` and `SUITE.md` Hard Invariants (minimal `/healthz`, Lane B `401`/`403` JSON, authenticated `/.well-known/suite-app.json` if enabled, vendored CSS, safe backup/export, and pinned `suite_version`).
7. **Requirements Coverage Matrix:** Present a final pass/fail checklist mapping every Must-Have v1 item, Bespoke Superpower, and stripped Non-Goal in `spec/requirements.md` to observed test evidence.

---

## Step 3C: Data Migration & Anti-Lock-In

When replacing a populated SaaS:
1. **Idempotent Importer (`scripts/import-<saas>.*`):**
   * Implements the field mapping in `spec/requirements.md`.
   * Supports `--dry-run` (prints record counts, unmapped fields, and warnings without mutating the DB).
   * Safe to re-run repeatedly during parallel-run without duplicating records.
   * Migrates attachments/files and rewrites incumbent SaaS asset links.
2. **Fixture Verification:** Run automated importer tests against a sanitized fixture matching the SaaS export format before touching real data.
3. **Own-Data Export Escape Hatch:** Provide a clean full-data export (JSON/CSV/DB dump) so the SSA never creates a new data lock-in.

---

## Step 3D: Hardening, Backups & Operational Cutover

1. **Tier-Proportional Security Check:**
   * Local-only binds strictly to `127.0.0.1`.
   * Remote/small-team enforces the chosen auth boundary (Tailscale/CF Access headers, passkey/session, or JWT).
   * Zero hardcoded secrets; parameterized SQL/ORM queries; sanitized user-rendered HTML/Markdown and safe file-upload handling.
   * **If BYOK / Local-Model Wrapper:** Verify no API keys leak into frontend bundles, client responses, or logs; verify input size/duration caps, timeouts, and retry limits trigger cleanly; verify `/healthz` or startup checks report clearly if a local model runtime isn't running or weights aren't pulled.
2. **Verified Backup & Restore:**
   * Implement automated backups per `spec/technical-design.md` (e.g., scheduled SQLite `.backup` / Litestream / `pg_dump` to local archive or S3/R2).
   * Create `scripts/restore.*` and **test restoring into a scratch target at least once**.
3. **Operational Handoff (`README.md` + `CUTOVER.md`):**
   *(On web/chat surfaces without filesystem access, output `README.md` and `CUTOVER.md` in separate turns to avoid broken markup.)*
   * **`README.md`:** One-command start/stop, `.env` setup, backup/restore commands, MCP client configuration (if enabled), how to evolve the app, and (if BYOK/local wrapper) how to swap providers/models via `.env`, where to customize prompts, and rough expected per-call cost.
   * **`CUTOVER.md`:** Concrete parallel-run checklist:
     1. Run `import-<saas> --dry-run` and review warnings.
     2. Run real import into the live SSA.
     3. Use the SSA daily alongside the incumbent SaaS for ~7 days.
     4. Log any friction in `spec/`, patch, and re-verify.
     5. Confirm automated backup ran and test restore succeeded.
     6. Run final delta import, archive a final full export of the incumbent SaaS, and cancel the subscription.

---

## Post-Launch Evolution Mode

When returning to an existing SSA that already contains live data:
* **SUITE.md Version Pinning:** If the app uses `SUITE.md`, match its pinned `suite_version` during routine fixes/features; only migrate conventions to a newer `suite_version` when explicitly requested.
* **Bug fix / UX tweak:** Update `spec/` if behavior changed → implement fix + regression test → run `spec/test-plan.md` → commit.
* **New feature / schema change:** Update `spec/` first → create a new numbered DB migration (never wipe/recreate live tables) → implement & verify → test against a copy of production data if schema changed.
* **Clean-room regeneration (explicit user opt-in only):** Export live data via the SSA's export hatch → regenerate code from updated `spec/` → migrate & re-import data → run full `spec/test-plan.md` before replacing the running instance.
