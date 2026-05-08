<!-- BEGIN ZOFLOW BLOCK -->
## ZoFlow workflow

This project uses ZoFlow ([.zoflow/](.zoflow/), [ZOFLOW-STARTHERE.md](ZOFLOW-STARTHERE.md)). State lives in `.zoflow/`. Configuration is in `.zoflow/flow.config.yaml`. The instructions below are auto-triggered behaviors — they run without the user asking, when the conditions described are met.

### Item resolution at `/flow-start` invocation

`/flow-start` accepts an optional item ID. Resolve as follows **before** running the pre-flight assessment:

- **`/flow-start <ITEM>`** — use the named item directly.
- **`/flow-start` (no argument)** — read the current sprint file (resolve via `sprint.cadence`):
  - If any item has `status: in-progress`, that's the resolved item (this is the **resume** path).
  - Else the first item with `status: ready` in the sprint's "Ready" section, top-down (this is the **start next** path).
  - Else tell the user "no items are ready in the current sprint" and stop.

The resolved item ID is what the rest of `/flow-start` (pre-flight, branch creation, spec loading) operates on.

This resolution is what makes session handoff trivial: the new session just runs `/flow-start` and the sprint file tells it where to pick up.

### Eligibility check — runs after item resolution, before pre-flight

Once an item is resolved, verify it is eligible to start (or resume).

**For an in-progress item (resume path):**
- If the item has `blocked: true`, surface the reason and ask: "`<ITEM>` is in-progress but blocked: `<blocked_reason>`. Resume anyway, or pick a different item?" Wait for the user's answer.
- If no blocked flag, proceed.
- Hard dependency check is skipped — the item already passed it when first started.

**For a candidate from the Ready section (start-next path, no-arg resolution):**
- If the candidate has `blocked: true`, **skip it** and try the next item in Ready (top-down). Repeat eligibility on the new candidate.
- Read the candidate's `depends_on:` list. If `dependencies.enforcement: hard` and any blocker has `status` other than `done`, **skip and try the next**. Repeat eligibility.
- The first item passing both checks is the resolved item.
- If no candidates pass, tell the user "no items are eligible to start (all blocked or waiting on dependencies)" and stop.

**For an explicit-arg invocation (`/flow-start <ITEM>`):**
- If `blocked: true`, refuse with: "`<ITEM>` is blocked: `<blocked_reason>`. Resolve the blocker or clear the flag, then try again." Stop.
- If `dependencies.enforcement: hard` and any `depends_on:` blocker isn't `done`, refuse with: "`<ITEM>` depends on `<BLOCKER>` (status: `<blocker_status>`). Finish blockers first." List all unmet blockers. Stop.

Only when the resolved item passes its eligibility check does the rest of `/flow-start` (pre-flight, branch creation, spec loading) proceed.

### Pre-flight assessment — runs at the start of `/flow-start`

After item resolution and eligibility, before creating the branch or loading the spec, run a context-health check:

1. Read the resolved item's spec at `.zoflow/specs/<ITEM>-spec.md`. Note its `token_estimate`.
2. Self-assess your current session:
   - Roughly how many distinct files have you read? (Reference threshold: `context.self_assessment_cue_files` in `flow.config.yaml`, default 25.)
   - How long has the conversation been? Has it spanned several unrelated topics?
   - Does the next task introduce a lot of new context, or build on what you already have loaded?
3. Verdict — pick one:
   - **`continue`** — session is fresh enough; proceed with `/flow-start`.
   - **`consider handoff`** — borderline. Tell the user honestly and let them decide.
   - **`recommend handoff`** — session is loaded and the resolved task is non-trivial. **Do not load the spec.** Write a cover prompt to `.zoflow/sessions/<ITEM>-handoff.md` containing: the resolved item ID, a one-paragraph "where things stand" summary, and the instruction *"Start a fresh Claude Code session in this project and run `/flow-start` (no arguments). The sprint file will resolve the resumption point automatically."* No need to encode branch names or paths — the new session re-derives them. Tell the user to do that, then stop.

Skip the assessment only if `context.warn_on_pre_flight: false` in the config.

### Auto wrap-up — runs when implementation of a `/flow-start` spec is complete

Determining "implementation is complete" is your judgment call. Indicators: all spec implementation steps addressed, all files in the "Files expected to change" section touched, no obvious TODOs left from the spec.

When you reach that point, **do not wait to be asked**. Before responding to the user with anything else:

1. **Announce**: say a single line like `Starting wrap-up for <ITEM>: DoD walk, tests, sub-agent review, commit gate.` (Suppress only if `wrap_up.announce_before: false`.)
2. **Walk the per-spec Definition of Done** from the spec file. For each item, mark it `[x]` if satisfied, `[ ]` with a short reason if not.
3. **Run tests** per `flow.config.yaml > testing`:
   - Backend: if `testing.backend.command` is non-empty, run it and capture results.
   - UI: if the spec touches UI surfaces, use the Playwright skill in headed mode with `slow_mo_ms` from config. Run the test plan from the spec.
4. **Spawn an AI review sub-agent** for an independent verdict. Use `subagent_type: Explore` (read-only, fast). Brief it with: the spec contents, the git diff (`git diff <base>...HEAD`), and the file list. Ask for a verdict (`approved` / `concerns` / `rejected`) plus notes. Don't paraphrase — return the sub-agent's verdict to the user verbatim.
5. **Show the user**: DoD walk results, test results, sub-agent review verdict + notes.
6. **Ask for the human gate**: `Commit and mark <ITEM> done?` — wait for explicit yes/no. Don't proceed otherwise.
7. **On approval**:
   - Stage relevant files and commit per `flow.config.yaml > git`. Honor `git.ask_before_commit` (default true). Use the spec's title or summary as the commit message subject.
   - Open a PR if `git.open_pr: true`.
   - Update the item file: `status: done`, `updated: <today>`. Move it to the "Done" section of the sprint dashboard.
8. **Run post-flight assessment** (same as pre-flight, but with the next likely item's `token_estimate` if obvious). Tell the user the verdict; if recommending handoff before the next task, write a generic next-task cover prompt to `.zoflow/sessions/`.

### What this replaces

There is no separate `/flow-finish` or `/flow-handoff` command. The same work happens automatically inside `/flow-start`'s lifecycle as described above.

### Config quick-reference

The behaviors above honor these toggles in `.zoflow/flow.config.yaml`:

- `context.warn_on_pre_flight`, `context.warn_on_wrap_up` — turn each assessment on/off.
- `wrap_up.announce_before`, `wrap_up.human_signoff_required` — control the wrap-up's UX.
- `review.mode`, `review.subagent_type` — review configuration.
- `git.ask_before_commit`, `git.auto_commit`, `git.open_pr` — commit gate behavior.
- `testing.ui`, `testing.backend` — test runner configuration.

If the config disagrees with the instructions above, the config wins.
<!-- END ZOFLOW BLOCK -->
