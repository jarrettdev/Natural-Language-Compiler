# Plan — AWL-INTENT receipt check (revision 5)

Brief: [`awl-intent-receipt.md`](awl-intent-receipt.md). Branch: `feat/awl-intent-receipt` off `fork/main`, in the
main checkout `~/code/Natural-Language-Coding`; pull `fork/feat/awl-intent-receipt` before every commit and push;
PR to fork `main` for owner review. Producer: planning session (Claude Opus 5.5). This session never writes the code.

Revision 5 closes plan audit 4's one gap (I6: the shared compliance helper `_validate_q2_adversarial` also
serves change-adversarial receipts, so S1 must not edit it). Revision 4 fixed plan audit 3 (2 rows: the I7 stop predicate could not fail; `fitness-mandate-inheritance` was
not run) and takes its advisories. Revision 3 followed two failed plan audits and an RCA (`awl-intent-audits/`). The owner chose the smallest scope:
planit SKILL.md is not edited (brief I7 amended), no "exactly one" rule, no `ci_fitness.py` edit (the existing
`assert-*-fails.py` glob at `tools/nouns/ci_fitness/ci_fitness.py:166` runs the landmine), and ADR 0062 is additive (no Amends).

## Intake

| Input | Value | Source |
|---|---|---|
| Outcome | A plan-audit receipt without an AWL-INTENT PASS row with a note is refused at install, and by verify while planit is active | brief |
| In scope | I1–I7 | brief |
| Out of scope | planit SKILL.md, web kit, model-family fields, upstream filing, historical exports | brief |
| Root | `~/code/Natural-Language-Coding` | — |
| Tier | T2: changes a gate every planit user hits | — |
| Multi-step | yes, S0–S4 | — |
| Charter class | **E** (boundary meaning: what a valid `.nlc/plan-audit.json` contains) | CHARTER.md Step 1 |
| ADR | Draft ADR 0062, Status: Proposed, additive. Ratified by the owner before S1 (CHARTER.md:391) | — |
| Version class | **Minor** (owner default): a new requirement on an existing receipt; nothing removed or renamed | change-version-class.md:8 |
| Pins on touched files | all `gate_set_manifest` only (checked in `integrity/mandated-paths.json`); none is a self-ref member, so no staging. Owner re-signs the manifest (already mismatched on `fork/main`) | mandated-paths.json |
| Done, proven by | landmine `ASSERT:PASS`; `assert-verifier-change-via-staging-passes.py` exit 0; `fitness-mandate-inheritance.py` MET or INCOMPLETE; `ci_fitness` failures on a clean worktree ⊆ the `fork/main` baseline | — |

Baseline on `fork/main`, measured by plan audit 2: `fitness-planit-identity.py --check-evidence` NOT_MET,
`fitness-gate-set-manifest` NOT_MET, FINDINGS.md commit-pin violation, adr record gate NOT_MET; `nlc-install-verify` MET.
This change must not add a failure outside that set.

## Boundary

`plan-audit receipt (JSON dict) → validate_plan_audit(data) → (ok: bool, reason: str)`.

Refusals (`ok=False`, reason names the case):
- Q2 fails (existing `validate_q2_adversarial` reasons, unchanged)
- `findings` missing or not a list
- no entry that is an object with `id == "AWL-INTENT"` (non-object entries and other ids are ignored)
- the first such entry's `result` missing, not a string, or not `pass` case-insensitively
- its `note` missing, not a string, or blank after strip

Callers: install exits 1 with `Plan audit invalid: <reason>` (install always validates, as today); verify adds
`plan-audit invalid: <reason>` while planit is active (as today).

## Cases (S1 driver and S2 landmine share this table)

