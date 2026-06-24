# explain (a Claude Code skill)

A Claude Code skill that turns complex things (system architecture, technical
decisions, debug or review conclusions, what just happened) into a
self-contained, interactive HTML explanation, then serves it over a local HTTP
server to view in a browser.

Its core idea: diagnose the shape of the topic and who the reader is first, then
pick the right visual method, instead of blindly reusing the last template. The
skill is organized in three tiers (A: always do, B: almost always, C: choose by
topic).

## Demo

[Hermes architecture, explained](https://j0214ack.github.io/hermes-agent-explained/)

This page is the result of running `/explain` on the Hermes agent codebase. It
is the unedited output of the skill: a multi-page, single-file, self-contained
interactive explanation. A class-diagram main view plus a sequence view,
clickable boxes for detail, generated and verified against the source.

## Install

Copy the `skills/explain/` folder into your Claude Code skills directory:

- User scope: `~/.claude/skills/explain/`
- Project scope: `<your-project>/.claude/skills/explain/`

Then run `/explain`, or just describe what you want explained or visualized.

## Notes

- The skill body is written in Traditional Chinese. The generated output follows
  the user's language.
- Output is a single-file, self-contained HTML (no external CDN or libraries),
  verified against ground truth and screenshot-checked before delivery.
- The screenshot-verification step uses the chrome-devtools MCP tool. If you do
  not have it, skip that step.

## License

MIT. See [LICENSE](LICENSE).
