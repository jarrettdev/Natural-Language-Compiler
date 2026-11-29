# RCA — AWL-INTENT plan failed plan audit twice (2026-11-28)

Fresh rca-auditor, read-only, given only the receipts, brief, plan, ADR draft and repo.

- **Level: L4 (with a process share).** The decisions exist (ADR 0055 staging, ADR 0029/0059 ADR registry and
  revisions). What is missing is one contract that maps a touched path to its required follow-ups and their order.
  The pieces sit in planit SKILL.md:52-55 (checks only), ADR 0055, ADR 0029/0059, adr_record_gate.py:93-120,
  release/SKILL.md:19 and `integrity/mandated-paths.json` (path → pin kind, no regenerate tool). Each audit could
  only expose the next missing obligation.
- **Process share:** the planner missed SKILL.md:54. The PA-* audit rows live only in the claude.ai web kit, so a
  planner in this repo cannot pre-check against them.
- **Fix at level:** a hub change-obligations reference: pin kind → regenerate tool; self-ref member →
  stage/activate; new `adrs/NNNN` → registry rows plus gate and fixture; new `tools/nouns` → git add, then derive-*;
  fixed global order (edits → content tree → registry/install/mandated → evidence `--record` last).
- **Gate to add:** `tools/derive-change-obligations.py --paths <touch list>` prints the ordered obligations by
  composing derive-mandated-paths, derive-self-ref-set and the ADR 0029 rules. Back it with a fitness check that
  fails when a pin kind has no regenerate entry, and a plan lint that fails when a plan misses a printed obligation.
- **Cheapest scope for this change:** drop "exactly one" (K5) and K13 (the plan invented them); rely on the
  existing `assert-*-fails.py` glob (ci_fitness.py:166), so no ci_fitness edit; drop "Amends: ADR 0003"; put the
  I7 doc line in audited-work-loop-standard.md instead of planit SKILL.md (removes staging, the identity registry
  and evidence ordering). Changing I7 is the owner's call.

## Follow-on finding (planner, 2026-11-28)

Committing the failed audit receipts as `.json` put `r1-fail.json` into the self-ref gate-machinery set:
`derive_self_ref_set` treats any tracked `.py/.sh/.json` file that contains machinery needles (registry names,
`TRUSTED_FINGERPRINTS`, …) as machinery. Records are now stored as `.md`. Another obligation the change-obligations
tool should print: "a new tracked .json/.py/.sh must not change `derive-self-ref-set` output unless intended".
