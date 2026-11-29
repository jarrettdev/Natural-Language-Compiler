# Deterministic Spine — principles card (compiled from the thesis)

**Attribution.** Compiled from [`deterministic-spine-thesis.md`](deterministic-spine-thesis.md) v7.2. The thesis and `CHARTER.md` remain authoritative; this card is a one-page checklist, not a second rulebook. Where they disagree, the charter and thesis win. Do not load the full thesis as prompt context.

**NLC carve-out.** Inside an NLC repo the brief is `.nlc/interview-packet.json`: run the fresh reader on that packet, never a parallel brief, and do not run grilling there.

## Claims

- **1a.** Reliability against implementation errors comes from deterministic verification, not more agents.
- **1b.** Reliability against intent errors comes only from checks whose knowledge of the intent does not pass through the spec.
- **2.** Intent must be written down; the test is a reader with nothing but the written artifact.
- **3.** Fix the source and regenerate; hand-editing generated output is patching a compiled binary.
- **4.** Dependence on LLM judgment shrinks for every finding that can be codified.
- **5.** Capability is a property of model + spec + verifier; the scaffold mostly decides the bill.

## Boundary checks

| Boundary | Check |
|---|---|
| Human → brief | Fresh reader reconstructs intent; human answers "what's wrong?"; corrections rewrite the brief. In NLC: on the interview packet |
| Brief → prompt | Appendix A (proposed): assumption ledger + diff; not yet in the method |
| Brief → spec | Intent approver checks spec against brief and ADRs |
| Spec → reader | Comprehension: someone with only the spec can explain it |
| Agents → process | Evidence-based verdicts: checkable citations, or FAIL |
| Process → code | Traceability: every requirement maps to code and a test |

## Evidence rule

A PASS with no re-checkable citation (test name + result, command + exit code, `file:line`) is FAIL.

## Never rules (derived; the charter owns them)

- The session that wrote an artifact never reviews it.
- A reviewer never sees the conversation that produced the artifact.
- Reviews never edit what they review.
- Gates and oracles are code, protected from the implementer.
- Humans decide tradeoffs; findings are evidence, not vetoes.
- After two gate failures, run RCA instead of retrying.

## Audit questions for an NLC change

1. Does it keep implementation checks and intent checks separate?
2. Does any intent check learn the intent only from the spec?
3. Does any check that could be code currently depend on a model?

## Compiled companions (owner's box)

The card is fed to four skills in `~/code/deterministic-spine-skills/skills/`:
`fresh-reader` (active ratification), `intent-approver` (brief → spec), `holdout-author` (brief-derived oracle), `rca-auditor` (constraint-level fix). Gates stay code; none of these replaces `/planit` or `/verify`.
