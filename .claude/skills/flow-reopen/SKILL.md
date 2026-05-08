---
name: flow-reopen
description: Create a new ZoFlow item to rework a previously-completed (done) item. Preserves the audit trail by linking the new item back via revises:. Use when the user runs /flow-reopen, finds a bug in a shipped feature, or has late review feedback on a done item.
---

# /flow-reopen

In ZoFlow, `done` is permanent. Rework spawns a **new** item with `revises: <ORIGINAL_ID>` so the audit trail is preserved.

## Inputs

- `/flow-reopen ZOF-0042` — interactive; ask for the rework reason
- `/flow-reopen ZOF-0042 "Login still fails on Safari"` — reason inline
- `/flow-reopen ZOF-0042 "Login still fails on Safari" --type bug` — explicit type override

## Pre-checks

1. **Verify the original item exists**. Read `.zoflow/items/<ORIGINAL_ID>.md`. If missing, tell the user.
2. **Verify the original is actually done**. Read its `status:`. If not `done`:
   - If `in-progress`/`in-review`/`testing` — the work isn't finished; user probably wants `/flow-status` or just to continue. Tell them and stop.
   - If `ready`/`draft` — same; nothing to reopen yet. Tell them and stop.
3. **Read `.zoflow/flow.config.yaml`** for prefix and sprint settings.

## Procedure

1. **Gather rework details**:
   - **Reason** — why is this being reopened? Bug? Late review feedback? Spec gap discovered? Whatever the user provides goes into the new item's body and informs the spec.
   - **Type inference**: default the new item's type based on the reason:
     - "bug", "broken", "fails", "regression" → `bug`
     - "feedback", "review", "polish" → `chore` or `refactor` depending on scope
     - Anything else → match the original's type
   - User can override with `--type`.
   - **Title** — propose `Rework: <ORIGINAL_TITLE>` or, if the reason is specific, derive from the reason. The user can edit.

2. **Compute the new item ID** using the same logic as `/flow-add` (sequential from `.zoflow/items/` max, or external tracker ID if `tracker.external.enabled`).

3. **Resolve the current sprint** (same as `/flow-add`).

4. **Show the proposed rework item to the user**:
   ```
   Reopening ZOF-0042 (Add login flow, type: feature, status: done) →

     New item:
       ID:       ZOF-0058
       Type:     bug
       Title:    Rework: Add login flow — Safari incompatibility
       Status:   ready
       Sprint:   2026-W19
       revises:  ZOF-0042

     Reason / Description:
       Login button is unresponsive on Safari 16.x — appears the
       click handler isn't binding. Reported by QA on 2026-05-08.

     Acceptance criteria (proposed):
       - Login completes successfully on Safari 16+
       - Existing tests still pass on Chrome and Firefox
       - Add Safari to the CI test matrix

   Approve, edit, or cancel?
   ```

5. **Write the new item file** to `.zoflow/items/<NEW_ID>.md` from the template. Set:
   - `revises: <ORIGINAL_ID>`
   - `status: ready` by default
   - All other fields per the proposal

6. **Auto-generate the spec** — same procedure as `/flow-init`'s post-ingestion step / `/flow-add` step 6. Brief the spec generator with the original item's spec content (read `.zoflow/specs/<ORIGINAL_ID>-spec.md`) so the rework spec can reference what was originally built. Write to `.zoflow/specs/<NEW_ID>-spec.md`.

7. **Update the original item** (audit trail enrichment, optional but useful):
   - Add a "Notes" line to the original item's body: `Reopened by <NEW_ID> on <today>: <reason>` — append, don't overwrite.
   - **Do not change the original's `status: done`.** It stays done.

8. **Update the sprint dashboard**:
   - Add the new item to the Ready section (or wherever appropriate per status).
   - In the new item's row, surface the revises link visually for quick context: `ZOF-0058 — Rework: Add login flow — Safari incompatibility (revises ZOF-0042)`.

9. **Confirm**:
   ```
   ZOF-0058 created — bug, size: S, revises ZOF-0042.
   Spec: .zoflow/specs/ZOF-0058-spec.md
   Original ZOF-0042 unchanged (still done).
   Sprint 2026-W19 updated.
   ```

## Notes for the model

- **Audit trail is the point.** Never modify the original's `status` or revert it to a non-done state. The `revises:` link is the only relationship.
- **Chained reworks**: if the user runs `/flow-reopen ZOF-0058` later, the new item's `revises:` field points to `ZOF-0058`, not back to the very first item. This forms a chain you can walk to find the rework history.
- **Multiple reasons in one rework**: if the reason describes several distinct bugs, suggest `/flow-task` instead so the rework fans out into multiple tracked items.
- **Date fields**: today's date in `YYYY-MM-DD` format.
- **External tracker sync**: if enabled, push the new item per `tracker.external.sync_events`.

## When NOT to use this skill

- The original item isn't `done` yet — work isn't finished, no rework needed.
- The user wants to **fix** an in-progress item without losing context — they should just keep working on it (no reopen needed).
- The rework is large enough to be its own initiative, not a fix on the original — use `/flow-init` or `/flow-task` instead and don't link back.
