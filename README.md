# deliberating-in-council

Agent Skill for structured multi-agent deliberation: independent passes,
cross-validation, ranked consensus, and a skill-agnostic decision package.

## Install

1. Copy this folder into your Agent Skills directory.
2. Keep the folder name aligned with frontmatter `name`: `deliberating-in-council`.
3. Open `SKILL.md`, pick Mode and Effort, then run the protocol.

## Use

Invoke with `/deliberating-in-council` (optional compact flags; see
`references/cli-flags.md`) or ask for a council / rada / deliberace / oponentura.

Runtime detail lives under `references/` and loads only as the mode matrix
directs. You do not need extra eval assets to run a council.

## Prior art

Builds on known multi-agent patterns (MoA, debate, CollabEval, LLM Council).
See `references/sources.md`. This package's contribution is the gated Mode ×
Effort protocol, decision package, and measurement-only path - not the idea of
a council itself.

## License

MIT - see `LICENSE`. Author: Jan Vilímek.
