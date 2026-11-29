# ADR 0062: Plan audit receipt carries the intent row

- Status: Accepted
- Date: 2026-11-28
- Revision: 1
- Deciders: Human manager
- Ratified-by: Human manager (owner approval 2026-11-28; version class minor)
- Class: E (boundary meaning: the plan-audit receipt)
- Corpus: nlc
- Related: [ADR 0003](0003-systems-extension-agent-nouns.md) (audit roles). Additive: no existing rule changes.

## Context

A plan can pass every structural audit row and still build the wrong thing. Tests compiled from that plan inherit
the mistake, so every gate goes green (Deterministic Spine thesis v7 §1, "intent error"). The audited work loop
standard already makes **AWL-INTENT** a blocking Phase 4 check and makes the ratified brief a required input
(`.agents/skills/planit/references/audited-work-loop-standard.md`). But `.nlc/plan-audit.json` is validated only
for `ssot_leaf_ids` and `quality_snapshot` (`validate_q2_adversarial`). A receipt with no intent row installs and
passes `./nlc verify`. The check is a habit, not a gate.

## Decision

1. A valid plan-audit receipt has a `findings[]` entry with `id: "AWL-INTENT"`, `result: "PASS"` (case-insensitive) and a non-blank `note`. The note should cite brief lines and plan steps; the machine checks only that it is not
   blank, and the citations are the auditor's job.
2. One function, `validate_plan_audit`, holds this rule. `./nlc maintainer plan-audit --from` and `./nlc verify`
   both call it. The execution-audit receipt and the produce package are unchanged.
3. A landmine (`assert-plan-audit-intent-row-fails`) proves each refusal and the accepted shape, and runs in
   `ci_fitness`.

## Consequences

- Adopters with an active planit session fail verify until their next plan audit carries the row. The error names
  the missing case. Sessions not using planit are unaffected.
- Version class: minor (a new requirement on an existing receipt; nothing removed or renamed).
- The gate-set manifest is re-signed by the owner after the change lands.

## Known-bad

A receipt that passes Q2 but has no AWL-INTENT row, or has it as FAIL, N/A, WAIVED, or PASS with no note, is
refused by both install and verify.
