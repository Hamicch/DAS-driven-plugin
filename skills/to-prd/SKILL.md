---
name: to-prd
description: "Turn the current conversation and docs/design.md into a PRD for one feature area. Use at the start of a feature area, before splitting it into tickets."
disable-model-invocation: true
---

Adapted from Matt Pocock's `to-spec` skill (https://github.com/mattpocock/skills,
MIT license — see `${CLAUDE_PLUGIN_ROOT}/NOTICE-mattpocock-skills.md`). Publishes to
the current project's `docs/prd/` instead of an issue tracker.

This skill takes the current conversation and `docs/design.md` and produces a PRD. Do NOT interview Hayatu; just synthesize what you already know. Ask only if something genuinely can't be inferred.

## Process

1. Explore the repo to understand the current state of the codebase, if you haven't already. Respect `docs/design.md` and anything already decided in this project's tickets.

2. Sketch out the seams at which you're going to test the feature (existing seams preferred, the highest one possible, ideally one seam). Check with Hayatu that these match their expectations.

3. Write the PRD using the template below, and save it as `docs/prd/<area>.md`.

<spec-template>

## Problem Statement

The problem Hayatu is solving, from the user's perspective.

## Solution

The solution, from the user's perspective.

## User Stories

A long, numbered list: `As a <actor>, I want a <feature>, so that <benefit>`. Cover the feature area extensively.

## Implementation Decisions

Modules to build or change, their interfaces, technical clarifications, architectural decisions, schema changes, API contracts, specific interactions — pulled from `docs/design.md` where it already answers these, not redesigned.

Do NOT include specific file paths or code snippets. Exception: a prototype snippet that encodes a decision more precisely than prose (state machine, reducer, schema, type shape) — inline it and note it came from a prototype.

## Testing Decisions

What makes a good test here (external behavior, not implementation details), which modules will be tested, and prior art for the tests in this codebase.

## Out of Scope

What this PRD deliberately does not cover (e.g. availability, abuse protection) so later tickets don't quietly try to cover it.

## Further Notes

Anything else, including open questions for Hayatu.

</spec-template>

4. Tell Hayatu it's ready to review. Once approved, move to `to-tickets`.
