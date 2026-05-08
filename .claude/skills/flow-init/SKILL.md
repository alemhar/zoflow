---
name: flow-init
description: Bootstrap ZoFlow in a project, or ingest a PRD/MVP doc/existing backlog into ZoFlow's structure. Use when the user runs /flow-init, asks to set up ZoFlow in a new repo, or wants to convert a product spec / existing backlog into items + sprints.
---

# /flow-init

Bootstraps the ZoFlow workflow system in a project, then optionally ingests a source document (PRD, MVP doc, product description, or existing backlog) into structured items and a sprint.

## Inputs

The user may invoke `/flow-init` in several modes:

1. **Bare** — `/flow-init`
   - No source document. Just scaffold the `.zoflow/` directory and config.
2. **With a path** — `/flow-init path/to/PRD.md`
   - Scaffold (if not already done) and ingest the document.
3. **With pasted content** — user pastes a doc inline after the command.
   - Same as path mode but treat the pasted text as the source.
4. **Existing-backlog mode** — `/flow-init --import path/to/existing-backlog.md`
   - Normalize an existing backlog into ZoFlow's schema. Always interactive (per `import.mode` in config).

If the invocation is ambiguous, ask the user which mode they want before doing anything.

## Step 1 — Detect existing ZoFlow setup

Check whether `.zoflow/` exists in the working directory.

- **Does not exist** → run the bootstrap procedure below.
- **Exists** → skip bootstrap, go straight to ingestion (if a source was provided) or confirm to the user that the project is already initialized.

## Step 2 — Bootstrap procedure (only if `.zoflow/` doesn't exist)

Create the following structure in the project root:

```
.zoflow/
├── flow.config.yaml      # copy of templates/flow.config.yaml from this skill
├── templates/            # copies of item.md, spec.md, sprint.md from this skill
│   ├── item.md
│   ├── spec.md
│   └── sprint.md
├── sprints/              # empty; first sprint created on first item
├── items/                # empty
├── specs/                # empty
├── sessions/             # empty; populated by /flow-handoff
├── archive/              # empty; populated by /flow-rollover and /flow-reopen
└── README.md             # short orientation doc

# Plus, at the project root:
ZOFLOW-STARTHERE.md       # copy of templates/ZOFLOW-STARTHERE.md — user-facing command manual
CLAUDE.md                 # contains the ZoFlow auto-trigger block (merged, never overwritten)
.gitignore                # created or updated with ZoFlow ephemeral entries
```

The templates inside `.zoflow/templates/` are the ones other ZoFlow skills (`/flow-add`, `/flow-spec`, etc.) read at runtime, so the user can customize them per-project without modifying the skill itself.

Source the template content from the bundled files in this skill's directory:
- `templates/flow.config.yaml`
- `templates/item.md`
- `templates/spec.md`
- `templates/sprint.md`
- `templates/ZOFLOW-STARTHERE.md`
- `templates/CLAUDE.md`

After copying, prompt the user for the project's basic config:
- `project.name` — human-readable name
- `project.id_prefix` — short ID prefix for local items (e.g. `ZOF`, `MYAPP`)

Update `.zoflow/flow.config.yaml` with their answers. Leave other config values at defaults — the user can edit later or we'll adjust them when the relevant features are first used.

Write a short `.zoflow/README.md` that points at the config file and lists the available `/flow-*` commands.

**Copy `templates/ZOFLOW-STARTHERE.md` to the project root** as `ZOFLOW-STARTHERE.md` — this is the user-facing command manual. If a file with that name already exists, ask before overwriting.

**Install the ZoFlow block in `CLAUDE.md`** at the project root. This file drives the auto-triggered behaviors (pre-flight assessment, auto wrap-up, post-flight assessment).

The block to install is the entire contents of `templates/CLAUDE.md`. It is delimited by `<!-- BEGIN ZOFLOW BLOCK -->` and `<!-- END ZOFLOW BLOCK -->`.

Merging logic:
- If `CLAUDE.md` doesn't exist at the project root, create it containing only the block (verbatim from the template).
- If `CLAUDE.md` exists and **does not** contain the `BEGIN ZOFLOW BLOCK` marker, append a blank line followed by the block. Leave all other content untouched.
- If `CLAUDE.md` exists and **already contains** the markers, replace the content between them with the current template (so updates to the template propagate). Leave content outside the markers untouched.

Never overwrite the entire file. The user may have other instructions in `CLAUDE.md` that must be preserved.

**Update `.gitignore`** to ignore ephemeral ZoFlow state. The block to ensure is present:

```
# ZoFlow ephemeral state
.zoflow/.import-progress.json
```

- If `.gitignore` doesn't exist at the project root, create it with just this block.
- If it exists, check whether the block is already present (look for the comment line `# ZoFlow ephemeral state`). If absent, append a blank line followed by the block. Don't touch any existing content.

## Step 3 — Ingestion (only if a source was provided)

### Mode: PRD / MVP doc / product description

1. **Read the source**. If it's a path, Read it. If pasted, use the pasted content directly.
2. **Parse into candidate items**. A PRD typically yields:
   - One item per discrete feature
   - One item per user story (if the doc uses that format)
   - Items for non-functional requirements (perf, security, accessibility) when they imply concrete work
3. **Group fan-outs** if multiple items clearly share a parent (e.g. all auth-related items). Use `parent_ticket:` linking.
4. **Show the proposed item list to the user before writing files**. Format:
   ```
   I'll create N items in sprint <SPRINT_ID>:

     1. [type] Title — proposed size: M
     2. [type] Title — proposed size: S
     ...

   Group: "Auth feature"  (parent_ticket: ZOF-T-0001)
     - [feature] Add login flow
     - [feature] Add logout
     - [feature] Add password reset

   Approve, edit (specify which), or cancel?
   ```
