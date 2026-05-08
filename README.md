# ZoFlow

> AI-assisted software development workflow for Claude Code.
> PRD → backlog → specs → implementation → review → commit, with context-aware session handoff.

ZoFlow turns scattered AI-assisted dev work into a structured loop. Feed it a PRD, ticket, or maintenance task; it produces tracked items with effort estimates and per-spec definitions of done. Each work cycle is a single command (`/flow-start`) that handles the whole lifecycle — branch, implement, test, independent AI review, gated commit, and a context-health check before the next task. When a session gets heavy, ZoFlow recommends handing off to a fresh one without losing your place.

The system is **file-based and runs entirely on Claude Code skills + a project-level `CLAUDE.md`**. No daemons, no background services, no MCP required (MCP is optional, for external trackers like Jira/Linear/ClickUp).

---

## How it works

```
                ┌──────────────────────────────────┐
                │   PRD / spec / ticket / paste    │
                └─────────────────┬────────────────┘
                                  │
                  ┌───────────────┼───────────────┐
                  ▼               ▼               ▼
              /flow-init      /flow-task      /flow-add
            (PRD ingestion)  (ticket fanout)  (one item)
                  │               │               │
                  └───────────────┼───────────────┘
                                  ▼
                Items + Specs (auto-generated)
                Sprint dashboard updated
                                  │
                                  ▼
                         /flow-start  ◄─── this is your loop
                                  │
                ┌─────────────────┴─────────────────┐
                │   1. Item resolution               │
                │      (in-progress → resume,         │
                │       else first eligible ready)    │
                │   2. Eligibility check              │
                │      (blocked / depends_on)         │
                │   3. Pre-flight context check       │
                │      (recommend handoff if loaded)  │
                │   4. Branch + status: in-progress   │
                │   5. Load spec, implement           │
                │   6. Auto wrap-up                   │
                │      • DoD walk + tests             │
                │      • Sub-agent AI review          │
                │      • Human gate → commit          │
                │      • Status: done                 │
                │   7. Post-flight context check      │
                └─────────────────────────────────────┘
                                  │
                                  ▼
                         Loop or hand off
```

The **sprint dashboard** is the state machine — any new Claude session can pick up exactly where the previous one left off, because the dashboard declares what's in progress and what's ready next.

---

## Quick start

### Install in a project

```powershell
# 1. Copy the skills folder into your project
Copy-Item -Path "<zoflow-source>/.claude/skills" -Destination "<your-project>/.claude/" -Recurse

# 2. Restart Claude Code in your project (skills load at session start)

# 3. Bootstrap
#    - bare:        /flow-init
#    - with PRD:    /flow-init path/to/PRD.md
#    - paste mode:  /flow-init  (then paste the doc inline)
#    - import:      /flow-init --import path/to/existing-backlog.md
```

After `/flow-init`, your project has:

- `.zoflow/` — state directory (config, templates, sprints, items, specs, sessions)
- `CLAUDE.md` — auto-trigger instructions (merged into any existing `CLAUDE.md`)
- `ZOFLOW-STARTHERE.md` — user-facing command manual
- `.gitignore` — ZoFlow ephemeral entries appended

### Daily loop

```
/flow-start          # auto-resumes in-progress, or starts the first eligible ready item
                     # … you implement turn by turn …
                     # auto wrap-up triggers when implementation is complete
                     # → DoD walk → tests → sub-agent review → "Commit and mark done?"
                     # → on yes: commit, mark done, post-flight check

/flow-status         # see the dashboard at any time
/flow-add "..."      # add a single item later
/flow-task "..."     # decompose a ticket into 1..N items
/flow-reopen ZOF-42  # rework a done item (preserves audit trail)
/flow-rollover       # close current sprint, open next (biweekly only)
```

When a session feels heavy (many files read, long conversation), ZoFlow's pre-flight check will recommend handoff — it writes a cover prompt to `.zoflow/sessions/`, you open a fresh session, run `/flow-start`, and the sprint file resolves where to pick up.

---

## The seven skills

