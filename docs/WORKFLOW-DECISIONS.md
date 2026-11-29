# Workflow decisions (owner)

These govern the owner's working method on this fork, not NLC product behaviour,
so they live here and not in the product `adrs/` registry. `~/notes/nlc-decisions-2026-11-28.md`
is a symlink to this file.

## ADR-NLC-001 — Intent is checked as a blocking AWL-INTENT row in `/audit plan`

Status: accepted (owner, 2026-11-28). Amended 2026-11-28: the row id is
**AWL-INTENT**, the name NLC's audited-work-loop standard already uses (fork
PR #5); PA-INTENT is retired so every place says the same id.

Context: `/audit plan` checks plan structure (PA-DECIDE, PA-GATE, PA-GOD,
PA-SCOPE, PA-REQ, …) but never asks whether the plan does what the brief meant.
A structurally perfect plan can build the wrong thing; v7 makes an intent check
mandatory.

Decision:
- `/audit plan` runs in a fresh chat with plan, brief and ADRs attached.
- The auditor adds one blocking row the stock checklist lacks:
  `AWL-INTENT: the plan satisfies the ratified brief`.
- If the audit chat cannot take the brief, run `intent-approver` separately as
  a fallback; label its verdict as loose until it can carry a receipt.
- `ship-check` confirms the plan-audit receipt contains an AWL-INTENT row marked
  PASS. Missing row means no ship.
- Do not edit the shared planit skill from the docs branch. Upstreaming
  AWL-INTENT (with the brief as a required input) is a maintainer decision and
  needs its own issue/ADR.

Consequences (amended 2026-11-28 after ADR-NLC-002 was withdrawn): a
missing row no longer has to recur before it becomes a deterministic check;
the receipt check can be built directly through its own plan and audit.
Original: intent gets gatekit evidence instead of a loose opinion; one
fresh chat rather than two reviewers at the same boundary. Until upstream ships
the row, enforcement depends on the ship-check habit; log each miss.

## ADR-NLC-002 — No new mechanisms or gates until §11.5 runs

Status: **WITHDRAWN** (owner, 2026-11-28). Reason: it started as a guard against
the thesis *document* growing and was wrongly promoted to a rule about the
*tool*, where it blocked the goal of iterating on NLC to make developers more
productive. §11.5 measurement continues as a practice, not a gate. NLC's own
rules (producer ≠ auditor, plan audit before build, no gate written as a model
when it could be code) still apply to every change. Kept below for the record.

Context: thesis v7's status line says "Per ADR: no new mechanisms are added
until the protocol in §11.5 has been run on at least one real repository."
No such ADR existed in the repo or notes before this record.

Decision:
- No new skills, agent roles, gates or review loops are added to the NLC
  workflow on the strength of the thesis alone.
- Existing trials (the four skills, one real feature in an external repo) stand;
  they are the §11.5 attempt, but cost per accepted change is still unmetered.
- A recurring miss (for example a missing PA-INTENT row twice) is a ratchet
  trigger: promote it to a deterministic check, or use the misses as evidence
  for the upstream change.
- Adding a gate that could be code, but is implemented as a model, remains
  forbidden.

Consequences: the checklist stays small; improvements arrive as measured fixes,
not as new machinery. The freeze lifts when §11.5 numbers exist, including cost.