5. **Wait for the user's response**. Apply edits if requested. Then write the item files and update the sprint dashboard.

   **Order matters.** When listing items in the sprint dashboard's "Ready" section, preserve the order they appeared in the source PRD (or the order proposed and approved). The sprint file is the state machine — `/flow-start` (no args) picks up the **first item in the Ready section, top-down**. So the order written to the sprint dashboard IS the backlog priority. If the user reordered items during approval, honor that order.
6. **Auto-generate specs for all newly written items.** This is the same automatic step `/flow-add` and `/flow-task` use after their item-writing phase — there is no separate `/flow-spec` command. For each newly written item:
   - Read the item's title, description, type, and any acceptance criteria.
   - Read `.zoflow/templates/spec.md` as the schema.
   - Generate spec content per the template:
     - **Goal** — one-paragraph "why this matters", derived from the item's description.
     - **Approach** — high-level plan based on the item's surface area. For PRD-derived items, this can be a sketch; specs are refined naturally during implementation.
     - **Implementation steps** — best-guess decomposition from the description.
     - **Files expected to change** — derive from existing project structure if obvious; leave as `TBD` if not.
     - **Definition of Done (per-spec checklist)** — start from the template's default checklist; add item-specific criteria from the item's acceptance criteria.
     - **Test plan** — concrete tests for the acceptance criteria. If the item touches UI, name the user flows for Playwright.
     - **Frontmatter** — `size` (XS/S/M/L/XL based on scope), `token_estimate` (rough total tokens for the implementation; used by pre-flight assessment), `surfaces` (list of subsystems touched), `risk` (low/medium/high).
   - Write to `.zoflow/specs/<ITEM_ID>-spec.md`.
   - Update the item file's `spec:` field to the spec ID, and `size:` to match the spec's size.
7. **Show the user a one-line summary per spec** after generation: `<ITEM_ID> — size: M, est: ~25k tokens, files: 3 expected`. The user can re-run a refinement on individual specs later if needed.

> **Note on cost**: for large PRDs (20+ items), spec generation can be heavy. If the proposed item list has more than 20 entries, ask the user before auto-generating: "20+ specs to generate — proceed, or generate just the first 5 and the rest on-demand?". Default to "all" if no answer.

### Mode: Existing backlog (--import)

1. **Read the source backlog**. Parse whatever format it's in (markdown list, table, JSON, CSV — adapt).
2. **For each entry, propose a ZoFlow item with normalized fields**. Map fields heuristically:
   - "title" / "name" / "summary" → `title`
   - "description" / "details" → body
   - "priority" / "severity" → not modeled directly; surface in body if present
   - "status" → map to lifecycle (`open` → `ready`, `in progress` → `in-progress`, `done`/`closed` → `done`, etc.)
   - "type" / "kind" → `type` (feature/bug/chore/refactor/spike); default to `feature` if absent
3. **Walk the user through each entry interactively** (per `import.mode: interactive`). For each:
   ```
   Source entry 3 of 47:
     Title: "Fix login race condition"
     Maps to:
       id: ZOF-0003
       type: bug
       status: ready
       size: (will be set when the spec is auto-generated)

   [a]ccept  [e]dit  [s]kip  [q]uit-and-save-progress
   ```
4. **Write accepted items**. Update the sprint dashboard. If user quits, save progress so a re-run continues from where they stopped (write a `.zoflow/.import-progress.json` marker).

   **Order matters.** Preserve the order from the source backlog when adding to the sprint dashboard's "Ready" section — the source's order conveys the user's intended priority. The sprint file is the state machine; `/flow-start` (no args) reads it top-down.
5. **Auto-generate specs for the accepted items** — same procedure as PRD-mode step 6 above. The cost note applies: if there are more than 20 accepted entries, ask before generating all specs.

## Step 4 — Confirm and summarize

After ingestion, show:
- Number of items created (and number of specs generated)
- Sprint they were added to
- Suggested next command: `/flow-start` (no args) — the sprint file resolves the highest-priority ready item automatically

## Notes for the model

- **ID generation**: read `flow.config.yaml`. If `tracker.external.enabled: true`, do not assign IDs — ask the user to push to the tracker first and use the tracker IDs. If disabled, generate sequential IDs using `project.id_prefix` and a 4-digit zero-padded counter (find max existing in `.zoflow/items/` and increment).
- **Sprint resolution**: read `sprint.cadence` from config.
  - `biweekly` → compute current ISO week (`YYYY-Www`). If sprint file doesn't exist, create it from `templates/sprint.md`.
  - `continuous` → use `current.md`. Create from template if missing.
- **Be conservative with file writes**. Always show the plan before writing, especially for ingestion modes. The user explicitly chose `interactive` mode for imports.
- **Don't over-engineer item bodies**. Keep them lean. Detailed implementation notes belong in the auto-generated spec (step 6 of PRD-mode ingestion), not in the item body.
- **Date fields**: use today's date in `YYYY-MM-DD` format.

## When NOT to use this skill

- The user wants to add a single new item to an existing project — that's `/flow-add` (which also auto-generates the spec).
- The user has a single ticket-like description that may fan out — that's `/flow-task` (which also auto-generates specs).
- The user wants to begin work on an existing item — that's `/flow-start`.
