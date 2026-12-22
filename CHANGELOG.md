# Changelog

## Unreleased

### Changed

- **Ticket frontmatter must be valid YAML, and the backlog README now says so.** It lists what breaks a plain value (chiefly a colon followed by a space in a title) and how to fix it (rephrase, or quote the whole value), and tells the author to re-read the frontmatter after writing it. The ticket template's `title` line carries the same warning. Q-CTRL already shows a ticket with broken frontmatter with a warning and leaves the file untouched, so the instructions were the gap.
- **Accepting a ticket is no longer tied to archiving.** Status in the frontmatter is the source of truth; location is optional storage. `DONE` and `CANCELED` are legal in both `backlog/items/` and `backlog/archive/`. Archiving is always the operator's choice, never required, and agents never request it.
- `pickup`, `pickup --dry-run`, and `pickup --top` no longer list `DONE` or `CANCELED` tickets as skipped, and never mention archiving.
- The orchestrator's operator handoff message no longer ends with an archive/close reminder.
- Dependency checks, ID numbering, and ticket lookup read frontmatter only and ignore whether a ticket is in `items/` or `archive/`.
- Removed stale references to a `done:` folder from the role definitions.

### Migrating existing projects

No file moves are required. A `DONE` ticket left in `backlog/items/` is now a valid state.

`copier update` will show conflicts in `backlog/README.md`, `.agents/agents/orchestrator.md`, and `.agents/skills/pickup/SKILL.md` if you edited them. Accepting the upstream side is the intended resolution. The role files for builder, tester, merger, architect, and technical writer, plus `AGENTS.md` and `SETUP.md`, have small wording changes that may also conflict.
