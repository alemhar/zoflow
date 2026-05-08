---
id: "{ID}-spec"                # spec ID always derives from the item ID
item: "{ID}"                   # back-reference to the parent item
size: ""                       # XS | S | M | L | XL
token_estimate: 0              # rough total tokens to complete (used by handoff heuristic)
surfaces: []                   # which subsystems/files the work touches (frontend, api, db, etc.)
risk: low                      # low | medium | high — informs review intensity
created: "{DATE}"
updated: "{DATE}"
---

# Spec: {TITLE}

> Item: [{ID}](../items/{ID}.md)

## Goal

{GOAL — one paragraph, why this work matters}

## Approach

{APPROACH — high-level plan, key decisions, tradeoffs}

## Implementation steps

1. {STEP_1}
2. {STEP_2}

## Files expected to change

- `path/to/file.ext` — {what changes}

## Definition of Done (per-spec checklist)

- [ ] Implementation matches the approach above
- [ ] Tests added/updated covering acceptance criteria
- [ ] Backend test suite passes (if configured)
- [ ] UI flows verified via Playwright (headed, high slow-mo) — if UI work
- [ ] AI review (fresh session) — verdict captured below
- [ ] Human sign-off

## Test plan

{TEST_PLAN — what to run, what to look for. Specify UI flows for Playwright if applicable.}

## AI review verdict

> Filled in by the fresh-session reviewer on /flow-finish prepare-review.

## Notes

{NOTES — open questions, links, references}
