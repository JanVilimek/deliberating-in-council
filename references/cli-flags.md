# Compact launch flags (chat / CLI-shaped)

Parse these when the user invokes this skill with short flags. Expand into
canonical Frame knobs before Triage. Unknown flags: ask once, do not invent.

**Dash rule:** one ASCII hyphen only (`-measure`). Do not require GNU-style
double hyphens. If the user types `--measure`, treat it as an alias of
`-measure`.

## Canonical example

```text
/deliberating-in-council +inn +human -f -s 5 -r 10 -m same -e deep -measure -i -result compact

Evaluate the ethics of this council method.
```

Expands to: Innovator seated, human consider gate on, Mode=full, members=5,
rounds=10, models=same, Effort=deep, measurement=paired, short advice on,
report shape compact. Free text after flags = Frame question.

## Mode (pick one; required unless Frame already set)

| Short | Long | Mode |
|-------|------|------|
| `-f` | `-full` | full |
| `-a` | `-adv` / `-adversarial` | adversarial |
| `-R` | `-research` | research |
| `-M` | `-measurement-only` | measurement-only |

If several mode flags appear, last wins. Prefer asking once if two conflict
without a clear last-token order.

## Effort

| Short | Long | Effort |
|-------|------|--------|
| `-e light` | `-effort light` | light |
| `-e standard` | `-effort standard` | standard (default if omitted) |
| `-e deep` | `-effort deep` | deep |

Also accept `-e=deep` and `-effort=deep`.

## Knobs

| Short | Long | Maps to |
|-------|------|---------|
| `-s N` | `-seats N` | `members=N` (preferred short for seat count) |
| `-n N` | `-members N` | `members=N` (alias of `-s`) |
| `-r N` | `-rounds N` | `rounds=N` |
| `-m same\|auto\|diverse` | `-models ...` | `models=` |
| `-c <id>` | `-council-model <id>` | `council_model=<opaque>` |
| `-families N` | | `families=minN` |
| `-full-rounds N` | | `full_rounds=N` (default 2, max 3) |
| `-measure` | `-measurement paired` | `measurement=paired` |
| `-harm` | `-measurement harm` | `measurement=harm` |
| `-no-measure` | `-measurement none` | `measurement=none` |

## Output shape (what the human sees)

| Short | Long | Effect |
|-------|------|--------|
| `-i` | `-advice` / `-tl;dr` | Emit a **short recommendation** block first (3-7 lines, plain language: what it means for me, what I must do or not do). Full decision package still exists after it unless `-result compact` alone. |
| `-result compact` | `-result short` | Prefer short handoff: verdict + short advice + P0 one-liners + one Monday row. Skip long seat tables unless the user asks. |
| `-result full` | | Default when omitted: full report template (seats, ledger, package). |

`-i` and `-result compact` stack: lead with the short advice, then a compact
package (no multi-page seat narrative).

Always keep an internal full decision package for gates. Compact only changes
**what is printed to the user**, not whether gates must be met.

### Short advice block shape (when `-i` or `-result compact`)

```text
## Short advice
- Verdict: <approve | approve-with-fixes | revise | abandon | defer>
- In one sentence: <what this means for the user>
- Do now: <one concrete action, or "nothing - leave files alone">
- Do not: <one concrete abstain>
- Blocker (if any): <P0 one-liner or none>
```

## Roles / seating shortcuts

| Short | Long | Effect |
|-------|------|--------|
| `+inn` | `+innovate` | Seat Innovator; Frame treated as option-expansion / redesign |
| `-inn` | `-innovate` | Alias for `+inn` / `+innovate` (accepted; prefer `+`) |
| `-no-inn` | `-no-innovate` | Innovator N/A (incremental-fix seating rules apply) |
| `+human` | `+human-gate` | Pause after consensus; show **Ke zvážení**; wait for human reply. Detail: [human-gate.md](human-gate.md) |
| `-human-scale` | | Likert **1-10** on several questions (implies `+human`). Default 4 questions |
| `-q N` | | With `-human-scale`: number of questions (2-7, default 4) |
| `-human-other` | | Confirmer must be a named human who is not the requester and not the Chair |
| `-no-human` | | Explicitly skip human gate (record in package; still ask once if both harm + irreversible ship are in play) |
| `+web` | `+src` | Seat one Scout. Same seat. Frame enrichment before independence. Outside `members=N`. |
| `-no-web` | | Never seat Scout. Beats `+web`, `+src`, and a quoted open-web ask. |

`+` means enable (`+inn`, `+human`, `+web`); `-` stays for mode/knob flags and opt-out.
`+inn` / `+innovate` do **not** bypass Mode×Effort Innovator gates when Mode
forbids Innovator (Measurement-only / Adversarial). On those modes, record
`Innovator waiver` only if the user **quotes** a seating override; else ignore
`+inn` with a one-line note in the decision package.

`+web` / `+src` seat one Scout (Frame enrichment, not a member). Do not count
Scout inside `-s N`. Measurement-only ignores `+web` and `+src` (record Scout
N/A, one-line note). `-no-web` beats `+web`, `+src`, and a quoted open-web
ask. A quoted ask is verbatim user text in the Frame, not a Chair paraphrase.
Bare flags, no value. Seating detail: SKILL.md Scout seating.

## Ordering

Flags may appear in any order after the skill name. Values bind to the nearest
preceding flag (`-s 5`, `-r 10`, `-m same`, `-e deep`, `-result compact`).
Bare booleans (`+inn`, `+human`, `+web`, `+src`, `-no-web`, `-f`, `-measure`, `-i`) take no value. Free
text after flags is the Frame question / brief.

## Record in Frame / decision package

Always expand flags into the long knob line, e.g.:

```text
Knobs: members=5 | rounds=10 | full_rounds=2 | measurement=paired | models=same | council_model=<opaque> | none
Innovator: seated   # from +inn
Scout: seated | N/A; evidence pack: attached | insufficient | N/A   # +web / +src seats; -no-web forces Scout N/A and evidence pack N/A
Effort: deep
Mode: full
Output: short-advice=yes | result=compact
```

Do not leave only the short-flag string as the sole record.
