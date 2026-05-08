---
name: flow-start
description: Begin work on a ZoFlow item. Resolves which item (explicit ID or auto from sprint), checks eligibility (blocked / dependencies), runs context-health pre-flight, creates the git branch, marks the item in-progress, and loads the spec into context. The auto wrap-up that follows implementation (DoD walk, tests, sub-agent review, gated commit, post-flight assessment) is driven by CLAUDE.md, not this skill. Use when the user runs /flow-start, asks to start a task, asks to resume work, or asks to pick up where they left off.
---

# /flow-start

Single entry point for the implementation phase. The skill itself runs steps 1–6 below; steps 7–8 happen during the conversation and inside CLAUDE.md's auto-trigger.

## Inputs

- `/flow-start` — auto-resolve from sprint (resume in-progress, else first eligible ready)
- `/flow-start ZOF-0042` — explicit item ID
- `/flow-start --force` — bypass the pre-flight handoff recommendation (still does eligibility check; useful when the user knows the session is fine)

## Pre-checks

1. **Verify ZoFlow setup**. `.zoflow/flow.config.yaml` must exist; if not, point the user to `/flow-init`.
2. **Read the config**: `sprint.cadence`, `git.*`, `dependencies.enforcement`, `context.*`, `wrap_up.*`, `review.*`.

## Step 1 — Item resolution

Detailed in [`CLAUDE.md`](../../../CLAUDE.md). Recap:

- **`/flow-start <ID>`** → use the named item. Read `.zoflow/items/<ID>.md`. Error if missing.
- **`/flow-start` (no arg)** → resolve from the current sprint:
  - Resolve the sprint file (biweekly = current ISO week, continuous = `current`). If no sprint file exists, tell user "no active sprint — add items via /flow-init, /flow-add, or /flow-task first" and stop.
  - Read item references in the sprint. If any item has `status: in-progress`, that's the resumed item.
  - Else the **first item in the Ready section (top-down order)** is the candidate to start.
  - If Ready is empty, tell user "no items are ready in the current sprint" and stop.

## Step 2 — Eligibility check

Detailed in [`CLAUDE.md`](../../../CLAUDE.md). Recap:

- **Resume path (in-progress item)**:
  - If `blocked: true`, surface the reason and ask whether to resume or pick a different item.
  - Otherwise proceed.

- **Start-next path (no-arg, scanning Ready)**:
  - Skip items where `blocked: true`. Try the next.
  - Skip items where any `depends_on:` blocker isn't `done` (when `dependencies.enforcement: hard`). Try the next.
  - First item passing both is the resolved item. If nothing in Ready passes, stop and tell user "no eligible items".

- **Explicit-arg path**:
  - If `blocked: true`, refuse with the reason and stop.
  - If `dependencies.enforcement: hard` and any blocker isn't `done`, refuse with the list of unmet blockers and stop.

## Step 3 — Pre-flight assessment

Detailed in [`CLAUDE.md`](../../../CLAUDE.md). Recap:

1. Read the resolved item's spec at `.zoflow/specs/<ID>-spec.md`. Note `token_estimate`.
2. Self-assess current session: distinct files read this session, conversation length, topic spread, whether the next task introduces lots of new context.
3. Verdict — pick one:
   - **`continue`** — proceed to Step 4.
   - **`consider handoff`** — surface the borderline case to the user. Ask: "Recommend a fresh session for this. Continue here, or hand off?". Honor the answer.
   - **`recommend handoff`** — write a cover prompt to `.zoflow/sessions/<ID>-handoff.md` and **stop here**. Don't create the branch, don't load the spec. Tell user to start a fresh session and run `/flow-start` (no args). The cover prompt content:

     ```markdown
     # Handoff: <ID>

     Resume <ID> in a fresh Claude Code session.

     ## How to resume

     1. Open a fresh Claude Code session in this project (`<CWD>`).
     2. Run: `/flow-start`
        The sprint file will resolve <ID> automatically.

     ## Where things stand

     <one paragraph: what was in progress before this handoff was triggered, key decisions made, anything not yet captured in the spec>
     ```

Skip the assessment if `context.warn_on_pre_flight: false`. Bypass the handoff recommendation (still report verdict) if `--force` was passed.

## Step 4 — Create the branch

Only if the resolved item is **not** already in-progress (resume path skips branch creation since the branch already exists).

