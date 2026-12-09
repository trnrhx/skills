---
name: build-ssa
description: >-
  Replace one or more paid SaaS applications with a tailored, single-tenant Single Serving
  Application (SSA) for a solo user or small business. Guides viability triage, usage-driven
  auditing, durable 5-file spec authoring, and phased build, verification, data migration, and
  hardening. Use when the user wants to replace a paid SaaS tool, consolidate overlapping SaaS
  subscriptions, build a single serving application (SSA), create a personal or small-business
  alternative to a SaaS product, or evolve an existing SSA.
---

# Build SSA (`build-ssa`)

Build a tailored, single-tenant **Single Serving Application** based on how the user *actually* uses one or more SaaS products—stripping commercial multi-tenant bloat while adding bespoke workflow shortcuts and optional AI/MCP operability.

## Core Philosophy

* **Usage-driven replacement, not blind cloning:** Audit the user's real workflows and cut the unused 80% of the SaaS instead of recreating bloat. Consolidate overlapping subscriptions when one focused tool serves them better.
* **Strip the Feature Tax:** Commercial SaaS complexity (multi-tenancy, billing, enterprise SSO, granular RBAC, compliance scaffolding, massive scaling) disappears when serving one user or one small business.
* **Spec-as-source-of-truth + evolution-ready (default):** The `spec/` directory is the durable product. Implement with real versioned schema migrations and clean modular code so live user data can evolve safely. Clean-room full regeneration from `spec/` is an explicit opt-in, not the default.

## Workspace State Router

Check the current workspace before starting so multi-session work resumes cleanly:

* **Neither `discovery-brief.md` nor `spec/` exists** → Start at **Phase 1**.
* **`discovery-brief.md` exists, no `spec/`** → Confirm the brief with the user and enter **Phase 2**.
* **`spec/` exists, no built app yet** → Confirm blocking User Prerequisites and enter **Phase 3**.
* **`spec/` and a working app both exist** → Skip Phases 1–2 and enter **Post-Launch Evolution Mode**.

## 3-Phase Workflow & Exit Gates

Execute phases in order. **Load each phase's reference file only when entering that phase.**

### Phase 1 — Triage, Deployment Profile & Usage Audit
* **Load:** [phase-1-triage-and-audit.md](./references/phase-1-triage-and-audit.md)
* **Goal:** Run fast initial triage (Keep SaaS vs. Self-Host OSS vs. Build SSA + problem-first stack evaluation), conduct a 2–3 round opinionated interview (deployment, tenancy, suite conventions (`SUITE.md`), usage audit, bespoke superpowers, explicit MCP opt-in, migration), run a **Target Host Probe** (for non-local hosts), and produce `discovery-brief.md`.
* **Exit Gate:** User approves `discovery-brief.md` (or accepts an early No-Go / OSS recommendation).

### Phase 2 — Pre-Build Spec Suite & Prerequisites
* **Load:** [phase-2-spec-templates.md](./references/phase-2-spec-templates.md)
* **Goal:** Generate all 5 spec files in `spec/`:
  1. `spec/requirements.md`
  2. `spec/design-system.md`
  3. `spec/technical-design.md`
  4. `spec/test-plan.md`
  5. `spec/build-plan.md`
* **Surface-Aware Generation:** Surfaces with filesystem access write all 5 `spec/` files directly in one go. Web/chat surfaces without filesystem access step through generating **one file per turn** to prevent truncation and broken markup.
* **Exit Gate:** Present a **1-page Spec Review Brief** and an explicit **User Prerequisites Checklist** (anything the agent cannot do autonomously—external accounts/hosting, API keys/secrets, SaaS data exports, local runtimes). Wait for user approval and confirmation of blocking prerequisites before coding.

### Phase 3 — Build, Verify, Migrate & Harden
* **Load:** [phase-3-build-verify-cutover.md](./references/phase-3-build-verify-cutover.md)
* **Goal:** Initialize VCS (per preference), build foundation-first, execute `spec/build-plan.md` (one-shot for Small SSAs; mid-build checkpoints + per-phase **Review Gate** for Medium/Large SSAs), verify against the packaged build (including **Upgrade Gate**), implement an idempotent SaaS importer, configure backups + tested restore, run **Step 3E Deploy & Verify on Target** (for non-local hosts), and deliver `README.md` + `CUTOVER.md`.
* **Exit Gate:** `spec/test-plan.md` passes against the packaged build (including Upgrade Gate), verified on target (for non-local hosts), remote backup/restore is verified, and `CUTOVER.md` is ready for parallel-run validation.

## Post-Launch Evolution Mode

If invoked in a workspace that already has `spec/` and a working SSA, **skip Phases 1–2** and load the **Post-Launch Evolution Mode** section of [phase-3-build-verify-cutover.md](./references/phase-3-build-verify-cutover.md) to patch bugs, add features with numbered DB migrations, or run an explicit clean-room regeneration.

## Hard Rules

1. **Never skip Phase 1 triage.** Always evaluate Keep SaaS vs. Self-Host OSS vs. Build SSA first.
2. **Never write application code before Phase 2 approval.** Both the 1-page Spec Review Brief and blocking User Prerequisites must be confirmed.
3. **Always generate all 5 files in `spec/`.** Scale depth concisely for small apps; never omit files.
4. **No hardcoded default stack.** Evaluate the ideal stack problem-first during triage, honoring existing `SUITE.md` or user preferences unless a concrete incompatibility exists.
5. **Never assume MCP/agent integration.** Ask explicitly in Phase 1 whether the user wants it or has reasons to omit it.
6. **Progressive disclosure.** Only read each phase reference file when entering that phase.
7. **Protect secrets.** Never hardcode or commit credentials, API keys, or raw SaaS data exports into code or `spec/`.
