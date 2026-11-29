# Brief — AWL-INTENT receipt check

Owner, 2026-11-28: "above all im just trying to improve nlc using the research we've done so that i and other devs
can be more productive with it while staying on the cutting edge of ai/agentic research." Defaults accepted: the
intent row is named AWL-INTENT; the change trials on the fork first, with an upstream issue drafted.

## Problem

A plan can pass every structural audit row and still build the wrong thing (thesis v7 §1, intent error). Fork PR #5
added a blocking **AWL-INTENT** row to the plan audit standard
(`.agents/skills/planit/references/audited-work-loop-standard.md`). Nothing checks it by machine:
`.nlc/plan-audit.json` is validated by `validate_q2_adversarial`, which reads `ssot_leaf_ids` and
`quality_snapshot` and ignores `findings[]`. A receipt with no intent row installs and passes `nlc verify`.

## Outcome

While a planit session is active, a plan-audit receipt that lacks an `AWL-INTENT` finding marked `PASS` with a
non-empty note is refused, both when installed (`./nlc maintainer plan-audit --from`) and by `./nlc verify`. Devs get
the intent check from the tool instead of from a checklist habit.

## Property leaf ids

- `I1` — intent-row-required: a plan-audit receipt without a `findings[]` entry `id == "AWL-INTENT"` is refused.
- `I2` — intent-row-pass: that entry's `result` must be `PASS` (case-insensitive); `FAIL`, `N/A`, `WAIVED`, missing
  or any other value is refused.
- `I3` — intent-row-evidence: a `PASS` entry with an empty or missing `note` is refused (PASS without evidence is FAIL).
- `I4` — one-predicate: the check lives in one function; install and verify both call it.
- `I5` — known-bad: a landmine proves each refusal (I1–I3) and that a valid receipt is accepted.
- `I6` — scope: the execution-audit receipt (`change-adversarial.json`) and produce package are not changed.
- `I7` — docs: planit SKILL.md's machine-receipt line names the AWL-INTENT requirement.

## Out of scope

- The claude.ai planit web kit (`plan-audit-checklist.md`, `gatekit.py`): not in this repo; separate follow-up.
- Model-family fields on receipts (handoff C3): separate change.
- Upstream PR to Zygotic-AI: an issue is drafted only; the owner decides whether to file it.
- Historical `.nlc/plan-audit-export-*.json` files: records of past audits, not rewritten.

## Forbid clause

Do not obtain MET by weakening a check, broadening an exemption, rewriting a historical receipt, or editing a gate's
expected output. Signing (gate-set manifest, ADR sidecars, `Ratified-by:`, `Released-by:`) is the owner's.
