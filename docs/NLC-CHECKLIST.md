# NLC checklist

Short version. If you only remember one line: **interview first, gates decide, humans ship.**

## Before you start

1. **Be on the right branch.** NLC work happens on `docs/deterministic-spine` in
   `~/code/Natural-Language-Coding`. The 06:17 cron pulls upstream `main`; run
   `nlc-branch-sync` yourself if you're unsure. Commit before syncing — it
   refuses on uncommitted changes.
2. **Check the repo.** Run `nlc-preflight .`
   - `1` → not an NLC repo; use the normal grilling workflow.
   - `2` → run `nlc upgrade`, then `nlc doctor`, then continue.
   - `0` → go.

## The loop

3. **Interview.** Run NLC's `/interview` (or planit intake). Answer the questions.
   Do **not** also run grilling — it's the same conversation.
4. **Check the brief.** Run `fresh-reader` on `.nlc/interview-packet.json`.
   Read its reconstruction and say what's wrong. Fix the brief, not the reader.
5. **Plan.** Run `/planit`. Read the plan before approving it.
6. **Build.** Implement the plan. Don't hand-edit generated output, loosen tests,
   or edit gates to get a pass.
7. **Verify.** Run `nlc verify` (or `verify-deep`). You get PASS/FAIL with
   evidence — not an opinion. No evidence, no PASS.
8. **Stuck twice?** Stop retrying. Run `rca-auditor`, fix the constraint
   (brief/spec/ADR/gate), then rebuild.
9. **Ship.** A green build is not shipped. You run `ship-check` and sign off.

## Never

- Skip the interview "because it's obvious".
- Load the whole thesis as context — read the one-page card instead
  (`theory/deterministic-spine-principles.md`).
- Force-push the docs branch or let the sync auto-resolve conflicts.
- Add a new skill, agent or gate for this without §11.5 numbers to justify it.
