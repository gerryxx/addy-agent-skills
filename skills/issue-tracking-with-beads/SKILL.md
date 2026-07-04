---
name: issue-tracking-with-beads
description: Tracks all work as beads (bd) issues backed by Dolt — the single source of truth for issue tracking that other skills reference. Use when breaking a spec or plan into tasks, starting or finishing any unit of work, recording cross-session knowledge, or syncing task state. Use instead of TodoWrite, TaskCreate, or markdown TODO lists whenever beads is available.
---

# Issue Tracking with Beads

## Overview

Beads (`bd`) is a command-line issue tracker backed by a Dolt database. It is the system of record for *all* work: every task, bug, and feature becomes a `bd` issue with explicit acceptance criteria and dependency links, created **before** the work starts and closed **after** it is verified. This skill owns the `bd` workflow — other skills (`planning-and-task-breakdown`, `spec-driven-development`, `incremental-implementation`, `git-workflow-and-versioning`, `shipping-and-launch`, `context-engineering`) point here rather than restating commands, so there is exactly one place the workflow lives.

Issue state persists across sessions and is shared through Dolt, so context survives compaction, `/clear`, and handoffs between agents. Persistence you don't need beats context you lost.

## When to Use

- Breaking a spec or plan into implementable tasks (one issue per task)
- Starting any unit of work — claim the issue first, then write code
- Finishing work — close the issue with a reason, then commit
- Recording an insight or decision that a future session will need (`bd remember`)
- Recovering context after compaction, `/clear`, or a new session (`bd prime`)
- Checking what to work on next (`bd ready`) or what is blocked (`bd blocked`)

**When NOT to use:** Throwaway, single-step actions inside one turn that produce no follow-up. If the work spans more than one step, has a follow-up, or another session might touch it, track it. Do **not** fall back to TodoWrite or markdown task lists when beads is available — they fragment task state off the shared record.

## Setup (beads-required)

These skills assume `bd` is installed. Confirm once per environment:

```bash
bd version          # confirm the CLI is available
bd doctor           # check the workspace (sync state, hooks, config)
```

