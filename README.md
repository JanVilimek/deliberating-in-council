# deliberating-in-council

One confident answer hides the disagreement you needed to see.

This skill runs a council for a contested call: strategy, research, a plan, or
a ship decision. Seats answer on their own, then challenge each other. You get
a decision package with a keep-list, ranked actions, and any dissent left
visible.

Use it when being wrong is expensive. Skip it for a typo or a one-owner fact.

## Install

Drop this folder into your Agent Skills directory. The folder name must match
`deliberating-in-council`. Open `SKILL.md` and go.

## How to run it

Pick a mode and an effort, then state the question. Flags are optional.

```text
/deliberating-in-council -f -e standard -m same -i -result compact

Should we build this, buy it, or leave it?
```

| You want | Try |
|----------|-----|
| Full council | `-f` |
| Tear one claim apart | `-a` |
| Map options | `-R` |
| Invent options | `+inn` |
| Check whether a change helped | `-M` |
| Heavier or lighter | `-e deep` or `-e light` |
| Same model for every seat | `-m same` |
| More or fewer seats | `-s 4` |
| Short answer first | `-i` and `-result compact` |
| You approve before action | `+human` |
| One web pack first | `+web` |

Full flag sheet: [`references/cli-flags.md`](references/cli-flags.md).

## Recipes

**Tradeoff**

```text
/deliberating-in-council -f -e standard -m same -i -result compact

Hire, buy, or build for X? What do we keep either way?
```

**Red team a plan**

```text
/deliberating-in-council -a -e standard -i

What breaks this plan if we are wrong?
```

## License

MIT.
