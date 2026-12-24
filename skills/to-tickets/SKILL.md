---
name: to-tickets
description: "Break an approved PRD into tracer-bullet tickets, each declaring its blocking edges, written one per folder under docs/tickets/. Use after a PRD in docs/prd/ is approved, before writing specs."
disable-model-invocation: true
---

Adapted from Matt Pocock's `to-tickets` skill (https://github.com/mattpocock/skills,
MIT license — see `${CLAUDE_PLUGIN_ROOT}/NOTICE-mattpocock-skills.md`). Writes to
the current project's `docs/tickets/` instead of a configurable tracker.

Break the work into **tickets**: tracer-bullet vertical slices, each declaring the tickets that **block** it.

## Process

### 1. Gather context

Read the approved PRD in `docs/prd/<area>.md` in full.

### 2. Explore the codebase

Check the current state of the code and `docs/design.md`. Look for prefactoring that would make the implementation easier: "make the change easy, then make the easy change."

### 3. Draft vertical slices

<vertical-slice-rules>

- Each slice cuts a narrow but COMPLETE path through every layer (schema, API, server) — vertical, not a horizontal slice of one layer.
- A completed slice is demoable or verifiable on its own.
- Each slice is sized to fit in a single fresh context window.
- Any prefactoring is done first.

</vertical-slice-rules>

Give each ticket its **blocking edges**: the other tickets that must complete before it can start. A ticket with no blockers can start immediately.

**Wide refactors are the exception.** A wide refactor is one mechanical change (rename a column, retype a shared symbol) whose blast radius fans across the whole codebase. Don't force it into a tracer bullet; sequence it as expand (add the new form beside the old), migrate (batches, each its own ticket blocked by the expand), contract (delete the old form, blocked by every migrate batch).

### 4. Quiz Hayatu

Present the proposed breakdown as a numbered list, each with: title, blocked by, and what it delivers end-to-end. Ask whether the granularity is right, whether the blocking edges are correct, and whether anything should be merged or split. Iterate until Hayatu approves.

### 5. Write the tickets

One folder per ticket, in dependency order: `docs/tickets/<NN>-<slug>/ticket.md`, numbered from `01` with blockers first.

<ticket-template>

# <NN>: <Ticket title>

**What to build:** the end-to-end behaviour this ticket makes work, from the user's perspective, not a layer-by-layer list.

**Blocked by:** the numbers/titles of the tickets that gate this one, or "None (can start immediately)".

**Out of scope:** anything deliberately left to another ticket or deferred.

**Status:** ready-for-spec

- [ ] Acceptance criterion 1
- [ ] Acceptance criterion 2

</ticket-template>

Avoid specific file paths or code snippets in the ticket itself — they go stale fast. Work the frontier: any ticket whose blockers are all done. Once a ticket exists here, move to `ticket-spec` for it.
