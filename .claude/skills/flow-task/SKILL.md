---
name: flow-task
description: Convert a single ticket-style description into 1..N ZoFlow items + auto-generated specs. Auto-fans out into multiple items when scope clearly spans several deliverables; asks the user when scope is ambiguous. Use when the user runs /flow-task, has a support ticket / QA report / customer ask that may decompose, or is in maintenance mode and wants quick triage. For single, narrow items use /flow-add; for full PRDs use /flow-init.
---

# /flow-task

The maintenance lane. Takes a ticket-style description, decides whether it's one item or many, gets user buy-in on the split, then writes items + auto-generates specs.

## Inputs

- `/flow-task` — interactive; ask the user to describe the ticket
- `/flow-task "Fix auth flakiness — token refresh races, no retry, telemetry missing"` — inline description
- `/flow-task` followed by pasted detail (e.g. a Slack quote, Jira ticket body, customer email)

## Pre-checks

1. **Verify ZoFlow is set up**. `.zoflow/flow.config.yaml` must exist; if not, point the user to `/flow-init`.
2. **Read the config** for `project.id_prefix`, `sprint.cadence`, and `tracker.external.*`.

## Procedure

### Step 1 — Analyze scope

Read the ticket description and decide: is this **one deliverable** or does it **fan out** into multiple?

**Single-deliverable indicators** (clear, narrow scope):
- One verb + one object: "Add password reset"
- One bug, one location: "Fix typo in welcome email"
- Estimated size XS–S

**Fan-out indicators** (multiple deliverables):
- Multiple distinct verbs ("token races, no retry, telemetry missing" — three separate problems)
- Touches multiple subsystems (frontend AND backend AND infra)
- Mixes feature + refactor + observability
- Estimated total size > L

**Ambiguous indicators** (ask the user):
- Could go either way ("Improve onboarding flow" — one polish item or three discrete fixes?)
- Description is vague on whether items are independent

### Step 2 — Decide branching: auto-decide vs. ask

- **Clear single-deliverable** → propose 1 item (skip to Step 3 with N=1).
- **Clear fan-out** → propose N items (skip to Step 3 with proposed N).
- **Ambiguous** → ask the user explicitly:
  ```
  This could go several ways. Which do you prefer?

    [1] One item:
        "Improve onboarding flow" — single deliverable, treated as one spec.

    [2] Fan out into 3 items:
        - Add progress indicator on signup form
        - Pre-fill email from referral link
        - Send welcome email immediately (was: 24h delay)

  Pick 1 or 2, or describe a different split.
  ```
  Wait for the answer. Be honest about your confidence in the split — say "I'm not sure" if you're not.

### Step 3 — Propose items to the user

Show the proposed item(s) with all details before writing anything:

**Single-item case:**
```
I'll add 1 item:

  ZOF-0058  bug   Fix typo in welcome email
            size: XS
            Description: Email currently says "Welcom" instead of "Welcome".
            ACs: Email body matches expected copy; verified in test inbox.

Approve, edit, or cancel?
```

**Fan-out case:**
```
I'll add 3 items as a fan-out from this ticket:

  Parent ticket: ZOF-T-0014  "Auth flakiness reports from QA"

  ZOF-0058  bug      Fix race on token refresh                size: S
            ACs: concurrent refresh requests don't double-spend tokens

  ZOF-0059  chore    Add retry with jitter to /auth/refresh   size: S
            ACs: 3-attempt retry with exponential backoff + jitter

  ZOF-0060  feature  Surface auth-fail telemetry to Grafana   size: M
            ACs: dashboard shows refresh failures by reason and IP

  Order in Ready section (top = first to be picked up):
    1. ZOF-0058   ← first (the race underlies the others)
    2. ZOF-0059
    3. ZOF-0060

Approve, edit (e.g. "drop #3", "swap order of 2 and 1"), or cancel?
```

Wait for the user's answer. Honor edits.

