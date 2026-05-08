# ZoFlow — Start Here

ZoFlow is a workflow system for AI-assisted software development. It turns product specs into trackable items, items into detailed implementation specs with effort estimates, and gives you a structured loop for branch → implement → review → test → commit.

This guide lists every available command. Read top-to-bottom on your first project; come back as a reference any time.

## How it works at a glance

```
PRD / spec / ticket
       │
       ▼
   /flow-init  or  /flow-task  or  /flow-add
       │  (each ingestion command creates BOTH the backlog item(s)
       │   AND, immediately after backlog creation, the detailed spec(s)
       │   — size + token estimate + per-spec DoD. No separate /flow-spec.)
       ▼
   Item + Spec (in .zoflow/items/ and .zoflow/specs/, tracked on sprint board)
       │
       ▼
   /flow-start  →  pre-flight assessment, then branch + status: in-progress
       │
       ▼
   ── implementation in main session ──
       │
       ▼
   Auto wrap-up (no separate command):
     • DoD walk + tests (main session)
     • AI review by sub-agent (fresh context, independent verdict)
     • You see all verdicts, approve commit
     • Item marked done, sprint updated
     • Post-flight assessment → continue or handoff
```

All state lives in `.zoflow/` in your repo. All behavior is configured in `.zoflow/flow.config.yaml`. Auto-triggered behaviors (pre-flight, wrap-up, post-flight) are driven by `CLAUDE.md` at the project root.

### The sprint file IS the state machine

The sprint dashboard at `.zoflow/sprints/<SPRINT_ID>.md` isn't just a visual board — it's the **resume mechanism**. Any new Claude session can pick up exactly where work was left off, because the sprint file declares:

- What's `in-progress` right now (resume that)
- What's `ready` next, in **top-down order within the Ready section** (start that, if nothing is in-progress)

This is why handoff between sessions is easy: when you switch to a fresh session, you just run `/flow-start` (no arguments). The new session reads the sprint file and resolves the right item itself.

---

## Commands

### `/flow-init` — bootstrap a project, ingest a PRD or backlog

**The first command you run in any new project.** Creates the `.zoflow/` directory, `flow.config.yaml`, templates, and (if pointed at a source document) generates items + a sprint from a PRD, MVP doc, product description, or existing backlog.

**Usage:**
- `/flow-init` — bare bootstrap, no ingestion
- `/flow-init path/to/PRD.md` — bootstrap + ingest
- `/flow-init` then paste content inline — same as above with pasted text
- `/flow-init --import path/to/existing-backlog.md` — normalize an existing backlog into ZoFlow's schema (always interactive — walks every entry)

**What it does:**
1. Creates `.zoflow/` with subdirs (`sprints/`, `items/`, `specs/`, `sessions/`, `archive/`, `templates/`).
2. Asks you for `project.name` and `id_prefix` (e.g. `MyApp`, `MYA`).
3. Writes `.gitignore` entries for ephemeral ZoFlow state.
4. Writes a copy of this `ZOFLOW-STARTHERE.md` into the project root.
5. Installs the ZoFlow block into `CLAUDE.md` at the project root (auto-trigger instructions for pre-flight + wrap-up).
6. If a source was given:
   a. Parses it into candidate items, shows the proposed list, waits for your approval (interactive — per item).
   b. Writes the approved item files. **The backlog now exists.**
   c. **Immediately generates a detailed spec for each newly written item** — goal, approach, file list, test plan, T-shirt size (XS/S/M/L/XL), token estimate, per-spec DoD. Specs go into `.zoflow/specs/`.
   d. Updates the sprint dashboard with the items.

---

