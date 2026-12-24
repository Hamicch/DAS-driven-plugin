# Spec-driven development flow

Hayatu's own flow, not an off-the-shelf method. Designing and shipping
fast is the point — this isn't meant to be exhaustive.

1. **`to-prd`** — turn the conversation and `docs/design.md` into a PRD for one
   feature area, saved as `docs/prd/<area>.md`. Adapted from Matt Pocock's
   `to-spec` skill.
2. **`to-tickets`** — once Hayatu approves the PRD, break it into small,
   independent tickets under `docs/tickets/<NN>-<slug>/ticket.md`, each
   declaring what blocks it. Adapted from Matt Pocock's `to-tickets` skill.
3. **`ticket-spec`** — one ticket at a time, write `spec.md` in its folder, run
   it through the **gap-checker** agent (Sonnet 5) for missed flows and edge
   cases, then get Hayatu's approval. The spec is then frozen.
4. **`handoff`** — once every ticket in the PRD has an approved spec, work the
   dependency frontier: for each ready ticket, the **implementer** agent
   (Sonnet 5) builds it on its own branch with unit and Playwright end-to-end
   tests and opens a PR; the **reviewer** agent (Opus 4.6) checks it against
   the spec and sends issues back until it passes; the PR then merges on its
   own, no further sign-off needed. Independent tickets run in parallel;
   dependent ones wait.

Skills live in `skills/`, agents in `agents/`. The flow leaves no Claude
attribution in commits or PR descriptions; see `skills/handoff/SKILL.md`.