1. Read `git.branch_pattern` (default `flow/{id}-{slug}`).
2. Compute the branch name: lowercase the item ID, slugify the title (kebab-case, ASCII only, max 50 chars).
3. Run `git checkout -b <BRANCH>`.
   - If the branch already exists locally, switch to it: `git checkout <BRANCH>`.
   - If git isn't initialized, ask the user "no git repo here — initialize one?". On yes, `git init` then proceed.
4. Capture the current `git rev-parse HEAD` as the branch base for later diff (used during wrap-up's sub-agent review).

For the resume path: `git checkout <EXISTING_BRANCH>` and verify the working tree matches the spec's branch. If not, surface the mismatch to the user.

## Step 5 — Mark the item in-progress

Update `.zoflow/items/<ID>.md`:
- `status: in-progress`
- `updated: <today>`

Update the sprint dashboard:
- Move the item's row from its current section (e.g. Ready) to the **In Progress** section of `.zoflow/sprints/<SPRINT_ID>.md`.
- Preserve the rest of the dashboard (other sections, fan-out groupings, notes).

If `tracker.external.enabled: true` and `status_changed` is in `sync_events`, push the status update to the configured provider. If MCP unavailable, write a `.pending-sync` marker and continue.

## Step 6 — Load the spec into context

Read `.zoflow/specs/<ID>-spec.md` fully (frontmatter + body). State to the user: a one-line announcement of which item was resolved + the spec's goal + size estimate, e.g.:

```
Starting ZOF-0042 — Add login flow (size: M, est: ~25k tokens).
Branch: flow/zof-0042-add-login-flow
Spec: .zoflow/specs/ZOF-0042-spec.md
```

If the resolved item came from the no-arg resolution path, mention which path triggered the resolution (resume vs. start-next):
- `Resumed in-progress item ZOF-0042.` (resume path)
- `No in-progress item; picked up first eligible ready item ZOF-0042.` (start-next path)

## Step 7 — Implementation (conversational, not a skill step)

After Step 6, this skill's work is done. The user (and you) now implement the spec turn by turn. Implementation isn't governed by this skill — you work normally with Edit, Write, Bash, etc.

The wrap-up trigger is in [`CLAUDE.md`](../../../CLAUDE.md) under "Auto wrap-up — runs when implementation of a `/flow-start` spec is complete". When you judge implementation done, that block fires automatically.

## Step 8 — Auto wrap-up (driven by CLAUDE.md)

Detailed in [`CLAUDE.md`](../../../CLAUDE.md). Summary, for cross-reference:

1. Announce "Starting wrap-up for `<ID>`: ...".
2. Walk per-spec DoD; mark each `[x]` or `[ ]` with reason.
3. Run tests per `flow.config.yaml > testing` (backend command + Playwright UI flows headed/slow-mo if applicable).
4. Spawn an `Explore` sub-agent for an independent AI review of the diff vs. the spec. Verdict: `approved` / `concerns` / `rejected`.
5. Show DoD + test results + reviewer verdict to the user.
6. Ask the human gate: "Commit and mark `<ID>` done?".
7. On approval: commit per `git.*` config, open PR if `git.open_pr: true`, set item `status: done`, move to sprint Done section.
8. Run post-flight assessment for the next likely task; suggest handoff if recommended.

This is the only place an item transitions from `in-progress` → `done` automatically.

## Notes for the model

- **`--force` only bypasses the handoff recommendation**, never the eligibility check. A blocked item or unmet dependency always halts `/flow-start`.
- **One in-progress item at a time** in solo mode. If somehow two items have `status: in-progress` (e.g. user manually edited), surface the inconsistency on resume and ask which to continue.
- **Branch existence vs. status mismatch**: if an item is `in-progress` but no branch exists for it, recreate the branch (Step 4) before resuming. If a branch exists for an item that's `done`, leave it alone — it's history.
- **Don't run wrap-up from inside this skill.** The skill ends at Step 6; wrap-up fires from CLAUDE.md based on the model's judgment that implementation is complete. Mixing the two leads to wrap-up firing inside `/flow-start` invocation when nothing was actually implemented.
- **External tracker sync**: if a status change happens but the MCP provider isn't available, write a `.pending-sync` marker and continue. Don't block local progress on remote sync.

## When NOT to use this skill

- The sprint has no items — use `/flow-init`, `/flow-add`, or `/flow-task` to create them first.
- The user wants to view the dashboard without starting work — use `/flow-status`.
- The user wants to rework a done item — use `/flow-reopen` (creates a new item) and then `/flow-start` against the new item.
- The user wants to close a sprint and open a new one — use `/flow-rollover`.