### Step 4 — Generate parent ticket ID (fan-out only)

When fanning out, the items share a `parent_ticket: <TICKET_ID>` for grouping in the sprint dashboard.

- **Local mode**: generate a ticket-style ID like `<PREFIX>-T-<NNNN>`, with `T-` distinguishing tickets from regular items. Find max existing in `.zoflow/items/` (look for `parent_ticket:` references), increment.
- **External tracker mode**: if `tracker.external.enabled: true` and the ticket originated from the tracker (e.g. a Linear issue), use the tracker's ticket ID directly as `parent_ticket:`.

### Step 5 — Generate item IDs

For each item, compute the next sequential ID using the same logic as `/flow-add` and `/flow-init` (max + 1, zero-padded to 4 digits). If `tracker.external.enabled: true`, ask the user to push to the tracker first and use those IDs.

### Step 6 — Write item files

For each approved item:
- Create `.zoflow/items/<ID>.md` from `.zoflow/templates/item.md`.
- Fill frontmatter: `id`, `title`, `type`, `status: ready` (default), `sprint: <CURRENT>`, `parent_ticket: <TICKET_ID>` (if fan-out), `created`, `updated`.
- Body: description, acceptance criteria, any user-supplied notes.

### Step 7 — Auto-generate specs

For each item just written, generate a detailed spec — same procedure as `/flow-init`'s post-ingestion step / `/flow-add` step 6:
- Read `.zoflow/templates/spec.md`.
- Generate goal, approach, implementation steps, files expected to change, per-spec DoD checklist (start from template default + AC-derived items), test plan (Playwright flows for UI work).
- Frontmatter: `size` (XS/S/M/L/XL), `token_estimate`, `surfaces`, `risk`.
- Write to `.zoflow/specs/<ID>-spec.md`.
- Update each item file's `spec:` and `size:` fields.

For fan-outs of more than 5 items, ask before bulk-generating: "5+ specs to generate — proceed, or generate just the first one and the rest on-demand later?". Default to "all" if no answer.

### Step 8 — Update sprint dashboard

- **Resolve current sprint** (biweekly = current ISO week, continuous = `current`); create from template if missing.
- **Insert items** in the Ready section in the order the user approved (preserves the priority decision from Step 3).
- **Fan-out section**: if items share a `parent_ticket`, also list them under the "Grouped fan-outs" section of the sprint file with the parent ticket ID as the header.

### Step 9 — Confirm

```
1 ticket → 3 items, 3 specs.
Parent ticket: ZOF-T-0014
Items in sprint 2026-W19 (Ready section, in order):
  1. ZOF-0058 (S)  Fix race on token refresh
  2. ZOF-0059 (S)  Add retry with jitter to /auth/refresh
  3. ZOF-0060 (M)  Surface auth-fail telemetry to Grafana

Run /flow-start to begin with ZOF-0058.
```

## Notes for the model

- **Be honest about your fan-out confidence.** If you're not sure whether to fan out, ASK. Quietly auto-deciding wrong is worse than the small cost of a confirmation turn.
- **Order matters in the Ready section.** When fanning out, propose an order that respects implicit dependencies (e.g. the underlying bug fix before observability around it). Surface the rationale to the user.
- **Implicit dependencies**: if one fan-out item logically blocks another, populate `depends_on:` accordingly. `/flow-start`'s eligibility check will then enforce ordering.
- **Don't over-fan-out.** If the ticket really is one thing, propose one item — don't pad to make it look thorough.
- **External tracker sync**: if enabled, push items per `tracker.external.sync_events`. The parent ticket ID may already exist in the external tracker; if so, link to it rather than creating a duplicate.

## When NOT to use this skill

- The user has a single, narrow item — `/flow-add` is simpler.
- The user is feeding a full PRD or MVP doc — use `/flow-init` (its ingestion handles many items).
- The user wants to rework a done item — use `/flow-reopen`.
