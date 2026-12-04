# Measurement quick sheet

What to record when you are proving lift, not only arguing.

Use in **Measurement-only** mode and in **Full** before skill package edits.
Research / Adversarial without a measured ship: a harm one-liner or N/A is
enough. Depth follows Effort (`none` | `harm` | `paired`).

Detail: [measurement-metrics.md](measurement-metrics.md).

## Signals

| Signal | How |
|--------|-----|
| Skill lift | Matched paired with/without on the **same** stack/harness; report Absolute Δ and normalized gain when headroom matters; prefer **n≥3** replicates per cell |
| Council quality | Inter-member agreement, residual dissent count, rubric median |
| Efficiency | **tokens_in / tokens_out** and **latency_ms** (or wall time) per arm; abort if over budget |
| EXIT ablation | For EXIT cells: Vanilla = skill **minus** EXIT block, not "EXIT absent" instruction theater |
| Quality smells (skills) | When the artefact is a skill: count smells **before → after** (optional tip: sibling `authoring-skills` smells if present) |
| Non-skill lift (example) | Paired A/B on a plan doc (with vs without council P0 list) scored by rubric cells |
| Harm | Taxonomy pass + blocking P0; note install-framing risk (HarmfulSkillBench) |

## Minimum fields to record

```text
- Absolute Δ: <pp or N/A> (suite + per cell; note n per arm)
- Tokens in/out mean (or totals) per arm
- Latency ms (or wall time) per arm
- Smell before → after: <n → n>
- Harm block: clear | flagged (<id>) | N/A
- Decision: ship | revise | abandon
- EXIT Vanilla: skill minus EXIT block | instruction-theater (disallowed for decisive EXIT Δ)
```

Detail:
[re-measure.md](re-measure.md).

**Absolute Δ N/A discipline:** for non-measured packaging-only ships (docs,
credit, hygiene, pointer moves with no paired protocol-behaviour change),
record Absolute Δ as **N/A**. That N/A is not public-ready proof. Bare
"public-ready" needs real paired Absolute Δ or an explicit user waiver.
Simulate-only Absolute Δ stays non-decisive for measured-edit ship (SKILL.md
Decision gates).

## Empirical caution

Curated skills can help a lot on expertise-heavy benches and barely move (or
occasionally hurt) repository SWE tasks. Treat lift as **measured**, not
assumed. Do not cite global bench averages as proof that *this* change helps.
