# EGM work TODO — resume here

Fresh session? Read this first. It is the state of the `egm/deterministic-spine`
branch and the open work around it. Update it before ending a session.

## Where we are (2026-11-28)

- Repo: `~/code/Natural-Language-Coding`, branch `egm/deterministic-spine`,
  tracking `fork/egm/deterministic-spine`.
- `fork/main` and this branch are both at `4efa56db` (merge of PR #5), which
  includes PR #4 (docs/thesis/checklist).
- Daily sync: cron 06:17 runs
  `~/code/deterministic-spine-skills/bin/nlc-branch-sync` (merge `origin/main`
  → branch → push fork; refuses on tracked changes/conflicts; no force-push).
- Content digest `integrity/hub-content-tree-hash.txt` verifies on this tree.

## Done

- [x] Thesis v7.1 in `theory/deterministic-spine-thesis.md`; one-page compiled
      card in `theory/deterministic-spine-principles.md`; README indexes both.
- [x] Short working checklist `docs/NLC-CHECKLIST.md`: interview → fresh-reader →
      plan + `/audit plan` (with AWL-INTENT row) → readiness → build fresh →
      verify + `/audit step` → RCA → ship.
- [x] NLC native fix: **AWL-INTENT** blocking check + required brief input in
      `.agents/skills/planit/references/audited-work-loop-standard.md`
      (PR #5, merged into fork main).
- [x] Four skills + preflight outside the repo: `~/code/deterministic-spine-skills/`
      (`fresh-reader`, `intent-approver`, `holdout-author`, `rca-auditor`;
      `bin/nlc-preflight`; `bin/nlc-branch-sync`). Home thesis and card are
      symlinks into this repo.
- [x] Decisions recorded: `docs/WORKFLOW-DECISIONS.md` (the `~/notes` file links here)
      (ADR-NLC-001 AWL-INTENT row; ADR-NLC-002 withdrawn 2026-11-28).
- [x] Trial of the four skills on one real feature in an external repo
      (`~/code/deterministic-spine-skills/trial/`): 8/8 holdout after one
      oracle-defect triage; cost still unmetered.

## Open, in order

1. **Re-sign the gate-set manifest.** PR #5 edited a signed file. On `fork/main`,
   `gate_set_manifest_errors` reports `bytes do not match current gate-set tree`.
   Owner must regenerate the manifest and re-sign (agent must not sign, C8).
   Until then `ci_fitness` is red by design.
2. **Adapter follow-up: add AWL-INTENT to the planit adapter checklist.**
   The installed `plan-audit-checklist.md` (synced planit skill) still lacks the
   row. Upstream it after AWL-INTENT lands in the distribution; until then the
   checklist's manual row + ship-check is the enforcement.
3. **Measure §11.5.** Run the protocol on one real repository with **token cost**
   recorded. The current trial is missing cost, visible/holdout gap and
   false-positive sampling. Measurement, not a gate (ADR-NLC-002 withdrawn).
4. **Use the checklist on the next NLC task** and log misses, especially a
   missing AWL-INTENT receipt row. The deterministic receipt check (handoff C2)
   no longer waits for misses.
## Resume commands

```sh
cd ~/code/Natural-Language-Coding
git switch egm/deterministic-spine
nlc-branch-sync                     # safe; refuses on dirty tracked files
nlc-preflight .                     # NLC status + compiler version check
```

Then read `docs/NLC-CHECKLIST.md`, `theory/deterministic-spine-principles.md`,
and this file. Do not load the full thesis as context.

## Log

- 2026-11-28: branch created; thesis + card + checklist committed; AWL-INTENT PR
  #5 merged into fork main; egm branch fast-forwarded; this TODO added.
- 2026-11-28 (later): handoff `nlc-handoff-rh-to-intent.md` picked up. Freeze
  withdrawn (thesis v7.2, `318bc571`). Found: `nlc verify` is red on a clean HEAD
  only from the upstream FINDINGS.md commit pins (ADR 0050), and the gate-set
  manifest bytes still mismatch (item 1). Intent id drift: native AWL-INTENT vs
  PA-INTENT in the checklist and ADR-NLC-001. The native plan-audit receipt
  validator (`validate_q2_adversarial`) ignores `findings[]`, so nothing machine
  checks the intent row yet. `~/code/deterministic-spine-skills` is not under
  git. Candidate scope for the next round waits on the owner.
