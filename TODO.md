# TODO

Working list of planned improvements and open questions for the scaffold. Items are unordered within each section.

## Testing and debugging tooling

- [ ] Evaluate Playwright MCP for browser-based testing.
- [ ] Evaluate a browser devtools MCP server (firefox-devtools-mcp or chrome-devtools-mcp) so agents can use devtools for debugging.

## Backlog system

### Design

- [ ] Add a consistency check to the backlog workflow: before implementing a ticket, verify what the application already provides, so new work does not conflict with existing behavior.
  - Proposed approach: maintain a functionality taxonomy (an index of application capabilities, similar to a site map), owned and updated by the technical writer.
  - Spec-driven or model-driven development could be applied here, with the specification consisting of the taxonomy plus a precise definition of how each capability works.
  - Needs further refinement before implementation.
- [ ] Make kanban statuses configurable. (coordinate with Q-CTRL)
- [ ] Change manual mode to a single-agent one, so that there's delegated with multi-agent capability and a single-agent for better token economy, but it's still unattended and as much of the recon-build-test-review-document philosophy is retained.
- [ ] Add a mechanism to reserve globally unique ticket numbers.
  - One option: use GitHub Issues in the repository solely to reserve ticket numbers, with the tickets themselves left empty.
  - See also the collision-window item under "Auditor and security tickets".

### Validation and tooling

- [ ] Validate the backlog programmatically (script).
  - [ ] Define a formal backlog schema.
- [ ] Decide whether the technical writer should base its work on the test report. Review a run folder after several runs to decide.
- [ ] Review the `/pickup` skill definition and improve its wording.
- [ ] Allow the `/pickup` skill to be started from Q-CTRL with a single action.

## General

- [ ] Address the topic described in `operator_communication.md`.
  - [ ] Add a refinement step for all tickets. With the OPEN --> READY transition being AI-assisted we should be able to catch the majority of issues and ambiguities ahaed of time and thus reduce the need for post-builder communication in the first place.
- [ ] Add maintenance routines (indexing, processing incoming communications).
- [ ] Research git worktrees.
- [ ] Research the `$ARGUMENTS` placeholder in agent definitions.
- [ ] Remove the design export in favor of the design MCP.
- [ ] Define `.agents/agents/optimizer.md`.
  - Requires a measurement method first. If the project has no benchmark, the optimizer stops and flags this (the same pattern as the refactorer when tests are missing).
  - Success criteria: a measured baseline, a measured improvement, and unchanged behavior.
- [ ] A project, after setup is done, still contains SETUP.md - it should rather be something that's used once, then discarded to keep the repo clean.
- [ ] If there are tickets about writing documentation, then this documentation should not contain references to those tickets. Current behavior is that documentation is [Heading] (Name of the ticket that was about writing what's under this heading). And then in the description of the task there is a number of references to tickets that were about writing this documentation. This should not be so. Documentation should be dense and devoid of any information that's not really valuable as project documentation.

## Auditor and security tickets

Design decisions (2026-10-15):

- The auditor is report-only and has three modes: a specific task or path, a general sweep, and a search for one confirmed vulnerability.
- Security work uses the ticket type `security`.
- A security ticket consists of a public stub in `backlog/items/` (neutral title; status is tracked here) and a gitignored private file in `backlog/private/` holding the description.
- Security tickets share the same ID sequence as all other tickets.
- Accepted risks: the stub's existence discloses that an issue exists, and the ID collision window is narrowed but not closed.

Follow-ups:

- [ ] Close the ID collision window, possibly with an external tool (for example GitHub Issues) used only to reserve unique ticket IDs.
- [ ] Q-CTRL: `next_ticket_id` scans only `items/` and `archive/`. This is safe while the stub exists, but it would reuse the number of an orphaned private file. Consider also scanning `backlog/private/`.
- [ ] Q-CTRL: the board shows security stubs with the neutral title. Decide whether they should be visually marked.
- [ ] Re-check `.agents/agents/auditor.md` after its first real use, particularly the neutral-wording and numbering steps.

## Acceptance and archiving

Decided with the change "decouple ticket acceptance from archiving": status in the frontmatter is the source of truth, and `archive/` is optional operator-chosen storage for `DONE` and `CANCELED` tickets. The old "split the backlog into open and done folders" item is resolved by this.

Decisions:

- `DONE` keeps its name, for compatibility with existing projects. Its meaning is now precise: accepted by the operator, in `items/` or `archive/`.
- Agents never archive and never ask the operator to archive.

Follow-ups:

- [ ] Q-CTRL must treat frontmatter status as truth and accept `DONE`/`CANCELED` in `items/`. The board must not read folder location as state. Not implemented here.
- [ ] Possible later change: replace `archive/` with a frontmatter flag. Out of scope for now.
- [ ] Possible later change: an explicit, operator-invoked `pickup --archive {ID}`. It must never be automatic or suggested by an agent.
