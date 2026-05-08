---
name: flow-rollover
description: Close the current ZoFlow sprint and open the next one (biweekly cadence only). Carries unfinished items to the new sprint, archives the old one. Use when the user runs /flow-rollover or asks to start a new sprint.
---

# /flow-rollover

Closes the current sprint, archives it, opens the next one, and carries unfinished items forward.

## Inputs

- `/flow-rollover` — close current, open next biweekly sprint
- `/flow-rollover --target <SPRINT_ID>` — explicit target ID (e.g. `2026-W21`) instead of computing the next one
- `/flow-rollover --no-carry` — close current without carrying anything forward (rare; usually you want carry-forward)

## Pre-checks

1. **Read `flow.config.yaml`**.
   - If `sprint.cadence: continuous`, **stop**: rollover is meaningful only for `biweekly`. Tell the user: "Cadence is continuous; there's no rollover. Items just flow through `current.md`."
   - If `sprint.cadence: biweekly`, proceed.

2. **Resolve the current sprint file** (current ISO week → `YYYY-Www`). If it doesn't exist, tell the user and stop — there's nothing to close.

3. **Check for in-progress items.** Read all items the sprint references. If any have `status: in-progress`:
   - List them and ask: "These items are in-progress — finish them first, or carry them as-is to the next sprint?"
   - Default to "carry as-is" if the user just confirms. Never silently mark in-progress items as not-started.

## Procedure

1. **Compute the target sprint ID**:
   - If `--target` given, use it.
   - Else: next ISO week from today (e.g. if today is 2026-W19, target is 2026-W20).

2. **Determine items to carry forward** (unless `--no-carry` is set):
   - Carry: status in `draft`, `ready`, `in-progress`, `in-review`, `testing`. Anything not yet `done`.
   - Leave behind: `done` items stay in the closed sprint's archive.

3. **Show the rollover plan** to the user before writing anything:
   ```
   Close sprint 2026-W19 → archive
     - 12 items total: 8 done, 2 in-progress, 1 in-review, 1 testing

   Open sprint 2026-W20
     Carrying forward (4): ZOF-0042 (in-progress), ZOF-0050 (in-review),
                            ZOF-0051 (testing), ZOF-0055 (ready)

   Proceed?
   ```
   Wait for confirmation.

4. **On approval**:
   a. **Close current sprint**: in `.zoflow/sprints/<CURRENT>.md`, set `status: closed` in frontmatter and update `closes:` to today's date.
   b. **Move it to archive**: `.zoflow/sprints/<CURRENT>.md` → `.zoflow/archive/<CURRENT>.md`.
   c. **Create the new sprint file** at `.zoflow/sprints/<TARGET>.md` from `.zoflow/templates/sprint.md`. Set `id`, `cadence: biweekly`, `status: active`, `opened: <today>`, `closes:` empty (filled at next rollover).
   d. **Update each carried item's `sprint:` field** to the new sprint ID.
   e. **Insert items into the new sprint** under the appropriate status section, preserving their order from the closed sprint's Ready section (so backlog priority survives).
   f. **Note in the new sprint's "Notes"** section: "Carried forward from <CURRENT> on <today>: list of item IDs."

5. **Confirm to user**:
   ```
   Sprint 2026-W19 closed and archived.
   Sprint 2026-W20 is now active with 4 carried items.
   Run /flow-status to see the new dashboard.
   ```

## Notes for the model

- **Never modify done items.** They stay associated with the closed sprint forever — that's the audit trail.
- **External tracker sync** (if `tracker.external.enabled: true`): also push the status change events. If the MCP for the configured provider isn't available, write a `.pending-sync` marker in `.zoflow/` and continue locally.
- **Date handling**: ISO week computation. ISO weeks start Monday. Edge cases at year boundaries (week 52 → week 1 of next year) — make sure year increments correctly.
- **Be conservative**: always show the plan before file writes. Rollover touches many files; a wrong call is annoying to undo.

## When NOT to use this skill

- Cadence is `continuous` — there's nothing to roll over.
- The user wants to close the sprint without opening a new one — not a supported flow; ZoFlow always wants an active sprint.
- The user wants to merge two sprints — not a supported flow.