| Skill | Purpose |
|---|---|
| `/flow-init` | Bootstrap a project + ingest PRD/MVP/backlog. Auto-generates items + detailed specs. |
| `/flow-add` | Add a single item manually. Auto-generates the spec right after the item is written. |
| `/flow-task` | Single ticket → 1..N items + specs. Auto fan-out when scope is clear; asks when ambiguous. |
| `/flow-start` | The implementation loop. Resolution → eligibility → pre-flight → branch → implement → auto wrap-up → post-flight. |
| `/flow-reopen` | Rework a `done` item by spawning a new item with `revises:` link. Original stays done — audit trail preserved. |
| `/flow-status` | Read-only sprint dashboard. Surfaces the next eligible pickup, blocked items, dependency blockers. |
| `/flow-rollover` | Close current sprint, archive, open next, carry forward unfinished items. Biweekly cadence only. |

Each skill lives in `.claude/skills/<name>/SKILL.md` as a self-contained markdown file. The `flow-init` skill additionally bundles templates in `.claude/skills/flow-init/templates/` that get copied into each project on first run.

---

## State directory layout

```
.zoflow/
├── flow.config.yaml          # all toggles (tracker, git, sprint cadence, lifecycle, testing)
├── templates/                # markdown templates the skills read at runtime
│   ├── item.md
│   ├── spec.md
│   └── sprint.md
├── sprints/
│   └── 2026-W19.md           # the dashboard / state machine
├── items/
│   └── ZOF-0042.md           # one file per backlog entry
├── specs/
│   └── ZOF-0042-spec.md      # detailed spec with size, token estimate, per-spec DoD
├── sessions/
│   └── ZOF-0042-handoff.md   # cover prompts written when pre-flight recommends handoff
└── archive/                  # closed sprints, superseded items
```

Item files have YAML frontmatter for status, size, dependencies, blocked flag, parent ticket links. Sprint files group items by status (in-progress, in-review, testing, ready, draft, done) — **top-down order in the Ready section IS the backlog priority**.

---

## Configuration reference

All behavior is driven by `.zoflow/flow.config.yaml`. Key toggles:

| Section | Toggle | Effect |
|---|---|---|
| `project` | `name`, `id_prefix` | Project identity. ID prefix used for local item IDs (e.g. `ZOF-0042`). |
| `tracker.external` | `enabled`, `provider`, `project_key` | Sync items to Jira / Linear / ClickUp via MCP. Off by default; works fully offline. |
| `git` | `branch_per_spec`, `branch_pattern` | Branch creation in `/flow-start`. Default pattern `flow/{id}-{slug}`. |
| `git` | `ask_before_commit`, `auto_commit`, `open_pr` | Wrap-up commit gate. Default asks before committing; never opens PR unless you opt in. |
| `context` | `self_assessment_cue_files`, `warn_on_pre_flight`, `warn_on_wrap_up` | Pre-flight / post-flight context-health checks. |
| `scoring` | `effort_scale`, `token_estimate` | T-shirt sizes (XS/S/M/L/XL) + token estimates on every spec. |
| `import` | `mode: interactive` | `/flow-init --import` walks every entry interactively. |
| `sprint` | `cadence: biweekly \| continuous` | Biweekly = ISO-week files (`YYYY-Www`). Continuous = single rolling `current.md`. |
| `sprint` | `rollover: manual` | Sprint never auto-rolls. Run `/flow-rollover` when ready. |
| `lifecycle` | `states`, `blocked_flag` | 6-state lifecycle. `blocked` is an orthogonal flag, not a state. |
| `review` | `mode: subagent`, `subagent_type: Explore` | AI review during wrap-up uses a sub-agent (fresh, isolated context). |
| `wrap_up` | `announce_before`, `human_signoff_required` | Wrap-up announces before spawning; always asks before committing. |
| `testing.ui` | `runner: playwright`, `headed: true`, `slow_mo_ms: 1000` | UI tests run via the Playwright skill, headed with slow-mo for visual verification. |
| `testing.backend` | `command` | Optional shell command for backend tests during wrap-up. |
| `dependencies` | `enforcement: hard` | `/flow-start` refuses to begin items whose `depends_on:` blockers aren't `done`. |

---

## Conventions