If `bd` is missing, install it before proceeding (Homebrew: `brew install beads`; or see https://github.com/gastownhall/beads). If `bd` disappears mid-session, it was likely swept by an unrelated `brew autoremove`/cleanup — reinstall explicitly with `brew install beads`, which also marks it so future autoremoves leave it alone. Issue data lives in `.beads/`/Dolt and is unaffected by reinstalling the binary.

## Core Workflow

The loop for every piece of work is **create → claim → close**, with a commit in between.

```
bd ready                 ─┐  find unblocked work
bd show <id>              │  review acceptance + dependencies
bd update <id> --claim    │  mark in_progress BEFORE writing code
   …implement + verify…   │
git add . && git commit   │  commit the code change
bd close <id>            ─┘  close with a reason once verified
git push                     push code; beads auto-commits to Dolt
```

**Always create the issue before writing the code.** The issue records intent and acceptance criteria up front; closing it after verification proves the work is done, not merely attempted.

### Finding work

```bash
bd ready                     # issues with no active blockers — start here
bd list --status=open        # everything open
bd list --status=in_progress # what is currently claimed
bd blocked                   # what is waiting on a dependency
bd show <id>                 # full detail: description, acceptance, deps
```

## Creating Good Issues

Create one issue per task. Keep each task small enough to implement, verify, and close in a single focused session (≈5 files or fewer).

```bash
bd create \
  --title="Short imperative summary" \
  --description="Why this issue exists and what done looks like" \
  --type=task|bug|feature \
  --priority=2 \
  --acceptance="Specific, testable conditions that must be true when closed"
```

- **Priority** is `0`–`4` (or `P0`–`P4`): `0`=critical, `2`=medium, `4`=backlog. Never `high`/`medium`/`low`.
- **Acceptance criteria** are mandatory for anything non-trivial — they are the close condition. Add `--design="key decisions"` and `--notes="context"` when relevant.
- Run `bd lint` (or `bd create --validate`) to check that issues carry the required sections.
- **Do not use `bd edit`** — it opens `$EDITOR` and blocks. Update fields inline instead:

```bash
bd update <id> --title="…" --description="…" --notes="…" --design="…"
bd update <id> --assignee=username
```

When creating many issues at once, run the `bd create` calls in parallel (or via subagents) for efficiency, then wire dependencies.

## Dependencies & Ordering

Model the dependency graph so `bd ready` only surfaces work that can actually start.

```bash
bd dep add <issue> <depends-on>   # <issue> is blocked until <depends-on> closes
bd blocked                        # list everything currently blocked
bd close <id> --suggest-next      # after closing, show newly unblocked work
```

Order issues by dependency, not by perceived importance. A foundation issue that unblocks five others is the first ready item, not the highest-priority one.

## Memory & Knowledge

Persist insights that future sessions need directly in beads — not in scratch files or markdown:

```bash
bd remember "insight worth keeping across sessions"
bd memories <keyword>             # search persisted knowledge
```

Use this for decisions, gotchas, and context that would otherwise be lost at compaction. Do **not** create MEMORY.md files for this — they fragment knowledge off the shared record.

## Syncing & Session Close

Beads writes auto-commit into Dolt; code changes are committed and pushed normally. At the end of a work session, sync both:

```bash
bd preflight                 # pre-PR checks: lint, stale, orphans
git pull --rebase
bd dolt push                 # push beads/Dolt state to the remote
git push                     # push code
git status                   # confirm "up to date with origin"
```

Work is not complete until both the code is pushed **and** the beads state is synced. Other skills that own the session-close protocol (`git-workflow-and-versioning`, `shipping-and-launch`) reference these commands; this is their canonical form.

## Health & Hygiene

```bash
bd stats                     # open/closed/blocked counts
bd doctor                    # sync problems, missing hooks
bd doctor --check=conventions# convention drift (lint, stale, orphans)
bd stale                     # issues with no recent activity
bd orphans                   # issues with broken dependencies
bd defer <id> --until="date" # push work to a future date
bd supersede <id> --with=<new-id>
```

<!-- ============================================================= -->
<!-- FUTURE: Formulas & Molecules — extend here, do not duplicate  -->
<!-- ============================================================= -->

## Formulas & Molecules (structured workflows)

Beads supports reusable workflow templates (**formulas**) and structured multi-step
workflows (**molecules**). These are the entry points:

```bash
bd formula list              # available workflow templates
bd mol pour <name>           # start a structured workflow from a formula
```

> This section is the **single home** for formula/molecule guidance. As project-specific
> formulas and molecules are adopted, document them here — do not scatter `bd formula` /
> `bd mol` commands into other skills. Other skills reference `issue-tracking-with-beads`;
> extending this section keeps that contract intact.

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| "I'll just track this in a quick TODO list" | TodoWrite/markdown lists fragment task state off the shared record and vanish at session end. If beads is available, use it. |
| "The task is small, I'll skip the issue" | Small tasks get a small issue. Creating it costs seconds and gives the work acceptance criteria and a close record. |
| "I'll create the issue after I finish coding" | That's a changelog, not tracking. The issue's value is recording intent and acceptance *before* the work, so "done" is verifiable. |
| "I don't need acceptance criteria, it's obvious" | Acceptance criteria are the close condition. Without them, "done" is a guess and the issue can't be verified. |
| "I'll sync beads later" | Unsynced beads state is invisible to other sessions and collaborators. Sync at session close, every time. |
| "Memory belongs in a MEMORY.md file" | `bd remember` keeps knowledge on the shared record where future sessions can search it. Markdown memory fragments across accounts. |

## Red Flags

- Writing code before an issue exists and is claimed (`bd update <id> --claim`)
- Using TodoWrite, TaskCreate, or markdown checklists while beads is available
- Closing an issue with no reason, or with unmet acceptance criteria
- Creating issues with `high`/`medium`/`low` instead of `0`–`4` priority
- Running `bd edit` (blocks on `$EDITOR`) instead of `bd update <id>` with inline flags
- Ending a session without `bd dolt push` / `git push` — work stranded locally
- Recording cross-session knowledge in scratch files instead of `bd remember`

## Verification

Before considering the work tracked and complete, confirm:

- [ ] An issue existed and was claimed (`in_progress`) before code was written
- [ ] The issue has testable acceptance criteria
- [ ] Dependencies are modeled so `bd ready` reflects real readiness
- [ ] The issue is closed with a reason, and its acceptance criteria are met
- [ ] Cross-session insights were captured with `bd remember`, not scratch files
- [ ] `bd dolt push` and `git push` both succeeded; `git status` shows up to date
