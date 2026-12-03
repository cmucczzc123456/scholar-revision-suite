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
