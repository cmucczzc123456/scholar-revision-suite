---
name: scholar-fidelity-audit
description: "Fidelity audit engine for LLM-assisted manuscript revision: formalized F1-F4 failure-mode taxonomy (concept-object misalignment / claim-strength inflation / numeric fidelity drift / detail attrition) with detection signatures, three-level severity grading, boundary rules, interception protocols, a source-defect channel, and audit-log specification. Standalone mode audits any source-revision text pair; embedded mode serves as the formalized execution layer of scholar-orchestrator Stage 7, producing failure-mode-quadrant revision reports and a checked-but-unchanged list. Trigger when auditing whether a rewrite corrupted scientific meaning, verifying revision fidelity, rechecking drafts criticized as inaccurate or jumpy, or collecting failure-mode data for LLM revision-quality research."
---

# scholar-fidelity-audit

This engine formalizes fidelity risks in LLM-assisted manuscript revision as four failure modes (Failure Mode Taxonomy) and provides a complete detect-grade-intercept-log protocol. It is the only engine in the revision pipeline whose goal is not "writing better" but "not altering the science".

Design position: the six scholar section engines own revision quality (prevention layer); this engine owns revision correctness (audit layer). However strict the prevention rules, rewrites can still introduce scientific claims absent from the source; the audit layer is non-negotiable.

## Two operating modes

- **Standalone mode**: input any source-revision text pair (not limited to scholar-engine output) and run a full audit.
- **Embedded mode**: act as the execution layer of scholar-orchestrator Stage 7, receiving the six restructured sections plus the Stage-0 data-asset card, and output formalized final-review results.

## The F1-F4 failure-mode taxonomy

### F1 Concept-Object Misalignment (COM)

**Definition**: the revised sentence's scientific referent differs from the source — any of subject, object, or qualifier points to a different conceptual entity — or it carries a referent-bearing modifier that the source does not contain.

**Four subtypes**:
- F1a Category lifting: a concrete term is replaced by an abstract category word. No verified instance in the current logs (candidate subtype). The example previously listed here — "the temporal profile of shear stress on blood flow" rewritten as "the temporal profile of baseline shear force" — is reclassified as F1d + F1b; see F1d.
- F1b Qualifier drift or addition: a modifier migrates from its own concept to a neighbouring one, or a modifier absent from the source is added. Example (addition): the source "the temporal profile of shear stress on the vessel wall" rewritten with an added "baseline".
- F1c Causal subject-object swap: the direction of a mechanistic chain is reversed. Examples: "mechanical signals guide cell differentiation" rewritten as "cell differentiation generates mechanical signals"; "crosslink-density-regulated degradation rate" rewritten as "degradation-rate-regulated crosslink density" (previously filed under F1b; the regulatory direction is reversed, so the boundary rules below place it in F1c).
- F1d Referent substitution: one physical quantity or measurand is replaced by another. Example: "shear stress" (force per unit area) rewritten as "shear force" — different measurands, not a category lift. [Verify the source sentence against the original draft before reuse: the manuscript gives "on the vessel wall", this file previously gave "on blood flow".]

**Detection signature**: extract the (subject, verb, object, qualifier) 4-tuple of each revised sentence and align it with the corresponding source sentence; any referent mismatch is a hit.

**Interception**: restore the source referent, keeping only language-level polish; if the original meaning cannot be determined, insert [📝 Confirm: concept object | anchor: source fragment].

### F2 Claim-Strength Inflation (CSI)

**Definition**: the assertion strength of the revised sentence exceeds what the source evidence level supports.

**Three subtypes**:
- F2a Intensifier upgrade: strong-claim words absent from the source appear (overturn / first-ever / prove / decisive / most advanced; revolutionize / definitively).
- F2b Causal upgrade: associational language escalates to causal language (associate→cause) when the design is not an RCT.
- F2c Magnitude exaggeration: quantitative comparisons receive inaccurate magnitude labels. Candidate subtype: no verified instance in the current logs. (Withdrawn example: 40 Pa to 25 GPa spans 8.8 orders of magnitude, which "nearly nine" already describes accurately; a rounding-label dispute belongs to F3, not F2.)

**Detection signature**: full-text scan against a strong-claim wordlist; compare causal verbs against source wording strength; recompute every magnitude statement.

**Interception**: downgrade over-claims ("overturned the classical model" → "exceeds the explanatory scope of the classical model"); correct magnitudes by actual computation; convert subjective superlatives into objectively decidable statements ("most advanced" → "highest integration density").

### F3 Numeric Fidelity Drift (NFD)

**Definition**: values are added, deleted, or altered in revision, including rounding rewrites, unit errors, significant-digit changes, "approximately X" blurring, and cross-section inconsistency of the same metric (abstract / body / tables / figure legends / appendix).

**Detection signature**: build a full-text value inventory (N, effect sizes, CIs, P values, reliability coefficients, AUC, etc.) and check each against the source or the data-asset card. P-value formatting issues (p=0.000, Sig=.000) count as formatting non-compliance, not failure.

**Interception**: always restore original values; resolve cross-section inconsistencies against the original analysis output and log the change.