| # | Receipt | Expect | Leaf |
|---|---|---|---|
| K0 | valid, `result: "PASS"` | accept | I1 |
| K1 | valid, `result: "pass"` | accept | I2 |
| K2 | no `findings` key | refuse | I1 |
| K3 | `findings` is a string | refuse | I1 |
| K4 | findings without AWL-INTENT | refuse | I1 |
| K6 | result `FAIL` | refuse | I2 |
| K7 | result `N/A` | refuse | I2 |
| K8 | result `WAIVED` | refuse | I2 |
| K9 | result missing | refuse | I2 |
| K10 | result `bogus` | refuse | I2 |
| K11 | note missing | refuse | I3 |
| K12 | note `"   "` | refuse | I3 |
| K14 | valid AWL-INTENT row but Q2 fields missing | refuse | I1 (Q2 still applies) |
| K15 | valid Q2 receipt with no AWL-INTENT row, as `.nlc/change-adversarial.json` through `change_adversarial_blockers` | accept (no blocker) | I6 |
| K16 | same non-hub root as K15 but no `.nlc/change-adversarial.json` | blocker (proves K15 reaches the check, not an early return) | I6 |

K15/K16 run in a temp root that `is_hub_repo` rejects and that holds `goals/demo/implementation.py`, so
`change_adversarial_blockers` does not return early (compliance.py:196-199).

## Steps

### S0 — Ratify, then record this plan's audit

- Owner ratifies ADR 0062 (Status: Accepted, `Ratified-by:` and the owner's approval sidecar, all written by the
  owner) and confirms minor. Stop predicate: the ADR reads `Status: Accepted` with a non-empty `Ratified-by:`.
- Install this plan's PASS audit export with `./nlc maintainer plan-audit --from <export.json>`. Stop predicate:
  prints `plan-audit:MET`.

### S1 — One predicate, two callers (I1–I4, I6)

- Add `validate_plan_audit(data)` in `tools/nouns/fitness_quality_metric/fitness_quality_metric.py` beside
  `validate_q2_adversarial` (unchanged); exported by the star import in `tools/fitness-quality-metric.py`.
- `tools/nouns/plan_audit/plan_audit.py`: `_validate_q2` keeps its name (in `tools/nlc_plan_audit.py` `__all__`) and
  delegates to `validate_plan_audit`. `tools/nouns/compliance/compliance.py` `plan_audit_blockers` calls
  `validate_plan_audit`. Other Q2 callers (`compliance.py:210`, `produce_package.py:86`,
  `fitness_quality_metric.py:265`) untouched.
- Stop predicate (exit 0/1 each):
  1. a driver runs every K row through `validate_plan_audit` and matches the table;
  2. an AST scan of all `tools/**/*.py`, excluding `tools/nouns/assert_plan_audit_intent_row_fails/`, finds the
     literal `"AWL-INTENT"` only inside `validate_plan_audit`;
  3. an AST scan shows `_validate_q2` (plan_audit.py) and `plan_audit_blockers` (compliance.py) each call
     `validate_plan_audit` (direct call or attribute call on the loaded module, e.g. `mod.validate_plan_audit`);
  4. (I6) an AST comparison against `fork/main` shows the source of `change_adversarial_blockers` and the loader
     helper `_validate_q2_adversarial` (both in `compliance.py`) and `validate_q2_adversarial`
     (`fitness_quality_metric.py`) byte-identical, and `git diff fork/main -- tools/nouns/produce_package/` is empty.
     `plan_audit_blockers` therefore loads `validate_plan_audit` itself rather than changing the shared helper.

### S2 — Landmine (I5)

- Logic in new noun `tools/nouns/assert_plan_audit_intent_row_fails/` with the standard noun file set (`__init__.py`,
  `README.md`, `adjectives.txt`, `fields.txt`, `schemas/verbs.schema.json`, as sibling nouns have); thin wrapper
  `tools/assert-plan-audit-intent-row-fails.py` (picked up by the glob at `tools/nouns/ci_fitness/ci_fitness.py:166`). `gate-scope --add` both
  paths before writing.
- In a temp root with an active `.nlc/planit-in-progress.json`, for each K row: `install_audit` result, and
  `plan_audit_blockers` with the receipt at `.nlc/plan-audit.json`. Both must match the table; K15/K16 run `change_adversarial_blockers` instead. Prints
  `ASSERT:PASS`/`ASSERT:FAIL`, exit 0/1.
- Stop predicate: exit 0 `ASSERT:PASS`. Known-bad, each in the working tree and restored, never committed: revert
  the `plan_audit_blockers` call → exit 1; revert the `_validate_q2` delegation → exit 1.

