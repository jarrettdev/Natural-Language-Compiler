# Plan audit r1 — FAIL (record)

Stored as Markdown so the tracked file is not read as gate machinery by derive-self-ref-set.

```json
{
  "producer_role": "bbp-proposer",
  "adversarial_auditor_role": "bbp-reviewer",
  "verdict": "FAIL",
  "ssot_leaf_ids": ["I1", "I2", "I3", "I4", "I5", "I6", "I7"],
  "ssot_exit_status": "plan-audit-fail-awl-intent-receipt",
  "quality_snapshot": {"opportunities": 15, "ops": 8, "defects": 7, "quality": 0.5333333333333333},
  "findings": [
    {"id": "AWL-INTENT", "result": "FAIL", "note": "I1,I4,I6 served by S1; I5 by S2; I7 by S3. Evidence gap: brief I2 lists FAIL, N/A, WAIVED, missing result, other values, and case-insensitive PASS; brief I3 lists empty OR missing note. S1 driver and S2 landmine use only 4 receipts (valid, no row, FAIL, empty note), so the evidence does not deliver I2 (N/A/WAIVED/missing/lowercase pass) or I3 (missing note). I7 step S3 edits .agents/skills/planit/SKILL.md, which is pinned identity_registry+install_hash (integrity/mandated-paths.json:76-80); without moving those pins the S3 stop predicate cannot be MET, so the I7 step's evidence is undeliverable as written. No invention found (upstream issue draft and hub-content-tree refresh trace to brief defaults / ADR 0050)."},
    {"id": "PA-DECIDE", "result": "FAIL", "note": "S1 predicate 'grep -rn AWL-INTENT tools/nouns shows the literal in exactly one function' is not mechanical (grep reports lines, not functions) and becomes false once S2's landmine logic lands in a noun (sibling thin wrappers keep logic under tools/nouns, e.g. tools/assert-planit-stale-evidence-fails.py -> nouns.planit_identity) with AWL-INTENT fixture receipts. S3 predicate 'ci_fitness diff shows only FINDINGS pin + gate-set manifest mismatch' will also show mandate-pins identity/install-hash errors (mandated_paths.py:169-201) unless pins move, which no step plans."},
    {"id": "PA-GATE", "result": "PASS", "note": "S2 landmine drives the real install_audit (plan_audit.py:27) and plan_audit_blockers (compliance.py:227) in a temp root with planit-in-progress active; S2's local revert of S1 proves it can fail. Coverage gap of the cases is counted under AWL-INTENT."},
    {"id": "PA-GOD", "result": "PASS", "note": "S1 = predicate + two callers in one boundary; S2 = landmine + wiring; S3 = docs/receipt/hash/issue draft. S3 is a grab-bag but all are close-out of the same change."},
    {"id": "PA-SINGLE", "result": "PASS", "note": "validate_plan_audit in fitness_quality_metric.py next to validate_q2_adversarial (line 88); plan_audit.py:24 and compliance.py:247 both route to it via tools/fitness-quality-metric.py star import (no __all__ in noun, so the new name is exported)."},
    {"id": "PA-IMPACT", "result": "FAIL", "note": "Missed consumers: (1) SKILL.md edit moves three pins: integrity/planit-skill-registry.json content_sha256 (== current SKILL sha d7bc38...), integrity/nlc-install-hashes.json, .nlc/planit-change-evidence.json planit_skill_sha256; fitness_mandate_inheritance.py:33 and planit identity fail otherwise; prior receipt .nlc/plan-audit.json avoided SKILL.md for exactly this reason. (2) tools/nlc_plan_audit.py:11 __all__ names '_validate_q2'; renaming it in the noun leaves a dangling export (noun star import drops underscore names) - 'three files only' excludes it. (3) docs/TERMS.md:395 and docs/nlc/HUMAN-JUDGMENT-GATES.md:11 describe the receipt as Q2-only. (4) S2 landmine noun home unnamed."},
    {"id": "PA-BOUND", "result": "FAIL", "note": "Boundary declares (ok, reason) and three reasons, but not the failure for findings missing / not a list / non-dict entries / non-string result or note / duplicate AWL-INTENT rows (one PASS, one FAIL). Default-closed behaviour for these is undeclared."},
    {"id": "PA-ORDER", "result": "FAIL", "note": "integrity/check-inputs.json ('source': tools/nouns/check_inputs/check_inputs.py) and integrity/mandated-paths.json ('Do not hand-edit') are derived snapshots with --write modes (check_inputs.py:278, mandated_paths.py:258). Plan says 'wire it' into them without saying regenerate after the ci_fitness.py edit; a hand edit would breach the brief's forbid clause (editing a gate's expected output). Also the plan-audit receipt install belongs before S1 (AWL Phase 4 before Phase 5), not in S3."},
    {"id": "PA-SCOPE", "result": "PASS", "note": "I6 respected: compliance.py:210 change-adversarial, produce_package.py:86, fitness_quality_metric.py:265 untouched (line numbers verified). Out-of-scope items (web kit, model-family fields, upstream filing, historical exports) not touched."},
    {"id": "PA-REQ", "result": "PASS", "note": "I1-I7 each testable by driver/landmine/grep/doc read."},
    {"id": "PA-SECRETS", "result": "PASS", "note": "No keys, tokens or identity in scope; signing left to owner."},
    {"id": "PA-TIER", "result": "PASS", "note": "T2 declared with reason (non-blocking row)."},
    {"id": "GATE-STD", "result": "PASS", "note": "New landmine emits ASSERT:PASS/FAIL with exit 0/1 like siblings; verify emits a blocker line; install exits 1."},
    {"id": "CONTROL-LIFECYCLE", "result": "FAIL", "note": "Standard (audited-work-loop-standard.md:241) requires the known-bad legitimate verifier change to succeed through staging via assert-verifier-change-via-staging-passes (exists, ci_fitness.py:955); plan substitutes an uncommitted local revert. Sign step names only the gate-set manifest, omitting identity registry, install hash and planit-change-evidence pins moved by the SKILL.md edit."},
    {"id": "ADR-CLASS", "result": "FAIL", "note": "Plan states no CHARTER Step 1 change class (CHARTER.md:328-339) and no ADR decision. Its own version class 'minor' maps to 'ratify new ADRs/rules' (.agents/instructions/change-version-class.md:8); tightening a receipt adopters' verify reads could be argued major (line 14). Plan neither drafts an ADR for owner ratification nor records why AWL standard PR #5 suffices."}
  ],
  "correlation": "producer and auditor are both Claude models; same family"
}
```
