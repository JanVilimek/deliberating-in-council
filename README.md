# deliberating-in-council

One confident answer from a single pass feels fast. It also hides the fight
you needed to see.

This skill runs a real council for **any contested call**: product strategy,
research tradeoffs, policy, architecture, a plan you do not trust yet, or yes,
whether to ship. Seats answer blind, then challenge each other. You get a
decision package with keep-list, ranked actions, and dissent left on the
record. Not a vibe check. Not five personas agreeing with themselves in one
reply.

Use it when being wrong is expensive. Skip it for typos and one-owner facts.

## Install

Drop this folder into your Agent Skills directory. Folder name must match
`deliberating-in-council`. Open `SKILL.md` and go.

## How to call it

Natural language works (`council`, `deliberation`, `panel review`). Flags give
you dials when you already know the shape of the fight:

```text
/deliberating-in-council -f -e standard -m same -i -result compact

Should we enter this market, partner, or stay out?
```

| You want | Try |
|----------|-----|
| Full multi-seat council | `-f` (full) |
| Tear one claim apart | `-a` (adversarial) |
| Map options / evidence | `-R` (research), add `+inn` to invent options |
| Prove a change helped | `-M -measure` (paired eval, no theater seats) |
| Heavier / lighter | `-e deep` or `-e light` (default `standard`) |
| Fair seats, same model | `-m same` |
| More / fewer people | `-s 4` |
| Short answer up front | `-i` and/or `-result compact` |
| You approve before action | `+human` |
| One web evidence pack first | `+web` |

Full flag sheet: [`references/cli-flags.md`](references/cli-flags.md).

## Recipes

**Strategy / tradeoff**

```text
/deliberating-in-council -f -e standard -m same -i -result compact

Hire, buy, or build for X? What do we keep either way?
```

**Research panel**

```text
/deliberating-in-council -R -e standard +web -i

What approaches exist for Y, where do they conflict, and what should we try first?
```

**Red team a claim or plan**

```text
/deliberating-in-council -a -e standard -i

What breaks this argument (or this migration) if we are wrong?
```

**Options before you lock a design**

```text
/deliberating-in-council -f -e deep +inn -s 4 -i

Give me 2-4 real options for X and a clear next step.
```

**Ship is one mode among others**

```text
/deliberating-in-council -f -e standard -i -result compact

Review this release plan. Ship, fix-then-ship, or stop?
```

**Pause for a human**

```text
/deliberating-in-council -f +human -i -result compact

Recommend a path. Stop for my approve / reject before anything is applied.
```

## What lands on your desk

A **decision package**: verdict, what to keep, P0/P1/P2, challenge ledger (or
an honest "nothing left to attack"), dissent, and one concrete next-step row -
who does what, where, done when, first action today.

That handoff is for whoever acts next. Shipping code is one case. So is
changing a policy, picking a vendor, or killing a project.

Detail files under `references/` load only when the mode needs them.

## Honesty note

Council patterns are not new (MoA, debate, CollabEval, LLM Council - see
`references/sources.md`). What you are installing is the gated protocol:
modes, effort, fail-closed decision rules, and a handoff built for the next
person who has to act - whatever the domain.

## License

MIT. Author: Jan Vilímek.