### `/flow-add` — add a single item manually
Append one item to the active sprint, then **immediately generate its detailed spec** (same auto step as `/flow-init`'s ingestion). Use when you have one specific thing to track and don't need fan-out logic.

**Usage:** `/flow-add` then describe the item, or `/flow-add "Add password reset endpoint"`.

**Sequence:** propose the item → you approve → write the item file → auto-generate the spec → update sprint dashboard.

---

### `/flow-task` — single ticket → 1..N items + specs
The maintenance lane. Give it a ticket-style description; it analyzes scope and either creates a single item, or fans out into multiple items sharing a `parent_ticket:` link. Auto-decides when the split is clear, asks you when scope is ambiguous.

**Specs are generated automatically right after the backlog items are written.** No separate command.

**Usage:** `/flow-task "Fix auth flakiness reported by QA — token refresh races, no retry, telemetry missing"`.

**Sequence:** analyze scope → propose item(s) → you approve → write items → auto-generate spec(s) → update sprint dashboard.

---

### `/flow-start` — begin work on a spec (and run the whole thing)
This is the only command you need during the implementation phase. It does three things across the lifetime of one item.

**Item resolution (when invoked without an argument):**
- `/flow-start` (no args) reads the current sprint file:
  - If any item has `status: in-progress` → resume it.
  - Else the first item with `status: ready` (top of the Ready section in the sprint dashboard) → start it.
  - Else tells you nothing is ready.
- `/flow-start ZOF-0042` overrides the resolution and starts the named item directly.

This is what makes session handoff seamless: in a fresh session, `/flow-start` alone is enough to pick up exactly where you left off.

**1. Pre-flight assessment (runs first):**
- Reads the target spec's `token_estimate`
- Self-assesses session saturation (files read, conversation length, topics spanned)
- Verdict: `continue` / `consider handoff` / `recommend handoff`
- If recommending handoff, writes a cover prompt to `.zoflow/sessions/<ID>-handoff.md` and exits **before** loading the spec — you switch to a fresh session, paste the cover prompt, and re-run `/flow-start` there.

**2. Setup:**
- Creates a git branch (default pattern: `flow/{id}-{slug}`)
- Flips item status to `in-progress`
- Refuses to start if the item has unmet `depends_on:` blockers
- Loads the spec into context

**3. Auto wrap-up (when implementation is complete):**
Triggered automatically (per `CLAUDE.md`) when Claude judges implementation done. Claude announces "Starting wrap-up" first, then:
- Walks the spec's per-spec Definition of Done checklist (main session)
- Runs backend tests + Playwright UI flows (headed, high slow-mo) if applicable (main session, so you see the output)
- Spawns a sub-agent (`Explore` type, fresh context) for independent AI review of the diff vs. the spec — returns verdict: `approved` / `concerns` / `rejected`
- Shows you DoD verdict + test results + reviewer verdict
- Asks: **"Commit and mark done?"** — the only human gate
- On approval: commits per `flow.config.yaml > git`, marks item `done`, updates sprint
- Runs post-flight assessment for the next likely task

**Usage:** `/flow-start` (resolves automatically) or `/flow-start ZOF-0042` (explicit). No `/flow-finish`, no separate `/flow-handoff`.

---

### `/flow-reopen` — rework a done item
`done` is permanent in ZoFlow. If a done item needs rework (bug found in prod, late review feedback), this creates a **new item** with `revises: ZOF-0042` linking back. The audit trail is preserved.

**Usage:** `/flow-reopen ZOF-0042 "Login still fails on Safari"`.

---

### `/flow-status` — print the sprint dashboard
Renders the current sprint's items grouped by status (in-progress, in-review, testing, ready, draft, done) with their sizes and any `blocked: true` flags. Read-only — same as `cat`-ing the sprint file but formatted for the terminal.

**Usage:** `/flow-status`.

---

### `/flow-rollover` — close current sprint, open next
For biweekly cadence. Archives the current sprint to `.zoflow/archive/`, opens a new sprint file, and carries forward unfinished items. Manual — never auto-rolls.

**Usage:** `/flow-rollover`.

---

## Configuration cheatsheet

All toggles live in `.zoflow/flow.config.yaml`. Key switches:

| Switch | What it controls |
|---|---|
| `tracker.external.enabled` | Sync items/status to Jira / Linear / ClickUp via MCP. Off by default; works fully local. |
| `git.ask_before_commit` | Whether the wrap-up asks before committing. Default true — keep it that way unless you really want auto-commits. |
| `git.open_pr` | Whether to open a PR after commit. Default false. |
| `review.mode` / `review.subagent_type` | Review uses a sub-agent (`Explore` by default) for independent context. |
| `wrap_up.announce_before` | Claude says "Starting wrap-up" before spawning the review sub-agent. |
| `context.warn_on_pre_flight` / `warn_on_wrap_up` | Toggle the auto context-health assessments on /flow-start and post-wrap-up. |
| `sprint.cadence` | `biweekly` or `continuous`. Affects sprint file naming and rollover behavior. |
| `lifecycle.states` | The 6-state lifecycle. Customize at your own risk — skills assume the default set. |
| `testing.ui` | Playwright config for UI test runs (headed, slow-mo). |
| `dependencies.enforcement` | `hard` (default) — `/flow-start` refuses if blockers aren't done. |

## Conventions

- **Item IDs**: `{prefix}-{4-digit}` when local (e.g. `ZOF-0042`). External tracker IDs when sync is enabled.
- **Sprint IDs**: `YYYY-Www` for biweekly (e.g. `2026-W19`), or `current` for continuous cadence.
- **Branch names**: `flow/{id}-{slug}` by default — controlled via `git.branch_pattern`.
- **`blocked`** is an orthogonal flag, not a state — items can be `in-progress + blocked: true`.
- **`done` is permanent** — rework spawns a new item via `/flow-reopen`, never re-opens the original.

## Troubleshooting

- **Skill not recognized when typing `/flow-init`** — restart your Claude Code session so newly added skills are loaded.
- **Wrong project root detected** — ZoFlow looks for `.zoflow/` in the current working directory. Make sure you're in the project root, not a subdirectory.
- **Want to ingest a doc that isn't quite a PRD** — `/flow-init` adapts to whatever you give it (markdown, plain text, bullet lists). When in doubt, paste it inline and let the skill propose items.
