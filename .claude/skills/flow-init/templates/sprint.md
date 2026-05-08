---
id: "{SPRINT_ID}"              # e.g. 2026-W19 (biweekly) or current (continuous)
cadence: biweekly              # biweekly | continuous
status: active                 # active | closed
opened: "{DATE}"
closes: "{DATE_OR_EMPTY}"      # empty when cadence is continuous
---

# Sprint {SPRINT_ID}

> This sprint file is the **state machine** for ZoFlow. `/flow-start` (no args) resolves the next item to work on by reading this file:
> 1. If any item is in **In progress**, resume it.
> 2. Else the **first item in Ready** (top-down) is the next to start.
>
> **Order within the Ready section IS the backlog order.** Reorder lines to change priority. Do not rely on item ID order — rely on position in this file.

## Items by status

### In progress

<!-- items with status: in-progress. Only one expected at a time in solo mode. -->

### In review

<!-- items with status: in-review -->

### Testing

<!-- items with status: testing -->

### Ready

<!-- items with status: ready. TOP-DOWN ORDER = backlog priority. /flow-start picks the first one. -->

### Draft

<!-- items with status: draft. Not picked up by /flow-start automatically. -->

### Done

<!-- items with status: done -->

## Grouped fan-outs (from /flow-task)

<!-- Items sharing a parent_ticket are listed under their parent here. -->

## Notes

<!-- decisions made during the sprint, links to retros, etc. -->
