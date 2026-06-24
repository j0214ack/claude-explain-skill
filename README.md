# Better human decisions (Claude Code skills)

A small collection of Claude Code skills for keeping a human in the loop and
making better decisions when you build with AI agents.

- **frame-decision**: before you implement an architecture or boundary decision,
  frame it well. Diverge, question premises, weigh against clear value criteria
  (simple is not easy), and escalate to the human so they can rule on it without
  a single follow-up.
- **review-decision**: once a decision or spec exists, spin a strong-model
  adversarial reviewer to pressure-test it at the decision level (problem fit,
  simpler solution, scope, architecture, alternatives, risk).
- **explain**: turn complex things into a self-contained, interactive HTML
  explanation, so the human can actually see what is going on and decide.

Together: frame (before) then build then review (after), with explain to
understand and communicate throughout.

## Demo

[Hermes architecture, explained](https://j0214ack.github.io/hermes-agent-explained/)
(the output of running `/explain` on a real codebase)

## Install

Copy any skill folder under `skills/` into your Claude Code skills directory:

- User scope: `~/.claude/skills/<skill>/`
- Project scope: `<your-project>/.claude/skills/<skill>/`

Then invoke with `/<skill>`, or just describe what you want.

## Notes

- The skill bodies are written in Traditional Chinese. The work itself adapts to
  the user's language.
- Each skill abstracts the author's personal workflow into a universal core,
  with a "how I wire it" worked-example section at the bottom that you can
  replace with your own setup.

## License

MIT. See [LICENSE](LICENSE).
