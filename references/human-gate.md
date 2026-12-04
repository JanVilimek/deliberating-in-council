# Human consider gate (`+human`)

Optional pause after consensus (and after measurement/harm when those ran),
**before** applying edits or treating an approve-class lock as authority to act.
A human answers in plain language. The council continues only after that answer.

## When it fires

1. User launched with `+human` / `+human-gate`, **or**
2. Soft recommend (record if skipped): Frame has **both** `harm` and
   `irreversible ship` in safety-critical cells. Ask once to enable `+human`
   if the flag was omitted; do not silently invent a waiver.

Measurement-only: human gate fires after the metrics sheet, before ship /
revise / abandon is treated as executed.

## Reply modes

| Flag | Mode |
|------|------|
| `+human` (alone) | Binary: `approve` / `reject` |
| `+human -human-scale` | Scale **1-10** on **several questions** (default) |
| `+human -human-scale -q N` | Scale mode with **N** questions (clamp 2-7; default **4**) |

`-human-scale` implies `+human` if `+human` was omitted (record both).

## Binary shape (`+human` without scale)

```text
## For you to consider
- Decision: <one plain sentence>
- Council recommendation: <approve | approve-with-fixes | revise | abandon | defer>
- Why (1-2 sentences): <reason>
- If you approve: <what happens next>
- If you reject: <what happens instead>
- Risk: <harm / irreversible / none>
- P0 blocker: <one-liner or none>

Reply: approve | reject
(optional reason in quotes)
```

## Scale shape (`-human-scale`)

Ask **N** short questions (default 4). Each answer is an integer **1-10**
(1 = strongly disagree, 10 = strongly agree). One optional free-text line.

Default question set (Chair may retarget wording to the Frame; keep the
**ids** Q1-Q4 stable when using the default set):

```text
## For you to consider (1-10)
- Decision: <one sentence>
- Council recommendation: <verdict>
- If mean >= 7 and no Qi <= 3: <what the council will do>
- Otherwise: <stop apply / revise / ask again>

Score 1-10 (e.g. Q1:8 Q2:6 Q3:9 Q4:7):
- Q1 I understand what is being decided.
- Q2 I agree with the council recommendation.
- Q3 The risks look acceptable to me.
- Q4 I want the council to continue now (apply / lock).

Optional reason: "..."
```

Custom questions: allowed when Frame needs them. Still 2-7 items, each one
line, each with a stable id (`Q1`...). Record the exact prompts in the
decision package.

Do **not** bury this inside a long seat table. Print it first (or right after
Short advice). Then **stop** and wait.

## How the council continues

### Binary

| Human reply | Council continues |
|-------------|-------------------|
| `approve` | Resume Executor: apply agreed P0s if any; lock stated verdict; `Human gate: approved` (quoted) |
| `reject` | Do **not** apply. Prefer `revise` or advice-only; `Human gate: rejected` (quoted); ask once for new direction if needed |
| Unclear | Ask once. Do not guess |

### Scale (1-10)

Parse integers per `Qi`. Missing scores: ask once to fill. Non-integers: ask once.

| Rule | Continue as |
|------|-------------|
| **Mean >= 7** and **every Qi >= 4** and **Q4 >= 7** (when Q4 = continue/apply) | Same as `approve` |
| **Any Qi <= 3** or **Q4 <= 4** | Same as `reject` (do not apply) |
| Otherwise (middle band) | Do **not** apply yet. Ask **one** clarifying question, or offer binary approve/reject. Record `Human gate: pending-mid` with scores |

If the question set has no Q4 continue item, use: mean >= 7 and min >= 4 →
approve; min <= 3 → reject; else middle band.

Chair paraphrase of consent without a quote / without recorded scores fails
the gate (same rule as waivers).

## Who may confirm

Default confirmer = the user in the chat who launched the run (requester).

Stronger mode (`-human-other`): confirmer must be a **named** human who is
**not** the requester and **not** the Chair. If absent, `defer` until their
quoted line (and scores, if scale) appear.

Record in the decision package:

```text
- Human gate: off | pending | pending-mid | approved (quoted) | rejected (quoted)
- Human confirmer: requester | named-other:<name> | N/A
- Human scale: off | on (1-10, q=N)
- Human scores: Q1=.. Q2=.. ... | N/A
- Human mean: <n> | N/A
```

## Relation to ethics / ship authority

`+human` makes the package **advice until approve** (or until scale rules
pass). It does not by itself rewrite Decision gates in `SKILL.md`. Until a
measured gate edit lands, treat `+human` / `-human-scale` as the operational
human lock.
