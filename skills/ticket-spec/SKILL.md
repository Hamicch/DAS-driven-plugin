---
name: ticket-spec
description: Write one ticket's spec, run it through the gap-checker agent, and get Hayatu's approval, before handoff. Use one ticket at a time, after to-tickets.
---

# Ticket spec

Step 3 of the spec-driven flow. Produces `docs/tickets/<NN>-<slug>/spec.md`. Do tickets one at a time, in dependency order.

1. Write the spec in the ticket's folder: `docs/tickets/<NN>-<slug>/spec.md`. Cover:
   - **Behavior**: inputs, outputs, and what happens on success.
   - **Errors**: every error case and its response, matching `docs/design.md` where it already defines one.
   - **Data**: any schema this ticket introduces or touches.
   - **Out of scope**: carried over from `ticket.md`, repeated here so the implementer sees it without opening two files.
2. Run the **gap-checker** agent (`spec-flow:gap-checker`) on the draft spec. Fold in findings that matter; note ones you deliberately skip and why.
3. Show the updated spec to Hayatu for approval. Keep changes from a review round visible (a short "changed since last review" note), so Hayatu isn't re-reading the whole thing each time.
4. Once Hayatu approves, the spec is frozen for that ticket — don't informally change it later. A real correction after approval goes back through Hayatu, not silently into the code.
5. Repeat for the next ticket. When every ticket in the PRD has an approved spec, move to `handoff`.
