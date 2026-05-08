---
name: flow-add
description: Add a single item to the active ZoFlow sprint and auto-generate its detailed spec. Use when the user runs /flow-add, asks to add a single backlog item, feature, bug, or task without fan-out. For tickets that may need fan-out into multiple items, use /flow-task instead.
---

# /flow-add

Appends one item to the active sprint, then immediately auto-generates its detailed spec.

## Inputs

- `/flow-add` — interactive; ask the user to describe the item
- `/flow-add "Add password reset endpoint"` — title given inline; ask for any clarifying details
- `/flow-add` followed by pasted detail — treat the paste as the item description

## Pre-checks

1. **Verify ZoFlow is set up.** `.zoflow/flow.config.yaml` must exist. If not, tell the user to run `/flow-init` first.

2. **Read `.zoflow/flow.config.yaml`** for `project.id_prefix`, `sprint.cadence`, and `tracker.external.*`.

## Procedure

1. **Gather item details**. From the user input or inline argument, derive:
   - **Title** — short, imperative ("Add X", "Fix Y", "Refactor Z").
   - **Type** — `feature` | `bug` | `chore` | `refactor` | `spike`. Default to `feature` if unclear; ask if ambiguous.
   - **Description** — one or two sentences explaining the work.
   - **Acceptance criteria** — at least one bullet describing observable success. If the user didn't give criteria, propose them based on the description.
   - Optional: `depends_on` (item IDs that must finish first), `parent_ticket` (rare for `/flow-add`; usually empty).

2. **Compute the item ID**:
   - If `tracker.external.enabled: true`: tell the user to create the ticket in the external tracker first and provide the ID. Use that ID.
   - Else: glob `.zoflow/items/<PREFIX>-*.md`, find the max numeric suffix, increment by 1, zero-pad to 4 digits. E.g. `ZOF-0042` → `ZOF-0043`.

3. **Resolve the current sprint** (same logic as `/flow-init`'s sprint resolution):
   - `sprint.cadence: biweekly` → current ISO week (`YYYY-Www`). Create from `.zoflow/templates/sprint.md` if it doesn't exist.
   - `sprint.cadence: continuous` → `current`. Create from template if missing.

4. **Show the proposed item to the user before writing**:
   ```
   I'll add:

     ID:     ZOF-0043
     Type:   feature
     Title:  Add password reset endpoint
     Status: ready                              ← default for new items
     Sprint: 2026-W19

     Description:
       Allow users to reset their password via an emailed token.

     Acceptance criteria:
       - POST /auth/password-reset accepts an email
       - Token is single-use and expires in 30 minutes
       - Reset success returns 204; failure 400 with reason

   Approve, edit, or cancel?
   ```
   Wait for the user's response.

5. **Write the item file** to `.zoflow/items/<ID>.md` from `.zoflow/templates/item.md`, filling in the frontmatter and body. Set `status: ready` by default (use `draft` only if the user explicitly says "not ready yet").

6. **Auto-generate the spec.** This is the same procedure as `/flow-init`'s post-ingestion spec generation:
   - Read `.zoflow/templates/spec.md` as the schema.
   - Generate spec content:
     - **Goal** — derive from the item's description.
     - **Approach** — high-level plan based on the type and surface area.
     - **Implementation steps** — best-guess decomposition.
     - **Files expected to change** — derive from project structure if obvious; leave `TBD` if not.
     - **Definition of Done (per-spec checklist)** — start from template default, add criteria from the item's acceptance criteria.
     - **Test plan** — concrete tests for each AC. If UI work, name flows for Playwright.
     - **Frontmatter** — `size` (XS/S/M/L/XL), `token_estimate` (rough total tokens — used by `/flow-start`'s pre-flight), `surfaces` (list of subsystems touched), `risk` (low/medium/high).
   - Write to `.zoflow/specs/<ID>-spec.md`.

7. **Update the item file** with `spec: <ID>-spec` and `size: <X>` matching the spec.

8. **Update the sprint dashboard**:
   - **Insert the new item** in the appropriate section (Ready by default, or Draft if `status: draft`).
   - **Position**: append to the end of the section unless the user specifies a priority. If the user says "high priority", ask: "Insert at position 1, or another spot in Ready?"
   - Order in the Ready section is the backlog order — `/flow-start` (no args) picks the first item, top-down.

9. **Confirm**:
   ```
   ZOF-0043 added — feature, size: S, est: ~12k tokens
   Spec: .zoflow/specs/ZOF-0043-spec.md
   Sprint 2026-W19 updated.
   ```

## Notes for the model

- **One item, no fan-out.** If the user's input clearly describes multiple deliverables, suggest `/flow-task` instead and stop.
- **Default to status: ready** unless told otherwise. Items in `draft` aren't picked up by `/flow-start`.
- **Date fields**: today's date in `YYYY-MM-DD` format.
- **External tracker sync** (if enabled): after writing locally, push to the configured provider per `tracker.external.sync_events`. If the MCP isn't available, write a `.pending-sync` marker and continue.

## When NOT to use this skill

- The user has a ticket-style description that may decompose into multiple items — use `/flow-task` instead.
- The user is pasting a PRD or large doc — use `/flow-init`.
- The user wants to begin work on an item — use `/flow-start`.
