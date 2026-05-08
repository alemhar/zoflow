---
name: flow-status
description: Print the current ZoFlow sprint dashboard in a terminal-friendly format. Use when the user runs /flow-status, asks for the sprint board, wants to see what's in-progress, or wants a count of items by status.
---

# /flow-status

Read-only. Displays the current sprint's items grouped by status with sizes, blocked flags, and dependencies surfaced.

## Inputs

- `/flow-status` — show the current sprint
- `/flow-status 2026-W19` — show a specific sprint by ID (including archived)
- `/flow-status --all` — list all sprints with item counts (biweekly only — not useful for continuous cadence)

## Procedure

1. **Resolve the sprint file**:
   - No arg → use the current sprint per `flow.config.yaml > sprint.cadence`. Biweekly = current ISO week (`YYYY-Www`). Continuous = `current`.
   - Explicit arg → look in `.zoflow/sprints/<ARG>.md` first, then `.zoflow/archive/<ARG>.md`. If both miss, tell the user.
   - `--all` → glob `.zoflow/sprints/*.md` and `.zoflow/archive/*.md`, summarize each with item counts by status.

2. **Read the sprint file** plus the items it references. For each item file, read the frontmatter only (id, title, status, size, blocked, blocked_reason, depends_on, parent_ticket).

3. **Render**. Use this format:

   ```
   Sprint <ID>  (cadence: biweekly | continuous, status: active | closed)
   Opened: <date>   Closes: <date or n/a>

   ── In progress (1) ──
     ZOF-0042  M   Add login flow
                   ⚠ blocked: <reason>             ← if blocked: true

   ── In review (0) ──
     (none)

   ── Testing (0) ──
     (none)

   ── Ready (3) ──   ← top-down = backlog priority
     1. ZOF-0043  S   Add logout endpoint
     2. ZOF-0044  L   Add password reset
                      ⛔ depends on ZOF-0040 (status: in-progress)   ← if hard dep unmet
     3. ZOF-0045  XS  Add /me endpoint

   ── Draft (2) ──   (not auto-picked by /flow-start)
     - ZOF-0046  ?    Refactor session middleware
     - ZOF-0047  ?    Add metrics

   ── Done (1) ──
     ✓ ZOF-0041  S   Wire up CSRF tokens

   Totals: 1 in-progress, 0 in-review, 0 testing, 3 ready, 2 draft, 1 done
   ```

4. **Group fan-outs**. If multiple items share a `parent_ticket`, after the per-status sections add a "Fan-outs" section listing the parent ticket and its children (showing each child's current status). This helps when looking at maintenance work.

5. **Eligibility hint** (only if Ready section is non-empty). Below the Ready listing, surface the first eligible item — the one `/flow-start` (no args) would pick — by checking `blocked` and `depends_on`. Useful for a quick "what would happen if I just hit /flow-start" view.

   Example:
   ```
   Next pickup: ZOF-0043  (first ready, not blocked, no unmet deps)
   ```

   If nothing is eligible:
   ```
   Next pickup: none — all ready items are blocked or have unmet dependencies.
   ```

## Notes for the model

- This is purely informational — never modify item or sprint files in /flow-status.
- Keep the output scannable. Truncate long titles to ~60 chars.
- If item file referenced by sprint doesn't exist (deleted), surface as `?? <ID> — (item file missing)` and continue.
- Sizes display as `XS`/`S`/`M`/`L`/`XL`; if unset, show `?`.

## When NOT to use this skill

- The user wants to *change* the sprint (status update, reorder, close) — those are different commands (`/flow-rollover` for closing; status changes happen through `/flow-start`'s wrap-up).
- The user wants the spec details for an item — point them at `.zoflow/specs/<ITEM>-spec.md`.
