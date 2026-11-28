# NLC checklist

Short version. If you remember one line: **interview first, audit independently, humans ship.**

## Before you start

1. **Branch.** Work on `egm/deterministic-spine` in `~/code/Natural-Language-Coding`.
   The 06:17 cron pulls upstream `main`; run `nlc-branch-sync` yourself if unsure.
   Commit first — sync refuses on tracked changes.
2. **Repo check.** `nlc-preflight .`
   `1` not NLC (use the normal workflow) · `2` run `nlc upgrade` then `nlc doctor` · `0` go.

## The loop

3. **Interview.** Run NLC's `/interview` (or planit intake) and answer the questions.
   Do not also grill. **This chat is the planner: from here it never writes code.**
4. **Brief check.** Run `fresh-reader` on `.nlc/interview-packet.json`. Read its
   reconstruction and say what's wrong. Fix the brief, not the reader.
5. **Plan + audit.** Run `/planit`. Read the plan before approving it.
   Then **open a fresh chat** and run `/audit plan`, attaching the plan, the brief and
   the ADRs. The planner does not audit itself.
   **Add one blocking row the stock checklist lacks:** `PA-INTENT: the plan satisfies
   the ratified brief.` Without it, a structurally perfect plan can build the wrong thing.
5a. **Fallback intent check.** Only if the audit chat can't take the brief: run
   `intent-approver` separately on brief + plan/spec + ADRs. Same question, loose verdict.
5b. **Readiness (cheap).** Fresh chat, plan + only the files it references:
   "What would you have to invent to build this?" Every answer goes back into the plan.
5c. **Large tasks only.** Write holdout tests from the brief (never from the plan),
   and optionally run an `egm-review` critic from a different model family.
6. **Build.** Use a **fresh implementer chat per step**, with the handoff packet and
   referenced files only. Never build in the planner chat. No hand-edits, no weakened
   tests, no gate edits.
7. **Verify.** `nlc verify` (or `verify-deep`), then `/audit step S<n>` in a fresh chat
   with the diff and the real output. Large: run the holdouts; triage failures.
8. **Stuck twice?** Stop retrying. Run `rca-auditor`, fix the constraint (brief, spec,
   ADR, gate), then rebuild.
9. **Ship.** A green build is not shipped. `ship-check` + your sign-off.
   Also confirm the plan-audit receipt contains a **PA-INTENT** row marked PASS.
   If the row is missing, do not ship: log it as a finding. Two misses means the
   row gets promoted to a deterministic receipt check (or becomes evidence for
   the upstream issue).

## Never

- Skip the interview or the intent check.
- Use a forked chat as a fresh reader/auditor — it inherits the planner's memory.
- Let the planner chat write code.
- Audit an artifact in the chat that produced it.
- Load the whole thesis; read `theory/deterministic-spine-principles.md`.
- Force-push the docs branch or let sync auto-resolve conflicts.
- Add skills, agents or gates without §11.5 numbers.