- **Item IDs**: `{prefix}-{4-digit}` when local (e.g. `ZOF-0042`). External tracker IDs (e.g. `LIN-123`) when sync is enabled.
- **Sprint IDs**: `YYYY-Www` for biweekly, `current` for continuous.
- **Parent ticket IDs** (for fan-outs): `{prefix}-T-{4-digit}` (the `T-` distinguishes ticket groupings from regular items).
- **Branch names**: `flow/{id-lowercased}-{title-slugified}` by default.
- **`blocked` is orthogonal**: an item can be `in-progress + blocked: true`. Pre-flight surfaces it on resume; the start-next path skips blocked items.
- **`done` is permanent**: rework spawns a new item via `/flow-reopen` with `revises: <original>`. Original is never re-opened.
- **Order in Ready section = backlog priority**: `/flow-start` (no args) picks the first eligible item top-down. Reorder lines in the sprint file to change priority.

---

## How auto-triggers work

Two behaviors fire automatically without an explicit command — both driven by instructions in the project's `CLAUDE.md` (which `/flow-init` installs):

### Pre-flight (at `/flow-start`)
Before creating the branch or loading the spec, the model:
1. Resolves the item (explicit ID, or in-progress → first-ready from the sprint file)
2. Checks eligibility (blocked flag, hard dependencies)
3. Self-assesses session saturation against the next spec's `token_estimate`
4. If recommending handoff, writes a cover prompt and stops before loading the spec

### Auto wrap-up (when implementation is complete)
The model judges "implementation done" based on the spec's "Files expected to change" + implementation steps. When that condition is met, **without being asked**:
1. Announces "Starting wrap-up for `<ID>`"
2. Walks the per-spec DoD checklist
3. Runs tests (backend command + Playwright UI flows if applicable)
4. Spawns an `Explore` sub-agent for an independent AI review of the diff vs. the spec
5. Shows DoD + test results + reviewer verdict to the user
6. Asks "Commit and mark `<ID>` done?" — the only human gate
7. On approval: commits per config, marks `done`, runs post-flight check

The sub-agent gives an independent verdict because it has fresh, isolated context — a session can't credibly review its own work.

---

## Customization

- **Per-project templates**: `.zoflow/templates/` (item, spec, sprint). Edit these to change item/spec/sprint structure for a specific project. Other ZoFlow skills read them at runtime.
- **Lifecycle**: `flow.config.yaml > lifecycle.states` defines the state set. The skills assume the default 6-state lifecycle; deviating may require skill edits.
- **Branch pattern**: `git.branch_pattern` accepts `{id}` and `{slug}` placeholders.
- **Test commands**: `testing.backend.command` for backend tests; UI tests delegate to the Playwright skill (must be installed separately if not bundled with Claude Code).

---

## Limitations / known gaps

These are accepted constraints, not bugs:

- **Context-health detection is self-assessment + spec `token_estimate`.** No hooks, no counters. The model can't see its own token count; it relies on introspection. Honest, but imperfect.
- **Single-developer assumption** in `/flow-start` (only one item in-progress at a time). The `assignee:` field exists for forward compatibility but isn't enforced.
- **No runtime test coverage of the skills themselves.** The skills are well-specified instructions but haven't been exercised end-to-end through a full PRD → done cycle. Expect rough edges on first use.
- **External tracker sync is design-only.** The skills include hooks for Jira / Linear / ClickUp via MCP, but no MCP integration is wired up. When `tracker.external.enabled: true`, sync events fall back to a `.pending-sync` marker.
- **ID generation isn't transactional.** Two simultaneous `/flow-add` calls in different sessions could pick the same ID. In solo use this never happens; in team use, prefer external tracker IDs.

---

## File map

```
.claude/
└── skills/
    ├── flow-init/
    │   ├── SKILL.md
    │   └── templates/
    │       ├── flow.config.yaml
    │       ├── item.md
    │       ├── spec.md
    │       ├── sprint.md
    │       ├── ZOFLOW-STARTHERE.md
    │       └── CLAUDE.md
    ├── flow-add/SKILL.md
    ├── flow-task/SKILL.md
    ├── flow-start/SKILL.md
    ├── flow-reopen/SKILL.md
    ├── flow-status/SKILL.md
    └── flow-rollover/SKILL.md
```

That's the entire shippable payload. Drop `.claude/skills/` into any project, restart Claude Code, run `/flow-init`.