### S3 — Docs (I7)

- `.agents/skills/planit/references/audited-work-loop-standard.md` Phase 4: after the AWL-INTENT check, one
  sentence: the machine receipt (`./nlc maintainer plan-audit --from`) must carry an `AWL-INTENT` finding with
  `result: PASS` and a note citing brief lines and plan steps, or install and verify refuse it.
- `docs/TERMS.md:395` and `docs/nlc/HUMAN-JUDGMENT-GATES.md:11`: "Q2" becomes "Q2 plus an AWL-INTENT PASS row".
- Stop predicate: `grep -c "plan-audit --from"` ≥ 1 in audited-work-loop-standard.md (0 today); `grep -c
  "AWL-INTENT"` ≥ 1 in TERMS.md and HUMAN-JUDGMENT-GATES.md (0 today).

### S4 — Registry, regenerate, prove (fixed order)

1. Draft (do not file) `.nlc/briefs/awl-intent-receipt-upstream-issue.md` (notes the fork ADR number may collide).
2. ADR registry rows for 0062: `adrs/README.md` table, `adrs/INDEX.md`, `adrs/ACTIVE.md`, `adrs/CATALOG.md`,
   `docs/ADR-ENFORCEMENT.md`, and `integrity/adr-gates.json` record
   `{"gate": "tools/nlc_plan_audit.py", "fixture": "tools/assert-plan-audit-intent-row-fails.py"}` (the install
   adapter runs the new rule). INDEX and ACTIVE carry the same lineage `L-0062`; the ADR-ENFORCEMENT status reads
   `bound`.
3. `git add` all new and changed files (derive tools read `git ls-files`).
4. `python3 tools/derive-check-inputs.py --write`, then `python3 tools/derive-mandated-paths.py --write`,
   then `python3 tools/nlc-adr-bind-snapshot.py` (bind snapshot) — generators only, never hand edits.
5. `git add` the regenerated files, commit; then in a clean worktree of that commit run its own
   `python3 tools/sync-hub-content-tree-hash.py`, copy the hash file back, commit it.
- Stop predicate, on a clean worktree of the final commit: `./nlc gate hub-content-tree-fresh --tree .` MET;
  landmine `ASSERT:PASS`; `python3 tools/assert-verifier-change-via-staging-passes.py` exit 0;
  `python3 tools/ci_fitness.py` failures ⊆ baseline above; `python3 tools/derive-self-ref-set.py` lists the same
  paths as on `fork/main` (a tracked `.json` that quotes machinery names joins the set, which is why audit records
  are stored as `.md`; the S0 PASS export must pass this check too); `python3 tools/fitness-mandate-inheritance.py` prints
  `MANDATE_INHERITANCE:MET` or `INCOMPLETE`; the adr record gate shows no `0062:` error.

## Control lifecycle

- **Create:** S1–S2. **Change:** one function plus the K table; `assert-verifier-change-via-staging-passes` stays
  green as the known-bad for a legitimate verifier change.
- **Sign:** owner re-signs the gate-set manifest and ratifies ADR 0062. No agent signs.
- **Ingest / bootstrap:** adopters with an active planit session fail verify until their next plan audit carries the
  row; the reason names the case. Install refuses such receipts at once.
- **Rotate:** not applicable. **Staging:** not needed; no touched file is a self-ref member.

## Audit hooks

- Plan audit: fresh agent; brief + plan + ADR + repo; includes AWL-INTENT. Same-family (both Claude), labelled.
- Per step: fresh agent with the diff and real output.
- Ship: owner reviews the PR, ratifies ADR 0062, signs the gate-set manifest.

## Audit record

Plan audit 5: **PASS 15/15** (`.nlc/plan-audit-export-awl-intent-receipt.json`, installed in S0). Non-blocking
advisories, not folded in so the audited plan stays as audited: (1) a third S2 known-bad pointing the compliance
loader helper at `validate_plan_audit` (expect exit 1 via K15); (2) the importlib loader is copied in three places,
one shared loader later; (3) bump ADR 0062's Revision if its text changes again before ratification; (4) owner
confirms minor deliberately.
