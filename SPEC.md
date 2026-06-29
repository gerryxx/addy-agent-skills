# Spec: Beads Issue-Tracking Integration for Agent Skills

## Objective

Make **beads (`bd`)** the mandatory issue-tracking mechanism across the published agent
skills in this repo, so that any harness these skills install into tracks all work as
beads issues — from spec → plan → tasks → implementation → ship.

**Why:** Beads + Dolt are now deployed in this harness. The published skills are currently
tool-agnostic (inline markdown `- [ ] Task` templates, no tracker named). The user wants
issue tracking to happen "everywhere" through beads, consistently, with a single workflow.

**Users:** AI coding agents (and the humans supervising them) running these skills in any
harness where beads is installed.

**Success looks like:** When an agent runs planning, spec, incremental implementation,
git-workflow, or ship, it creates/claims/closes beads issues as the system of record —
referencing one canonical beads skill rather than re-describing `bd` commands in each skill.

### Acceptance Criteria

- A new skill `skills/issue-tracking-with-beads/SKILL.md` exists, follows skill-anatomy
  (frontmatter `name`+`description`; sections Overview, When to Use, Process, Common
  Rationalizations, Red Flags, Verification), and is the single source of truth for the
  `bd` workflow (create/validate, dependencies, claim/close, remember/memories, dolt+git
  sync, session-close protocol, install guidance).
- The in-scope skills carry a **mandatory, imperative** pointer to the beads skill at
  the exact step where task tracking occurs — no duplication of `bd` command syntax:
  `planning-and-task-breakdown`, `spec-driven-development` (Phase 3: Tasks),
  `incremental-implementation`, `git-workflow-and-versioning` + `shipping-and-launch`, and
  `context-engineering` (session/context recovery via `bd prime`).
- Repo conventions are aligned: `using-agent-skills` routing names the beads skill;
  `CLAUDE.md` "Skills by Phase" lists the new skill; `CONTRIBUTING.md` notes the beads
  rule (no TodoWrite/markdown task lists) where relevant.
- No `bd` command syntax is duplicated across skills — each occurrence references the
  canonical skill.
- All edited/new SKILL.md files have valid YAML frontmatter with `name` and `description`.

## Tech Stack

- **Content only** — Markdown SKILL.md files. No application code, no build step.
- Issue tracker: **beads** (`bd` CLI) backed by **Dolt** — https://github.com/gastownhall/beads
- Existing repo conventions: `docs/skill-anatomy.md`, `CONTRIBUTING.md`, `CLAUDE.md`.

## Commands

```
Validate frontmatter:  grep -L "^name:" skills/*/SKILL.md   # must return nothing
Find bd-syntax dupes:  grep -rl "bd create\|bd ready\|bd close" skills/ | grep -v issue-tracking-with-beads
List skills:           ls skills/
Beads sanity check:    bd ready && bd stats
```
(No `npm test` — this is a documentation project per CLAUDE.md.)

## Project Structure

```
skills/issue-tracking-with-beads/SKILL.md   → NEW: canonical beads workflow (single source of truth)
skills/planning-and-task-breakdown/SKILL.md → EDIT: point to beads at task-creation step
skills/spec-driven-development/SKILL.md      → EDIT: Phase 3 (Tasks) creates beads issues
skills/incremental-implementation/SKILL.md   → EDIT: claim/close issue per increment
skills/git-workflow-and-versioning/SKILL.md  → EDIT: session-close / push references beads sync
skills/shipping-and-launch/SKILL.md          → EDIT: pre-launch issue hygiene via beads
skills/context-engineering/SKILL.md          → EDIT: session/context recovery runs `bd prime`
skills/using-agent-skills/SKILL.md           → EDIT: routing table names the beads skill
CLAUDE.md                                     → EDIT: add skill under "Skills by Phase"
CONTRIBUTING.md                               → EDIT: note beads task-tracking rule
SPEC.md                                       → this file
```

## Code Style

Imperative pointers in existing skills are short and reference-only (no `bd` syntax):

```markdown
> **Track every task as a beads issue.** Create one `bd` issue per task with acceptance
> criteria and dependency links — see `issue-tracking-with-beads` for the exact commands.
> Beads is the system of record; do not use TodoWrite or markdown task lists.
```

The dedicated skill owns concrete commands, shown as runnable blocks:

```bash
bd create --title="..." --description="..." --type=task --priority=2 --acceptance="..."
bd dep add <issue> <depends-on>
bd update <id> --claim
bd close <id>
```

Conventions: kebab-case skill dir name; description starts with what the skill does (third
person) then "Use when…"; reference other skills by name, never copy their content.

## Testing Strategy

No automated tests (documentation project). Verification is manual + grep-based:

- **Frontmatter validity:** every SKILL.md has `name:` and `description:` (grep check).
- **No duplication:** `bd` command syntax appears only in `issue-tracking-with-beads`
  (grep check above returns only that file, or only imperative prose elsewhere).
- **Anatomy compliance:** new skill has all six required sections.
- **Link integrity:** every `issue-tracking-with-beads` reference resolves to the real dir.
- **Cross-read:** the four in-scope skills each have exactly one mandatory pointer at the
  correct step.

## Boundaries

- **Always:** Follow `docs/skill-anatomy.md` format; run CONTRIBUTING.md pre-flight checks
  before creating the new skill dir; reference the canonical skill instead of duplicating
  `bd` commands; keep beads as the named system of record (forbid TodoWrite/markdown lists).
- **Ask first:** Changing the new skill's name/phase placement; rewording CLAUDE.md
  Boundaries; any change that softens "beads-required" into "optional"; touching `.beads/`
  config or the SessionStart hooks.
- **Never:** Add `bd` command syntax to more than one skill; commit secrets; remove the
  existing tool-agnostic fallback language without approval; edit vendor/hook scripts as
  part of this content change.

## Success Criteria

- New `issue-tracking-with-beads` skill merged, anatomy-compliant, single source of truth.
- Four in-scope skills + `using-agent-skills` + CLAUDE.md + CONTRIBUTING reference beads
  consistently; grep confirms no `bd`-syntax duplication.
- An agent reading any in-scope skill is unambiguously directed to track work in beads.

## Open Questions

1. **Beads-required posture (confirmed by user).** Published skills will assume beads is
   installed and instruct installation if missing, rather than falling back to markdown.
   The dedicated skill will include an install/setup pointer. Confirm we accept that these
   skills now hard-depend on beads in any harness that uses them.
2. **Skill name & phase:** proposed `issue-tracking-with-beads`, listed under **Plan**
   (cross-cutting Plan→Ship). OK, or prefer a different name/placement?
3. ~~Should `context-engineering` point to `bd prime`?~~ **Resolved: yes.**
   `context-engineering` will direct session/context recovery through `bd prime` (added to
   scope above).

## Future Direction (out of scope now, design for it)

The user intends to build workflows on **beads formulas and molecules**
(`bd formula list`, `bd mol pour <name>`). This integration is not implemented in this
spec, but the canonical `issue-tracking-with-beads` skill should be **structured to grow
into it** — e.g. a clearly delimited section or a placeholder pointer for formulas/molecules
— so adding those workflows later is an extension, not a rewrite. No other skill should
hard-code formula/molecule commands.
