# Plan — AWL-INTENT receipt check (revision 2)

Brief: [`awl-intent-receipt.md`](awl-intent-receipt.md). Branch: `feat/awl-intent-receipt` off `fork/main` (worktree
`~/code/nlc-awl-intent`), PR to fork `main` for owner review. Producer: planning session (Claude Opus 5.5). This
session never writes the code.

Revision 2 answers plan audit 1 (FAIL, 7/15): adds failure cases for I2/I3, malformed and duplicate rows, pin
regeneration for SKILL.md, generator-only wiring, the staging known-bad, the wrapper and docs callers, and a class and
ADR decision.

## Intake

| Input | Value | Source |
|---|---|---|
| Outcome | A plan-audit receipt without exactly one AWL-INTENT PASS row with a note is refused at install and by verify while planit is active | brief |
| In scope | I1–I7 | brief |
| Out of scope | web kit, model-family fields, upstream filing, historical exports | brief |
| Root | `~/code/nlc-awl-intent` (hub worktree) | — |
| Tier | T2: changes a verify gate every planit user hits | — |
| Multi-step | yes, S0–S4 | — |
| Charter class | **E** (boundary meaning): changes what a valid `.nlc/plan-audit.json` must contain, a file adopters produce and the hub consumes | CHARTER.md Step 1 |
| ADR | **Draft ADR 0062 "Plan audit receipt carries the intent row"**, Status: Proposed. Class E needs ratification before implementation (CHARTER.md:391); the owner ratifies or rejects. No code step starts until then | CHARTER.md:391 |
| Version class | **Minor** (assumption for the owner to confirm): new requirement on an existing receipt, no removed field or renamed verb. Not major: change-version-class.md:14 names published *verb* contracts; the receipt is a gate input, and the error names the missing row | change-version-class.md:8,14 |
| Decisions in force | AWL standard Phase 4 AWL-INTENT (fork PR #5); ADR 0003; ADR 0010; ADR 0050; ADR 0057 | repo |
| Done, proven by | `python3 tools/assert-plan-audit-intent-row-fails.py` → `ASSERT:PASS`; `python3 tools/assert-verifier-change-via-staging-passes.py` exit 0; `ci_fitness` on a clean worktree shows no failure absent from the `fork/main` baseline except the gate-set manifest mismatch | — |

## Boundary

`plan-audit receipt (JSON dict) → validate_plan_audit(data) → (ok: bool, reason: str)`.

Refusals (each `ok=False`, reason names the case):
- Q2 fails (existing `validate_q2_adversarial` reasons, unchanged)
- `findings` missing or not a list
- a `findings` entry that is not an object, or whose `id` is not a string
- no entry with `id == "AWL-INTENT"`
- more than one entry with `id == "AWL-INTENT"`
- its `result` missing, not a string, or not `PASS` case-insensitively (covers `FAIL`, `N/A`, `WAIVED`, `INCONCLUSIVE`, any other string)
- its `note` missing, not a string, or blank after strip

Acceptance: exactly one AWL-INTENT entry, `result` equal to `pass` case-insensitively, non-blank `note`.
Callers: install exits 1 with `Plan audit invalid: <reason>`; verify adds `plan-audit invalid: <reason>`.

## Cases (shared by S1 driver and S2 landmine)

| # | Receipt | Expect |
|---|---|---|
| K0 | valid, `result: "PASS"` | accept |
| K1 | valid, `result: "pass"` | accept |
| K2 | no `findings` key | refuse |
| K3 | `findings` is a string | refuse |
| K4 | findings without AWL-INTENT | refuse |
| K5 | two AWL-INTENT entries | refuse |
| K6 | result `FAIL` | refuse |
| K7 | result `N/A` | refuse |
| K8 | result `WAIVED` | refuse |
| K9 | result missing | refuse |
| K10 | result `bogus` | refuse |
| K11 | note missing | refuse |
| K12 | note `"   "` | refuse |
| K13 | a findings entry that is a string | refuse |

## Steps

### S0 — Ratify, then record this plan's audit receipt

- Owner ratifies (or rejects) draft ADR 0062 and confirms the version class. Stop predicate: ADR 0062 reads
  `Status: Accepted` with a `Ratified-by:` line written by the owner. Agents never write that line.
- Install this plan's PASS plan-audit export (it carries an AWL-INTENT PASS row) with
  `./nlc maintainer plan-audit --from <export.json>` before S1. Stop predicate: the command prints `plan-audit:MET`.

### S1 — One predicate, two callers (I1–I4, I6)

- Add `validate_plan_audit(data)` in `tools/nouns/fitness_quality_metric/fitness_quality_metric.py` next to
  `validate_q2_adversarial` (unchanged). It is exported through the existing star import in
  `tools/fitness-quality-metric.py`.
- `tools/nouns/plan_audit/plan_audit.py`: `_validate_q2` keeps its name (listed in `tools/nlc_plan_audit.py`
  `__all__`) and now delegates to `validate_plan_audit`. `tools/nouns/compliance/compliance.py`
  `plan_audit_blockers` calls `validate_plan_audit`. Other Q2 callers (`compliance.py:210`, `produce_package.py:86`,
  `fitness_quality_metric.py:265`) are untouched.
- Touch: `fitness_quality_metric.py`, `plan_audit.py`, `compliance.py`.
- Stop predicate: a driver runs K0–K13 through `validate_plan_audit` and exits 0 only if every row matches the
  table; an AST scan of `tools/nouns/fitness_quality_metric/` finds the string literal `"AWL-INTENT"` inside exactly
  one function def, `validate_plan_audit` (exit 0/1).

### S2 — Landmine (I5)

- Logic in a new noun `tools/nouns/plan_audit_intent_landmine/` (sibling pattern: landmine mains in
  `nouns.planit_identity`); thin wrapper `tools/assert-plan-audit-intent-row-fails.py`. Run `gate-scope --add` for
  both paths before writing them.
- In a temp root with an active `.nlc/planit-in-progress.json`, for each of K0–K13: call `install_audit`, and with
  the receipt placed at `.nlc/plan-audit.json` call `plan_audit_blockers`. Both must agree with the table. Prints
  `ASSERT:PASS` / `ASSERT:FAIL`, exit 0/1.
- Wire: edit `tools/nouns/ci_fitness/ci_fitness.py` to run it next to sibling landmines, then **regenerate** with
  `python3 tools/derive-check-inputs.py --write` and `python3 tools/derive-mandated-paths.py --write`.
  Never hand-edit `integrity/check-inputs.json` or `integrity/mandated-paths.json`.
- Stop predicate: landmine exit 0 with `ASSERT:PASS`; with S1's `plan_audit_blockers` call reverted in the working
  tree (not committed), the landmine exits 1; restore, re-run, exit 0.

### S3 — Docs (I7) and pins

- `.agents/skills/planit/SKILL.md` Phase 4 machine-receipt line: the export must carry exactly one `AWL-INTENT`
  finding with `result: PASS` and a note citing brief lines and plan steps, or install and verify refuse it.
- `docs/TERMS.md:395` and `docs/nlc/HUMAN-JUDGMENT-GATES.md:11`: "Q2" becomes "Q2 plus an AWL-INTENT PASS row".
- Regenerate SKILL.md's pins with repo tools, never by hand: `python3 tools/fitness-planit-identity.py --record`
  (identity registry and `.nlc/planit-change-evidence.json`), `python3 tools/nlc-install-hash-update.py`
  (install hashes), then `python3 tools/derive-mandated-paths.py --write` again.
- Stop predicate: `python3 tools/fitness-planit-identity.py --check-evidence` exit 0;
  `python3 tools/nlc-install-verify.py` exit 0; the mandated-paths check in `ci_fitness` reports no pin errors.

### S4 — Prove and package

- Recompute `integrity/hub-content-tree-hash.txt` **from a clean worktree**.
- Draft (do not file) the upstream issue at `.nlc/briefs/awl-intent-receipt-upstream-issue.md`, noting the fork's
  ADR number may collide upstream.
- Stop predicate: on a clean worktree, `./nlc gate hub-content-tree-fresh --tree .` → MET;
  `python3 tools/assert-verifier-change-via-staging-passes.py` exit 0; `ci_fitness` failures ⊆ baseline
  (FINDINGS.md pins) ∪ {gate-set manifest mismatch}.

## Control lifecycle (gate change)

- **Create:** S1–S2. **Change:** one function plus the landmine table; `assert-verifier-change-via-staging-passes`
  stays green (cited in S4) as the known-bad for a legitimate verifier change.
- **Sign:** the gate-set manifest (already mismatched on `fork/main` since PR #5) is regenerated and signed by the
  owner. Identity registry, change evidence and install hashes are regenerated by repo tools in S3 (no signature).
- **Ingest / bootstrap:** adopters with an active planit session fail verify until their next plan audit carries the
  row; the reason line names the missing case. No active session, no effect.
- **Rotate:** not applicable.

## Audit hooks

- Plan audit: fresh agent, brief + this plan + repo. Includes AWL-INTENT. Correlation: producer and auditor both
  Claude (no other model family on this box).
- Per step: fresh agent with the diff and real output.
- Ship: owner reviews the PR, ratifies ADR 0062, signs the gate-set manifest.
