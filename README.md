# deliberating-in-council

Agent Skill for structured multi-agent deliberation: independent passes,
cross-validation, ranked consensus, and a skill-agnostic decision package.

## Install

1. Copy this folder into your Agent Skills directory.
2. Keep the folder name aligned with frontmatter `name`: `deliberating-in-council`.
3. Open `SKILL.md`, pick Mode and Effort, then run the protocol.

## Modes

| Mode | When to use |
|------|-------------|
| **full** (`-f`) | High-stakes ship, multi-member review panel, conflicting advice |
| **adversarial** (`-a`) | Stress-test one claim, PR, plan, or change (Proposer + Red) |
| **research** (`-R`) | Survey options, synthesize evidence, design an approach |
| **measurement-only** (`-M`) | Prove whether a change helped (paired vanilla vs treated; no roleplay seats) |

## Effort

| Effort | Flag | Notes |
|--------|------|--------|
| light | `-e light` | Minimum seats; early-stop allowed when eligible |
| standard | `-e standard` | Default |
| deep | `-e deep` | Heavier seating; early-stop forbidden |

High-stakes or safety-critical work: prefer `standard` or `deep`.

## Knobs (compact flags)

Full table: [`references/cli-flags.md`](references/cli-flags.md).

```text
/deliberating-in-council +inn +human -f -s 5 -r 10 -m same -e deep -measure -i -result compact

Should we ship this change on Monday?
```

| Flag | Meaning |
|------|---------|
| `-f` / `-a` / `-R` / `-M` | Mode (full / adversarial / research / measurement-only) |
| `-e light\|standard\|deep` | Effort |
| `-s N` (or `-n N`) | Member / seat count |
| `-r N` | Cross-validation rounds |
| `-m same\|auto\|diverse` | Model policy (`same` = fairness across seats) |
| `-c <id>` | Shared opaque council model id when using `same` |
| `-measure` / `-harm` / `-no-measure` | Measurement depth |
| `-full-rounds N` | Cap on approve-with-fixes re-entry (default 2) |
| `+inn` | Seat Innovator (option expansion / redesign Frames) |
| `+human` | Pause for human consider gate after consensus |
| `+web` / `+src` | Seat Scout for one open-web evidence pack |
| `-no-web` | Force Scout off |
| `-i` | Short advice block first |
| `-result compact` | Short printed handoff (gates still apply internally) |

Free text after flags is the Frame question.

## Suggested usage

**Ship / review panel (default path)**

```text
/deliberating-in-council -f -e standard -m same -i -result compact

Review this plan and say whether we can ship.
```

**Redesign / option space**

```text
/deliberating-in-council -f -e deep +inn -s 4 -m auto -i

Propose 2-4 architecture options for X and pick a Monday path.
```

**Stress-test one claim**

```text
/deliberating-in-council -a -e standard -i

Red-team this migration plan: what kills it?
```

**Research panel**

```text
/deliberating-in-council -R -e standard +web -i

What approaches exist for Y, and what should we try first?
```

**Prove a change helped**

```text
/deliberating-in-council -M -measure

Paired eval: does loading this skill improve outcomes on these scenarios?
```

**Human gate before acting**

```text
/deliberating-in-council -f +human -i -result compact

Recommend whether to merge; stop for my approve / reject.
```

You can also ask in natural language (`council`, `deliberation`,
`multi-agent review`, `panel`) without flags - the skill picks Mode and Effort
from the Frame.

## What you get

Every run ends with a **decision package**: verdict, keep-list, ranked
P0/P1/P2, challenge ledger (or exhausted), dissent, and at least one Monday
next-step row (Who / Does what / Path / Done when / First action today).

Protocol detail loads from `references/` only as the mode matrix directs.

## Prior art

Builds on known multi-agent patterns (MoA, debate, CollabEval, LLM Council).
See `references/sources.md`. This package's contribution is the gated Mode ×
Effort protocol, decision package, and measurement-only path - not the idea of
a council itself.

## License

MIT - see `LICENSE`. Author: Jan Vilímek.
