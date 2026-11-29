# Plan audit r4 — FAIL (record)

```json
{
  "producer_role": "bbp-proposer",
  "adversarial_auditor_role": "bbp-reviewer",
  "verdict": "FAIL",
  "ssot_leaf_ids": [
    "I1",
    "I2",
    "I3",
    "I4",
    "I5",
    "I6",
    "I7"
  ],
  "ssot_exit_status": "plan-audit-fail-awl-intent-receipt-r4",
  "quality_snapshot": {
    "opportunities": 15,
    "ops": 14,
    "defects": 1,
    "quality": 0.9333
  },
  "findings": [
    {
      "id": "AWL-INTENT",
      "result": "FAIL",
      "note": "Coverage: I1 Boundary + K0,K2-K4,K14; I2 K1,K6-K10; I3 K11-K12; I4 S1 predicates 2-3 (grep: AWL-INTENT absent from tools/ today, clean baseline); I5 S2 (both callers, two revert known-bads); I7 S3, whose greps are now non-vacuous (ran: plan-audit --from count 0 in audited-work-loop-standard.md; AWL-INTENT count 0 in docs/TERMS.md and docs/nlc/HUMAN-JUDGMENT-GATES.md), so r3's I7 failure is fixed. Nothing invented; ADR 0062 additive, consistent with brief. FAIL on I6: S1 predicate 4 cannot deliver its clause. change_adversarial_blockers (fork/main compliance.py:193) does not call validate_q2_adversarial directly; it calls the module-local loader helper _validate_q2_adversarial at compliance.py:15-24, which plan_audit_blockers (compliance.py:247) also uses and which S1 must touch or sit beside to reach validate_plan_audit. A change to that helper (e.g. routing it to validate_plan_audit) makes execution-audit receipts require AWL-INTENT while predicate 4 stays green: the line-range diff covers only 193-213 and the AST identity check covers only the quality-metric function. No landmine exercises change-adversarial (grep of tools/assert-* and assert nouns: none). Decidability: 'no change inside 193-213' is decidable only if read as fork/main old-side hunk lines; the plan should say so or use AST."
    },
    {
      "id": "PA-DECIDE",
      "result": "PASS",
      "note": "Class E, ADR 0062 Proposed, ratification before S1 (plan:22-23, S0; CHARTER.md:391 bars class E implementation until ratified). Advisory: change-version-class.md treats tightening a published verb contract as major; plan-audit --from input gets stricter, owner should confirm minor knowingly."
    },
    {
      "id": "PA-GATE",
      "result": "PASS",
      "note": "r3 fix confirmed: S4 stop predicate now runs tools/fitness-mandate-inheritance.py expecting MET or INCOMPLETE. File exists (382-byte adapter over nouns/fitness_mandate_inheritance). Today it prints 'VIOLATION integrity/mandated-paths.json: drift versus derive_mandated_paths (regenerate)' and MANDATE_INHERITANCE:NOT_MET, exit 1; the drift comes from the tracked draft ADR, and S4 step 4 regenerates mandated-paths after S0 ratification, so MET/INCOMPLETE is reachable. INCOMPLETE is the unsigned-manifest outcome (unsigned_manifest_incomplete in the noun), matching SKILL.md 'unsigned manifest is INCOMPLETE, not done'. Pins checked: every touched file maps to gate_set_manifest only in integrity/mandated-paths.json."
    },
    {
      "id": "PA-GOD",
      "result": "PASS",
      "note": "One small pure function beside validate_q2_adversarial; nouns/fitness_quality_metric/__init__.py star-imports with no __all__, tools/fitness-quality-metric.py star-imports the noun, so it is exported."
    },
    {
      "id": "PA-SINGLE",
      "result": "PASS",
      "note": "Install: nlc_plan_audit.py -> install_audit -> _validate_q2 (plan_audit.py:15,28). Verify: plan_audit_blockers (compliance.py:227-250). S1 predicates 2 and 3 enforce one home. Advisory: say whether an attribute call mod.validate_plan_audit via a new loader counts for predicate 3 (compliance loads the module dynamically)."
    },
    {
      "id": "PA-IMPACT",
      "result": "PASS",
      "note": "No other tracked consumer builds plan-audit receipts: only nlc_hub_cli, plan_audit noun/adapter and compliance reference install_audit/plan_audit_blockers/plan-audit.json. Tracked receipts: .nlc/plan-audit.json (S0 replaces) plus historical exports (out of scope). .nlc/planit-in-progress.json exists but is untracked."
    },
    {
      "id": "PA-BOUND",
      "result": "PASS",
      "note": "Messages match code: 'Plan audit invalid:' plan_audit.py:55, 'plan-audit invalid:' compliance.py:249. Landmine noun takes the standard file set like tools/nouns/assert_adr_history_fails (adjectives.txt, fields.txt, __init__.py, README.md, schemas/verbs.schema.json)."
    },
    {
      "id": "PA-ORDER",
      "result": "PASS",
      "note": "S0 ratify before S1; git add before derive tools that read git ls-files; regenerated files re-added; hash computed last in a clean worktree with that worktree's sync-hub-content-tree-hash.py. r3 ordering advisories taken."
    },
    {
      "id": "PA-SCOPE",
      "result": "PASS",
      "note": "SKILL.md, web kit, model-family fields, upstream filing, historical exports excluded; upstream issue drafted only (S4.1). See AWL-INTENT for the I6 evidence gap."
    },
    {
      "id": "PA-REQ",
      "result": "PASS",
      "note": "Every leaf I1-I7 maps to a step; forbid clause held: no exemption broadened, no historical receipt rewritten, signing is the owner's (S0, Control lifecycle Sign)."
    },
    {
      "id": "PA-SECRETS",
      "result": "PASS",
      "note": "No secrets handled; Ratified-by, approval sidecar and manifest signature are owner-written."
    },
    {
      "id": "PA-TIER",
      "result": "PASS",
      "note": "T2 justified: alters a verify/install gate every planit user hits."
    },
    {
      "id": "GATE-STD",
      "result": "PASS",
      "note": "Machine verdicts throughout. The new landmine is run by the glob at tools/nouns/ci_fitness/ci_fitness.py:166 (plan cites tools/ci_fitness.py:166; the adapter at tools/ci_fitness.py is 19+ lines that import the noun; citation advisory). Record gate runs fixtures (adr_record_gate.py:130-151). hub-content-tree-fresh, assert-verifier-change-via-staging-passes exist."
    },
    {
      "id": "CONTROL-LIFECYCLE",
      "result": "PASS",
      "note": "Create/change/sign/ingest-bootstrap/rotate walked. Ran derive-self-ref-set: SELF_REF_SET:23, no touched path is a member, so staging is correctly not needed; S4 rechecks the set and the S0 export (tracked .json) is called out."
    },
    {
      "id": "ADR-CLASS",
      "result": "PASS",
      "note": "Header matches 0061 format, Class E, no Amends. New record gate tools/nlc_plan_audit.py: adr_record_gate.py:120-123 only requires gate and fixture to be existing files and runs only the fixture (141-151), so the row is accepted. The file exists and is the install adapter that routes to _validate_q2, so it is on the rule's install path (truer than r3's fitness-quality-metric choice); it does not cover the verify path, which the fixture covers. Record gate is NOT_MET on this branch today for unrelated 0039 (cross-device link in temp clone) and 0050 fixtures, matching the stated baseline; no 0062 error today because 0062 is not yet in ACTIVE.md. Advisory: ADR Decision 1 says the note cites brief lines and plan steps, but the machine checks non-blank only; say so."
    }
  ],
  "correlation": "producer and auditor are both Claude models; same family"
}
```
