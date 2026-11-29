# EGM work TODO — resume here

Fresh session? Read this first. It is the state of the `egm/deterministic-spine`
branch and the open work around it. Update it before ending a session.

## Where we are (2026-11-28, end of day)

- Repo: `~/code/Natural-Language-Coding`, branch `egm/deterministic-spine`,
  tracking `fork/egm/deterministic-spine`. **This is the only working branch.**
  Work in this one checkout (no extra worktrees); pull from the fork before every
  commit and push; merge to fork `main` by PR.
- Goal (owner): improve NLC from the Deterministic Spine research so devs are
  more productive with it, staying current with agentic research.
- Daily sync: cron 06:17 runs
  `~/code/deterministic-spine-skills/bin/nlc-branch-sync` (merge `origin/main`
  → branch → push fork; refuses on tracked changes/conflicts; no force-push).
- `nlc verify` on a clean tree fails only on the upstream FINDINGS.md commit pins
  (ADR 0050), same as `fork/main`. Compute the content digest
  (`tools/sync-hub-content-tree-hash.py`) **from a clean worktree**: a dirty tree
  hashes untracked files (`bench/`, the handoff file) and gives a wrong digest.

## Done

- [x] Thesis in `theory/deterministic-spine-thesis.md` (now **v7.2**: evidence
      freeze withdrawn); one-page card `theory/deterministic-spine-principles.md`.
- [x] Short working checklist `docs/NLC-CHECKLIST.md`: interview → fresh-reader →
      plan + `/audit plan` (with AWL-INTENT row) → readiness → build fresh →
      verify + `/audit step` → RCA → ship.
- [x] NLC native fix: **AWL-INTENT** blocking check + required brief input in
      `.agents/skills/planit/references/audited-work-loop-standard.md` (PR #5).
- [x] One name for the intent row: **AWL-INTENT** everywhere (PA-INTENT retired).
- [x] Workflow decisions in `docs/WORKFLOW-DECISIONS.md` (the `~/notes` file is a
      symlink to it): ADR-NLC-001 in force; ADR-NLC-002 (freeze) **withdrawn**.
- [x] Four skills + preflight in `~/code/deterministic-spine-skills/`, now under
      local git (no remote yet).
- [x] Trial of the four skills on one real feature in an external repo
      (`~/code/deterministic-spine-skills/trial/`): 8/8 holdout after one
      oracle-defect triage; cost still unmetered.
- [x] **AWL-INTENT receipt check — planned and audited.** Brief, plan (rev 5) and
      audit records in `.nlc/briefs/awl-intent-receipt*.md` and
      `.nlc/briefs/awl-intent-audits/`; PASS receipt
      `.nlc/plan-audit-export-awl-intent-receipt.json`; draft
      `adrs/0062-plan-audit-receipt-carries-intent-row.md` (Proposed). Plan audit
      failed 7 → 6 → 2 → 1 rows, then passed 15/15. No code yet.
- [x] History cleanup: personal-repo text removed from every commit of this
      branch; force-pushed once with owner approval (2026-11-28). `fork/main`
      never had it; the box mirror never had it.

## Open, in order

1. **Owner: ratify ADR 0062** (Status → Accepted, `Ratified-by:` line, version
   class minor). Agents never write that line. Then plan step S0 installs the PASS
   receipt with `./nlc maintainer plan-audit --from`.
2. **Build the AWL-INTENT receipt check** (plan S1–S4) in fresh implementer
   sessions, one step each, with a fresh `/audit step` after each. Then PR to fork
   `main`; draft (do not file) the upstream issue.
3. **Change-obligations tool** (RCA finding, the bigger dev-productivity win).
   NLC has no single list of "touch X → regenerate Y, in this order"; plans find
   the steps one audit at a time. Build `tools/derive-change-obligations.py
   --paths <touch list>` (pin kind → regenerate tool, self-ref → stage/activate,
   new ADR → registry rows, new noun → git add then derive-*, a fixed global order,
   and "a new tracked .json must not change `derive-self-ref-set`"), plus a
   fitness check and a plan lint. See `.nlc/briefs/awl-intent-audits/rca.md`.
   Own brief, plan and audit.
4. **Signing gap.** The only trusted key (`integrity/owner-keys/TRUSTED_FINGERPRINTS`)
   is the upstream maintainer's. The fork owner cannot sign release ADRs or the
   gate-set manifest. The manifest bytes still mismatch since PR #5; regenerate and
   sign belongs upstream (or to a key upstream authorises). Raise in the upstream issue.
5. **Model-family labels on receipts** (handoff C3): optional producer/auditor
   model-family fields; equal values are labelled "correlated", not failed.
6. **Web planit kit:** add AWL-INTENT to the claude.ai kit's
   `plan-audit-checklist.md` (not in this repo).
7. **Later, own branch:** holdout runner with three-way triage (handoff C5);
   §11.5 measurement with intent-check arms on the existing `bench/` harness
   (handoff C6; branch `bench/v3-chains`), with token cost.

## Resume commands

```sh
cd ~/code/Natural-Language-Coding
git switch egm/deterministic-spine
git pull --ff-only fork egm/deterministic-spine
nlc-preflight .                     # NLC status + compiler version check
```

Then read `docs/NLC-CHECKLIST.md`, `theory/deterministic-spine-principles.md`,
and this file. Do not load the full thesis as context.

## Log

- 2026-11-28: branch created; thesis + card + checklist committed; AWL-INTENT PR
  #5 merged into fork main; this TODO added.
- 2026-11-28 (later): handoff `nlc-handoff-rh-to-intent.md` picked up. Freeze
  withdrawn (thesis v7.2). Found: the native plan-audit receipt validator
  (`validate_q2_adversarial`) ignores `findings[]`, so nothing machine-checks the
  intent row; id drift AWL-INTENT vs PA-INTENT (fixed).
- 2026-11-28 (evening): AWL-INTENT receipt check planned through planit; five
  fresh plan audits (last PASS 15/15) and one fresh RCA. Feature branch
  `feat/awl-intent-receipt` merged here and deleted; this branch merged to fork
  `main`. Mistakes logged: committed audit receipts as `.json` joined the self-ref
  set (now `.md`); a content digest computed on a dirty tree (recomputed clean).