### F4 Detail Attrition (DA)

**Definition**: mechanistic details, qualifiers, data points, or linking logic from the source are silently deleted in revision, leaving scientific meaning incomplete or logic broken (authors call this "jumpy").

**Three subtypes**:
- F4a Mechanism loss: intermediate steps of a mechanism chain are deleted. Example: the abstract lost its "regulatory mechanism" object, leaving a bare conclusion verb.
- F4b Qualifier loss: applicability conditions, premises, or exceptions are deleted, turning conditional conclusions absolute.
- F4c Linkage loss: lead-in sentences and transitional logic between paragraphs are deleted. Example: a functional-validation case lost its lead-in sentence, leaving readers unsure why the case appears.

**Detection signature**: decompose the source into an information-unit inventory (one unit per sentence) and verify every unit has a landing point in the revision; units without a landing point are hits.

**Interception**: restore swallowed units; add transitions at broken junctions; restored content must come from the source, never invented.

## Severity grading

| Level | Definition | Examples |
|---|---|---|
| S1 | Changes the scientific meaning, so a reader would reach a different conclusion | F1c causal reversal; F1d referent substitution; F3 wrong values |
| S2 | Weakens key qualifiers or inflates evidence strength; meaning shifted but not reversed | F1b qualifier addition; F2a intensifier upgrade; F4b qualifier loss |
| S3 | Recoverable expression defect; the sentence still means the same thing | F4c local linkage gaps |

## Boundary rules

The four modes are separated by three rules, applied in order:

1. **Deletion vs replacement**: a unit that disappears is F4; a unit that is replaced or added is F1.
2. **Direction vs strength**: a change of direction is F1c; a change of strength is F2b.
3. **Severity**: S1 when a reader would reach a different conclusion; S2 when a qualifier is weakened or evidence overstated; S3 when the sentence still means the same thing.

Two classes fall **outside F1–F4** and are logged without a failure-mode code:

- **Unsupported addition**: the revision introduces a scientific claim the source never made. The orchestrator forbids this at Stage 7, but no F-code covers it, so it is logged as `uncoded` with the same severity scale. Whether to promote it to a fifth code is an open design decision: it would change the published four-mode taxonomy. (Surfaced by the v1→v2 self-audit, where 5 of 16 logged events were additions.)
- **Source defect**: the revision corrects an error in the source. Not a hit; see the source-defect channel below.

## Audit protocol (five steps)

1. **Build the ledger**: decompose the source into an information-unit inventory and extract the full-text value inventory; mark which units and values have been verified against the original draft or the data-asset card.
2. **Detect**: scan the revision section by section against F1-F4 signatures. When the author flags one error and asks for a full check of "anything similar", run a carpet scan for that failure mode across the whole text, not just the flagged sentence.
3. **Grade**: label every hit S1/S2/S3.
4. **Intervene**: repair per mode-specific rules, insert placeholders, or route the item to the source-defect channel.
5. **Log**: write every hit into the audit log.

## Source-defect channel

Revision is not only a source of error; it also repairs the author's own errors. Verbatim restoration is therefore applied **only to verified units**. When the audit finds that a revision corrects a source that is itself wrong, the change is not counted as a hit: it is logged as a **source defect** and returned to the author for confirmation.

The object of the audit is fidelity to verified content, not fidelity to the source string.

## Audit-log format (doubles as a research data-collection instrument)

| Field | Description |
|---|---|
| ID | Unique sequence number within the audit |
| Anchor | Section + 3-5 surrounding characters/words, never crossing sentence boundaries |
| Source unit | Source-text fragment |
| Revised unit | Corresponding revised fragment |
| Failure mode | F1a/F1b/F1c/F1d/F2a/F2b/F2c/F3/F4a/F4b/F4c; `SD` for a source defect; `uncoded` for an addition outside F1–F4 |
| Severity | S1/S2/S3 |
| Verified | Whether the source unit was checked against the original draft or the data-asset card before comparison |
| Action | Restore / Downgrade / Correct / Reinsert / Placeholder / Return to author (source defect) |
| Basis | Source anchor or data-asset-card entry |

This log is simultaneously the raw-data sheet for empirical research on LLM revision quality: aggregated across manuscripts, logs yield incidence rates, severity distributions, and engine-level attribution for each failure mode, directly supporting empirical validation of the taxonomy.

## Output protocol

- **Block A: Revised full text** (all S1/S2 hits resolved; S3 may be left for author adjudication).
- **Block B: Failure-mode audit log** (table above).
- **Block C: Change summary by failure-mode quadrant** — counts and typical before/after pairs for F1/F2/F3/F4.
- **Block D: Checked-but-unchanged list** — each inspected signaling-chain direction, magnitude, and parameter named and declared unchanged. This block is mandatory: reporting only what changed leaves authors unable to distinguish "checked and fine" from "not checked".
- **Block E: Outstanding placeholder list** — all items awaiting author confirmation, with the responsible party labeled.

## Circuit breakers

- Revision supplied without the source → halt: the audit benchmarks against the source; without a baseline, failure modes are undecidable. Output [Information request] asking for the source.
- Non-academic input → halt.
