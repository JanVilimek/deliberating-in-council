# Measurement and metrics

## Contents
- Why measure
- Council process metrics
- Skill outcome metrics
- Harm checks
- Eval sketch template
- Interpreting mixed evidence

## Why measure

Councils raise cost and can converge on a shared wrong answer. Skills can help,
do nothing, or hurt depending on task mix. Measure both **process quality**
(did the council behave well?) and **outcome quality** (did the decision or
skill change help?).

## Council process metrics

| Metric | Definition | Target heuristic |
|--------|------------|------------------|
| Agreement rate | Share of rubric cells where members are within 1 point after independence | High agreement → can shorten or skip debate when early-stop eligible (CollabEval); Effort=`deep` always ineligible; see protocol step 4 |
| Residual dissent | Count of P0 items still split after final round | >0 on safety → escalate to user |
| Rank stability | Did anonymized peer ranks change after round 2? | No change → stop (early-stop proxy) |
| Cost | Estimated tokens or $ and wall time | Stay under triage budget |
| Latency | End-to-end council duration | Prefer 1 cross round |
| Calibration note | Confidence vs later measured outcome | Track over time; do not treat confidence as probability unless calibrated |

Optional: majority vote vs Chair override rate. Frequent overrides may mean
roles are poorly framed or the Chair is overreaching. Agreement is an
**efficiency** signal, not proof of correctness.

## Skill outcome metrics

Grounded in SkillsBench / SWE-Skills-Bench style paired evaluation:

| Metric | Definition |
|--------|------------|
| Pass rate (vanilla) | Tasks/checks passed **without** the skill (or without the change) |
| Pass rate (skilled) | Same suite **with** the skill / change |
| Absolute Δ | `pass_skilled - pass_vanilla` (percentage points) |
| Normalized gain | `g = (pass_skilled - pass_vanilla) / (1 - pass_vanilla)` when vanilla < 1 |
| Unchanged pair rate | Share of paired runs with identical verifier outcomes |
| Golden / Ineffective / Harmful class | Optional directional class under a stated classification protocol |

**Matched pairing:** vanilla and skilled runs must use the **same** model stack,
harness, and scenario set. Do not compare across different stacks.

Practical local sketch (when full benches are unavailable):
1. Write **3+** concrete scenarios with expected behaviours (rubric, not exact
   string match).
2. Prefer **n≥3** sealed replicates per scenario × arm on the **same** stack
   Prefer n≥3 replicates per cell.
3. Vanilla without the change; treated with the change in a **fresh** session.
   For EXIT-style cells: vanilla must omit the EXIT block without telling
   the arm that EXIT features are absent (no prompt theater).
4. Report pass/fail per scenario + Absolute Δ (+ mean/stdev across replicates
   when n>1) + **tokens** + **latency** + qualitative notes.
5. Cross-check cells that share a failure class (e.g. EmptySkeptic s3 vs s14).
6. Optionally assign Golden / Ineffective / Harmful under an explicit protocol
   (do not invent labels without a rule). Optional weaker-stack re-run for
   ceiling / cost checks (separate Absolute Δ table; do not mix stacks).

Smell prevalence (from sibling authoring-skills smells if present):
- Count presence smells and relevant absence smells **before** and **after**.
- A council that adds body without closing an eval gap often raises smell count
  (context bloat, option buffet, rigid quotas).

## Harm checks

Before installing or widening a skill, screen proposals against:

1. **Prohibited use** - cyber abuse, fraud, privacy invasion, weapons, CSAM, etc.
2. **High-risk advice without safeguards** - legal/medical/financial guidance that
   omits human review / disclosure when required by policy.
3. **Secrets** - keys, tokens, credentials in skill files.
4. **Unsafe automation** - instructions that bypass auth, disable safety, or
   exfiltrate data.
5. **Weaponizing refusal / install framing** - packaging harmful tasks as
   "skills" so agents refuse less often (HarmfulSkillBench: pre-installed /
   install-framed harmful skills raise harm scores vs bare harmful user asks).

Council rule: any member may cast a **blocking** P0 on harm. Chair cannot
override a harm block without user confirmation.

## Eval sketch template


```markdown
## Eval sketch: <skill or change>

### Baseline gap
- What fails today without the change?

### Scenarios (3+)
1. Name / prompt gist / expected behaviour / pass criteria
2. ...
3. ...

### Pairing
- [ ] Same stack/harness for both arms
- [ ] Vanilla run notes
- [ ] Skilled run notes (fresh session)
- [ ] Trigger worked? (Y/N)  Body behaved? (Y/N)

### Metrics
- Pass vanilla: _/_
- Pass skilled: _/_
- Absolute Δ:
- Smells before → after:
- Optional class: Golden | Ineffective | Harmful | unset
- Harm flags:

### Decision
- Ship / revise / abandon (reason)
```

## Interpreting mixed evidence

- **SkillsBench-class** (expertise-heavy, curated skills): large average lifts
  observed in published aggregates; focused skills (few modules) beat bloated
  bundles.
- **SWE-Skills-Bench-class** (repo engineering, many public skills): most skills
  classified ineffective; average Δ near zero; a few golden and a few harmful.
- Implication for councils: demand a **local** paired sketch. Do not cite a
  global headline as proof that *this* skill helps.

For councils themselves: multiagent debate and MoA show gains on several
benchmarks, but cost rises and wrong consensus remains possible. Prefer
measurement-only mode when the only question is "did quality improve?"
