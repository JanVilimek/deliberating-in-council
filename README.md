# deliberating-in-council

One confident answer from a single pass feels fast. It also hides the fight
you needed to see.

This skill runs a real council: seats answer blind, then challenge each other,
then you get a decision you can hand to Monday - keep-list, ranked fixes,
dissent left on the record. Not a vibe check. Not five personas agreeing with
themselves in one reply.

Use it when the call is expensive: ship or wait, redesign or patch, migrate or
don't. Skip it for typos and one-owner facts.

## Install

Drop this folder into your Agent Skills directory. Folder name must match
`deliberating-in-council`. Open `SKILL.md` and go.

## How to call it

Natural language works (`council`, `deliberation`, `panel review`). Flags give
you dials when you already know the shape of the fight:

```text
/deliberating-in-council -f -e standard -m same -i -result compact

Can we ship this plan on Monday?
```

| You want | Try |
|----------|-----|
| Full ship review | `-f` (full) |
| Tear one claim apart | `-a` (adversarial) |
| Map the option space | `-R` (research), add `+inn` if you want options invented |
| Prove a change helped | `-M -measure` (paired eval, no theater seats) |
| Heavier / lighter | `-e deep` or `-e light` (default `standard`) |
| Fair seats, same model | `-m same` |
| More / fewer people | `-s 4` |
| Short answer up front | `-i` and/or `-result compact` |
| You approve before action | `+human` |
| One web evidence pack first | `+web` |

Full flag sheet: [`references/cli-flags.md`](references/cli-flags.md).

## Recipes

**Ship call**

```text
/deliberating-in-council -f -e standard -m same -i -result compact

Review this plan. Ship, fix-then-ship, or stop?
```

**Options before you lock a design**

```text
/deliberating-in-council -f -e deep +inn -s 4 -i

Give me 2-4 real options for X and a Monday path.
```

**Red team**

```text
/deliberating-in-council -a -e standard -i

What breaks this migration if we are wrong?
```

**Research with the open web**

```text
/deliberating-in-council -R -e standard +web -i

What approaches exist for Y, and what should we try first?
```

**Pause for a human**

```text
/deliberating-in-council -f +human -i -result compact

Recommend merge or not. Stop for my approve / reject.
```

## What lands on your desk

A **decision package**: verdict, what to keep, P0/P1/P2, challenge ledger (or
an honest "nothing left to attack"), dissent, and one concrete Monday row -
who does what, where, done when, first action today.

Detail files under `references/` load only when the mode needs them.

## Honesty note

Council patterns are not new (MoA, debate, CollabEval, LLM Council - see
`references/sources.md`). What you are installing is the gated protocol:
modes, effort, fail-closed ship rules, and a handoff built for the next
person who has to act.

## License

MIT. Author: Jan Vilímek.
