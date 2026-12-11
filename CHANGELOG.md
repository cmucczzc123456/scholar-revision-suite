# Repo sync changelog (scholar-revision-suite)

Applied to local copies in `.skills/` and ready to commit upstream.
Two files changed: `scholar-fidelity-audit/SKILL.md`, `scholar-orchestrator/SKILL.md`.

## scholar-fidelity-audit/SKILL.md

1. **F1 definition broadened** to cover referent-bearing modifiers the source does not contain (was: referent differs only).
2. **F1a example withdrawn and reclassified.** "shear stress on blood flow" -> "baseline shear force" was filed as category lifting; it is F1d + F1b. F1a now has no verified instance and is marked a candidate subtype.
3. **F1b renamed** "qualifier drift" -> "qualifier drift or addition", with the "baseline" addition as its example.
4. **F1c gains the crosslink example**, previously filed under F1b. The regulatory direction is reversed, so the boundary rules place it in F1c.
5. **F1d referent substitution added** (shear stress -> shear force; different measurands). Carries a note to verify the source sentence: the manuscript gives "on the vessel wall", the tool previously gave "on blood flow".
6. **F2c example withdrawn.** 8.8 orders is accurately described as "nearly nine", so the example was not a failure, and a rounding-label dispute belongs to F3. F2c is now a candidate subtype with no verified instance.
7. **Severity labels** S1 Fatal / S2 Major / S3 Minor replaced by the manuscript's descriptive wording; F1d added to S1 examples, F1b addition to S2.
8. **New "Boundary rules" section**: deletion -> F4, replacement/addition -> F1; direction -> F1c, strength -> F2b; severity by reader consequence. Also states that unsupported additions are logged as `uncoded` and that promoting them to a fifth code is an open decision.
9. **New "Source-defect channel" section**: verbatim restoration applies only to verified units; a revision that corrects a defective source is logged as `SD` and returned to the author, not counted as a hit.
10. **Audit protocol**: step 1 now marks which units and values are verified; step 4 can route to the source-defect channel.
11. **Log format**: `Verified` field added; `Failure mode` accepts F1d, `SD`, `uncoded`; `Action` accepts "Return to author".
12. **Frontmatter description** updated for the boundary rules and source-defect channel.

## scholar-orchestrator/SKILL.md

1. **"Highest-frequency error" claim removed.** Category lifting was called the most frequent concept-object error on the strength of an example that is actually F1d + F1b. No subtype is claimed to be most frequent until the logs are counted.
2. **Magnitude example withdrawn** (40 Pa -> 25 GPa, "近九个" -> "约九个") for the same reason as F2c; replaced by a recomputation instruction.
3. **Four-quadrant table realigned** from (concept-object / over-claiming / numeric precision / faulty collocation) to the audit taxonomy F1-F4. "Faulty collocation" had no counterpart in the audit engine.
