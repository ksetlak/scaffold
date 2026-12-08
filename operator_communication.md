# Operator <--> Scaffold communication

Brainstorm how Scaffold should surface operator attention when a ticket reaches AWAITING_OPERATOR, given that the operator’s primary interface is the kanban board (Q-CTRL), not agent run folders.

## Additional note to fold into the text below:

I think it's also worth exploring the entire workflow.
   1. A ticket is ready.
   2. It's picked up by an agent, and worked on until it goes to AWAITING_OPERATOR.
   3. The operator picks it up and inspects deicisions. They don't even look at the tests at this point! Decisions first. They answer each decision. For additional complexity, if there wasn't enough already, some decisions can be answered at this point, while others may require a dsicussion!
   4. This seems like a perfect example of a loop that iterates until all doubts are resolved.
   5. The next loop will be testing. We assume at this point decisions are answered and Done (with a capital "D", because it's like "Done" in "Definition of Done" -- it carries a promise this topic will not be re-opened lightly!). Analogously, some tests will pass, some will fail, some will raise doubts, and from my experience, even uncover errors in specification that generate a need to route the ticket back to implementation.
   6. Let's say decision loop, testing loop are closed. I think there should be a final OK, where both agent and operator, metaphorically speaking, node at each other one last time, agreeing the ticket can be closed. Maybe that's my OCD, but sounds right to me.

All this stream of consciousness is to ask a few more questions:
1. should this be reflected by some more elaborate system of ticket statuses?
   e.g. open --> ready --> on-hold --> in progress --> awaiting operator[decisions, testing, final check] --> done / canceled
2. Is there a real difference between a decision and a test? I think it's like with object-oriented programming, there's a generalization: open point, of which question and manual test are just child classes?
3. open points (or questions / decisions / tests) seem like a very stanbdard pattern that occurs in most tickets, so they hould lend themselves to formalization and we could make them a 1st class citizen (field) in a ticket description with neat UI showing which is new (`- [ ]`), which "touched", but not final (`- [-]`), which one is done (`- [X]`)

## Context

Scaffold runs a multi-role pipeline (orchestrator, scout, builder, reviewer, tester, technical writer, …). Roles hand off through gitignored artifacts under `backlog/_runs/{TICKET_ID}/` (brief, scout-report, test-report, run.json, relay prompts, etc.). That works for agent-to-agent communication, but it fails the operator:

- Manual testing steps and open decisions end up buried in those transitional files (or only in the finishing agent’s chat summary).
- `_runs/` is gitignored and often lives only in a worktree that gets deleted after merge.
- When a ticket lands in AWAITING_OPERATOR on the board, opening the ticket file should be enough: the operator should immediately see what needs their attention—decisions to take, and/or final manual checks—without hunting chat history or run artifacts.

We just patched five finished tickets by hand with a trailing section:

```markdown
## Notes for the operator

### Decisions
- [ ] …

### Manual checks
- [ ] …
```

That felt right in practice. Acceptance Criteria stay product requirements; Notes stay implementation context; this new section is the operator hand-off surface.

## Problem to solve in Scaffold (not just in one project)

Design (or refine) Scaffold’s conventions, templates, role instructions, and status rules so that:

1. Every ticket that moves to `AWAITING_OPERATOR` already contains an up-to-date `## Notes for the operator` (name open to debate) at the end of the body.
2. That section uses checklist items (`- [ ]`) the operator can tick while reviewing.
3. It clearly separates, when both apply:
   - **Decisions** the operator must make (scope assumptions, open product questions, “confirm or correct”).
   - **Manual checks** only a human can do (GUI smoke, hardware feel, platform checks).
4. Agents are required to write/update this section as part of finishing work—not as an optional afterthought in `test-report.md`.
5. The kanban + ticket file remain the source of truth for the human; `_runs/` stays for pipeline mechanics.

## Questions to explore

- Exact section name: `## Notes for the operator` vs `## Manual testing notes` vs something shorter for the board UI?
- Should Decisions and Manual checks be subsections, or one flat checklist with labels?
- When should the section be created (brief? tester? always before status flip to AWAITING_OPERATOR)?
- What if there are no decisions—empty subsection omitted, or an explicit “No decisions; manual checks only”?
- How does this interact with escalation mid-run (operator gate before AWAITING_OPERATOR)?
- Template changes: `_template.md`, backlog README schema, orchestrator / tester / technical-writer role defs, pickup skill rules.
- Should Q-CTRL highlight or pin this section when opening an AWAITING_OPERATOR card?
- Migration: existing AWAITING_OPERATOR tickets without the section?
- Avoid duplicating Acceptance Criteria; this section is “what you do now,” not a second AC list.
- Gitignored `_runs` vs committed ticket body: any content that must stay out of the ticket (secrets, huge logs)?

## Desired outcome of this brainstorm

A concrete proposal Scaffold can implement: section schema, who writes it, when, checklist conventions, template/README/role-doc edits, and any Q-CTRL UX notes—so the operator can open a card in AWAITING_OPERATOR and immediately know what to decide and what to try by hand.