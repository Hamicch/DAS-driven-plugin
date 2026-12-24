# DAS-Driven Plugin

Skills plugin for the Design & Ship series.

`spec-flow` is a Claude Code plugin for Hayatu's spec-driven flow: conversation
to PRD, PRD to tickets, a spec per ticket with a gap check, then handoff to
implementer and reviewer agents. See [docs/flow.md](docs/flow.md).

## Install

Inside Claude Code:

```
/plugin marketplace add Hamicch/DAS-driven-plugin
/plugin install spec-flow@spec-flow-marketplace
```

Then run the steps in any project:

1. `/spec-flow:to-prd`
2. `/spec-flow:to-tickets`
3. `/spec-flow:ticket-spec`
4. `/spec-flow:handoff`

The flow writes to `docs/prd/` and `docs/tickets/` in the project you run it in,
and reads `docs/design.md` for the design.

## Credits

`to-prd` and `to-tickets` are adapted from
[Matt Pocock's skills](https://github.com/mattpocock/skills), MIT licensed. See
[NOTICE-mattpocock-skills.md](NOTICE-mattpocock-skills.md).
