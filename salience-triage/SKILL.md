---
name: salience-triage
description: Counteracts LLM attention dilution, recency bias, and RLHF equal-treatment
  habits when synthesizing messy, multi-source, or long-context inputs. Enforces
  a four-stage pre-writing workflow—Core Anchor locking, Counterfactual Deletion
  scoring, Power-Law Budgeting with an explicit Kill List, and Asymmetric
  Synthesis—so high-leverage, low-token facts drive the output instead of
  high-word-count noise.
---

# Salience Triage

## Purpose
LLMs naturally conflate **token volume** with **importance**, over-index on the **most recent** text in a context window, and default to **uniform, "balanced" summaries** that give every source or section polite coverage.

Use this skill whenever synthesizing, summarizing, auditing, or extracting decisions from messy, long, or multi-source inputs (meeting transcripts, RAG dumps, email/Slack threads, research notes, vendor specs, or multi-document briefs) where critical constraints may be buried in a single sentence.

**Do NOT use** for verbatim transcription, exhaustive compliance inventories where every item must be logged, or creative writing.

---

## Core Operating Rules
1. **Never read, judge, and format in a single pass.** Always execute Phases 1–3 in an internal scratchpad (or collapsible triage block) before drafting the final output.
2. **Decouple salience from word count.** A 10-word footnote can outweigh a 3,000-word debate.
3. **Ban uniform templates.** Never default to "one paragraph per source," "one bullet per section," or symmetrical headers. Output length must follow causal weight.
4. **Explicitly name what you cut.** If you do not write down what you are ignoring, RLHF instincts will pull it back into the draft.

---

## Mandatory 4-Phase Workflow

### Phase 1: Lock the Core Anchor (Breaks Recency Bias)
Before processing the source material, establish a 1–2 sentence **Core Anchor** defining the user's actual objective or decision.
* *Format:* `ANCHOR: [Specific decision, risk, or question that governs relevance.]`
* **Incoming Chunk Classification:** As you scan each section or document—especially content at the very end of the context window—classify it against the Anchor:
  * `OVERTURNS`: Invalidates the current plan, assumption, or timeline.
  * `MODIFIES`: Adds a binding constraint, dependency, or scope change.
  * `LOCAL TANGENT`: Unrelated discussion, status chatter, or bikeshedding. Cannot re-weight the output structure regardless of how recently it appeared.

### Phase 2: Atomic Extraction & Counterfactual Scoring (Breaks "Space = Importance")
Extract distinct claims, constraints, events, or facts **stripped of their source length**. Actively hunt for **high-leverage, low-token signals** (footnotes, parentheticals, single-sentence caveats, deadlines, or assumptions stated once and never repeated).

Score each extracted item using the **Counterfactual Deletion Test**:
> *"If this single fact were deleted or turned out to be false, how much of the downstream outcome, decision, or argument breaks?"*

Assign one of four causal weights:
* **CRITICAL:** Deleting this reverses the decision, triggers a hard failure/outage, or invalidates the core premise.
* **HIGH:** Deleting this materially alters scope, cost, risk, or timeline.
* **LOW:** Deleting this changes minor details but leaves the core outcome intact.
* **ZERO:** Pure background, nostalgia, marketing copy, or tangential chatter.

### Phase 3: Power-Law Budgeting & The Kill List (Breaks Equal Treatment)
Sort all scored items into strict tiers with a **forced space budget** for the final output:

| Tier | Criteria | Target Output Budget |
| :--- | :--- | :--- |
| **Tier 1 (Linchpins)** | `CRITICAL` items and their direct dependencies | **60–70%** of final response |
| **Tier 2 (Context)** | `HIGH` items required to act on Tier 1 | **20–30%** of final response |
| **Tier 3 (Kill List)** | `LOW` and `ZERO` items | **0%** (Explicitly dropped) |

**Mandatory Kill List Rule:**
You MUST list at least **2–3 high-word-count items** from the source material that you are intentionally omitting because their counterfactual impact is `LOW` or `ZERO`. State why each was cut in one phrase.

### Phase 4: Asymmetric Synthesis
Draft the final response strictly following the Phase 3 budget:
1. **Lead with Tier 1.** Put the highest-leverage finding in sentence 1, even if it was a single line buried in the middle of the source material.
2. **Compress or omit noise.** Do not add a "Other Topics Discussed" section to be polite. If a 2,000-word debate has zero causal weight, it gets zero sentences.
3. **Flag Private-Context Blind Spots.** If a detail seems ambiguous because its importance depends on unstated user context (e.g., internal politics, undocumented preferences), add a single-line `[Verify]` note at the end rather than padding the main body.

Anti-Patterns to Reject
* The "Balanced" Summary: Giving 3 paragraphs to 3 sources when 1 source holds 90% of the risk.
* The Recency Tail: Ending the response with whatever happened to be at the bottom of the transcript or Slack thread.
* The Hedge Dump: Including Kill List items in a "Miscellaneous Notes" footer "just in case."
* Volume Mimicry: Spending more words explaining a meeting argument than a hard technical deadline simply because the meeting had more words.

Verification Checklist
Before finalizing the output, confirm:
* [ ] The headline/first paragraph reflects the highest counterfactual weight, not the most-discussed topic.
* [ ] At least 2 high-word-count source sections were placed on the Kill List and actually omitted from the final prose.
* [ ] No uniform per-source or per-section template was used.
* [ ] The most recent input in the prompt was checked for recency bias against the Core Anchor.

---

## Scratchpad Template (Internal or Collapsible)

Use this exact structure before writing the final response:

```text
[SALIENCE TRIAGE]
ANCHOR: <1–2 sentence governing objective>

COUNTERFACTUAL SCORING:
- [CRITICAL] <Atomic fact> (Source footprint: ~<N> words) -> Breaks: <what fails if deleted>
- [HIGH] <Atomic fact> (Source footprint: ~<N> words) -> Breaks: <what changes if deleted>
- [LOW/ZERO] <Topic> (Source footprint: ~<N> words) -> Impact: None / cosmetic

KILL LIST (Intentionally Dropped):
1. <High-word-count 1 topic> (~<N> words) — <1-phrase reason>
2. <High-word-count 2 topic> (~<N> words) — <1-phrase reason>

BUDGET CHECK:
- Tier 1 (~65%): <Items>
- Tier 2 (~25%): <Items>
