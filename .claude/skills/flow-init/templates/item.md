---
id: "{ID}"                     # e.g. ZOF-0042 (local) or LIN-123 (external tracker)
title: "{TITLE}"
type: feature                  # feature | bug | chore | refactor | spike
status: draft                  # draft | ready | in-progress | in-review | testing | done
blocked: false                 # orthogonal flag — set true with reason if work is stuck
blocked_reason: ""
sprint: "{SPRINT_ID}"          # e.g. 2026-W19 or current
spec: ""                       # ID of detailed spec, set on /flow-spec
size: ""                       # XS | S | M | L | XL — set on /flow-spec
parent_ticket: ""              # set if this item came from a /flow-task fan-out
revises: ""                    # set if this item is rework of a done item (audit trail)
depends_on: []                 # list of item IDs that must be done before this one starts
assignee: ""                   # forward-compat for multi-dev
external_id: ""                # tracker ID when external sync is enabled
created: "{DATE}"
updated: "{DATE}"
---

# {TITLE}

## Description

{DESCRIPTION}

## Acceptance criteria

- [ ] {CRITERION_1}

## Notes

{NOTES}
