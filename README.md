# Scholar Revision Suite

A structured rule engine suite for large language model (LLM) assisted academic manuscript revision, with a formalized fidelity failure-mode taxonomy and an independent audit layer.

## Why this suite exists

LLM assisted manuscript revision is not harmless polishing. It is a transformation of verified scientific content, and it fails in classifiable ways. This suite encodes two defensive layers:

- **Prevention layer**: six section-level engines with embedded rules (pixel-level data preservation, causal-claim downgrading, anti-hype ceilings).
- **Audit layer**: an independent fidelity audit engine implementing the F1-F4 failure-mode taxonomy. Prevention rules, however strict, cannot eliminate the introduction of scientific claims absent from the source manuscript; an independent audit pass is non-negotiable.

## The F1-F4 fidelity failure-mode taxonomy

| Code | Failure mode | Definition |
|---|---|---|
| F1 | Concept-Object Misalignment | The revised sentence's subject, object, or qualifier points to a different conceptual entity than the source |
| F2 | Claim-Strength Inflation | The assertion strength exceeds what the source evidence supports |
| F3 | Numeric Fidelity Drift | Values are added, deleted, altered, or become inconsistent across sections |
| F4 | Detail Attrition | Mechanistic details, qualifiers, or linking logic are silently deleted |

Each mode carries subtypes, detection signatures, severity grading (S1 fatal / S2 major / S3 minor), and interception protocols. See `scholar-fidelity-audit/SKILL.md`.

All worked examples in this repository are anonymized: disciplinary surface details were altered while the error structures remain exactly as observed in real revision practice.

## Repository structure

```
scholar-orchestrator/    Full-text orchestration engine (dispatches section engines, cross-section终审)
scholar-introduction/    Introduction restructuring engine
scholar-methods/         Methods restructuring engine
scholar-results/         Results restructuring engine
scholar-discussion/      Discussion restructuring engine
scholar-conclusion/      Conclusion restructuring engine
scholar-abstract/        Abstract restructuring engine
scholar-fidelity-audit/  Fidelity audit engine (F1-F4 taxonomy, audit protocol, logging instrument)
```

Each skill is a standalone directory containing a `SKILL.md` file with YAML frontmatter, designed for LLM agent skill systems (Kimi, Claude, or any harness that supports skill-based prompting).

## Usage

- Full-manuscript restructuring: invoke `scholar-orchestrator`, which dispatches the six section engines in order (introduction, methods, results, discussion, conclusion, abstract last).
- Single-section revision: invoke the corresponding section engine directly.
- Fidelity audit of any source-revision text pair: invoke `scholar-fidelity-audit` in standalone mode.

The audit log format doubles as a research data-collection instrument: aggregated logs across manuscripts yield incidence rates and severity distributions for each failure mode.

## Citation

If you use this suite, please cite the repository (see `CITATION.cff`). A companion Comment article describing the taxonomy is in preparation.

## Maintainer

Zhichang Zhang

## License

MIT License. See `LICENSE`.

## Version correspondence

Each release is archived separately, so a published description always maps to a specific archive.

| Version | Zenodo DOI | Implements |
| --- | --- | --- |
| v1.0.0 | 10.5281/zenodo.24774970 | F1a/F1b/F1c, F2a/F2b/F2c, F3, F4a/F4b/F4c; severity labels S1 Fatal / S2 Major / S3 Minor; audit log without a verified flag |
| v1.1.0 | 10.5281/zenodo.25079141 | Adds F1d referent substitution; boundary rules; source-defect channel; `Verified` log field; descriptive severity labels; three withdrawn examples |

## What changed in v1.1.0

**Taxonomy corrections.** Three worked examples were reclassified after review, and no new examples were invented to replace them.

- F1a (category lifting): the example "the temporal profile of shear stress on blood flow" rewritten as "the temporal profile of baseline shear force" is not a category lift. It is two separate hits: F1d (referent substitution, shear stress is force per unit area) and F1b (qualifier addition, "baseline" is absent from the source). F1a now has no verified instance and is marked a candidate subtype.
- F1b (qualifier drift) is now "qualifier drift or addition", and the example previously filed under it — "crosslink-density-regulated degradation rate" rewritten as "degradation-rate-regulated crosslink density" — moves to F1c, because the regulatory direction is reversed.
- F2c (magnitude exaggeration): the example "40 Pa to 25 GPa spans 8.8 orders of magnitude, revised to nearly nine" was withdrawn. 8.8 is accurately described as "nearly nine", and a rounding-label dispute belongs to F3. F2c is now a candidate subtype with no verified instance.

**New in the audit engine.**

- F1d referent substitution, for one physical quantity or measurand replaced by another.
- Boundary rules, so the four modes stay separable: deletion is F4, replacement or addition is F1; a change of direction is F1c, a change of strength is F2b; severity is graded by what a reader would conclude.
- Source-defect channel. Verbatim restoration now applies only to verified units. When a revision corrects a source that is itself wrong, the change is logged as `SD` and returned to the author rather than counted as a hit. The object of the audit is fidelity to verified content, not fidelity to the source string.
- `Verified` field in the audit log, recording whether a source unit was checked against the original draft before comparison.
- Unsupported additions are logged as `uncoded`. They are forbidden at orchestrator Stage 7 but no F-code covers them; whether to promote them to a fifth code is an open design decision.

**Orchestrator.** The claim that category lifting is the highest-frequency concept-object error has been removed: its only supporting example was F1d + F1b, and no frequency data exists. The four-quadrant error table is now aligned with F1-F4.
