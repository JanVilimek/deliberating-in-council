# Anti-patterns

Ways councils quietly lie to themselves. Read at **Consensus** before locking
P0, and again on the ship checklist.

## Contents
- Process failures
- Synthesis failures
- Skill-specific failures
- Measurement theater

Full and Adversarial open this by default. Research opens on demand.
Measurement-only needs the Measurement theater table.

## Process failures

| Anti-pattern | Why it hurts | Do instead |
|--------------|--------------|------------|
| Shared draft first | Anchoring; fake diversity | Independent passes sealed first |
| Named vendors in peer review | Brand favoritism | Anonymize as A/B/C |
| Fixed A→B→C order for every reviewer | Position bias | Shuffle anonymized peer order per reviewer |
| Unbounded debate rounds | Cost explosion; context thrash | Default cross-round cap is 2. If `rounds=R` is set, that cap wins. Still stop when ranks stop changing. Effort=`deep` forbids agreement early-stop |
| Ten theatrical roles | Token waste; diluted signal | 2-4 roles with distinct jobs; Innovator optional only per seating rules |
| Council for typos | Latency without upside | Single edit; skip this skill |
| Parallel members reading each other mid-pass | Contaminates independence | Strict seal until cross-validation |
| Accidental same-model when diversity is available and MoA was the goal | Correlated blind spots sold as multi-model | Prefer diverse under `models=auto\|diverse`; intentional fairness (`models=same` + optional opaque `council_model`) is valid - label Models actual `same`, not diverse |
| Multi-model theater | Fake diversity; false independence claims; binding `models=` without honest seals | Label Models actual honestly (`diverse\|same-fallback\|same\|models-waiver documented`); never claim diverse on one stack / ignore Models actual; soft fallback when diverse unavailable - do not abort; no vendor slug lock in skill body; opaque `council_model` / `seat_models` stay Frame/package only |
| Members theater | Inflated `members=N` without sealed independence or distinct jobs | Launch-first `members=N` must still meet Mode×Effort floors + Council independence; no decorative cast of ten |
| Council-model brand lock | Opaque id drifts into skill-body brand/slug tables | Keep `council_model=<opaque>` in Frame/package only; never paste vendor brands into skill body |
| Effort unset | Ambiguous budget; silent under/over-spend | Pick light\|standard\|deep with Mode before Frame; record knobs |
| Knobs stripping required Skeptic/clash | Undermines Effort/mode/Stake floors | Knobs cannot remove Skeptic/clash without explicit user waiver in package |
| Skeptic with no ledger | Fake challenge; empty "looks fine" | ≥3 ledger bullets (evidence paths; ≥1 P0/P1) or `challenge: exhausted` with why |
| ≥1-only early-stop ledger escape | Fake challenge under early-stop | Early-stop ledger still ≥3 or `challenge: exhausted` |
| Early-stop that skipped clash on deep/safety | Misses fatal flaws on contested ship | Deep always ineligible; safety contested / unresolved P0 ineligible; standard+contested needs sidecar or ineligible (canonical locus: protocol step 4) |
| Undeclared safety-critical cells | Soft median buries harm/legal/auth | Frame declares safety cells or `"none"` before independence |
| Innovator theater (decorative options / wrong mode) | Token waste; diluted signal; cast creep | Seat only per Mode×Effort; option ledger 2-4 + falsification hooks or exhausted; never Adversarial / Measurement-only / incremental-fix Full unless explicit user waiver documented in the decision package |
| Placeholder Monday next steps | Gates pass on empty execution | Real Who / Does what / Path / Done when / First action today (≥1 row); Done-when observable (verified at Path by read/grep/diff), not mere five-field presence; Absolute Δ N/A is not Done-when |
| Skill-routing as only next step | Hand-waves execution; no Monday path | Who / Does what / Path / Done when / First action today; Done-when observable at Path (read/grep/diff); Absolute Δ N/A banned as Done-when |
| Median that buried Skeptic on risk cell | Soft majority overrides harm/legal/auth | Use `min(Skeptic, median)` or risk-weighted on safety-critical cells |
| Simulated eval treated as ship proof | Fake lift; ships unmeasured change | Label simulate runs non-decisive; block approve / approve-with-fixes without real paired or user waiver |
| Approve-with-fixes loop | Endless Full redesigns; defer has exit AWF does not; contested amplifier | Post-fix re-triage fail-close (no default Full redesign); `full_rounds=N` (default 2, max 3) counts **cumulative** AWF on artefact path set across **every Mode**; defer/revise/escalate/Measurement-only do not reset; Ship-loop re-entry exit; ban sole next step "re-run Full"; record Full rounds used + Post-fix exit; Fix class required on AWF |
| AWF EXIT theater (fake approve / force-approve / Δ stamp) | Ships without clearing blockers; Chair force-approve; Absolute Δ N/A sold as loop-closed | Forbid Chair force-approve EXIT; N+1 cannot be silent approve; Absolute Δ N/A ≠ loop-closed Done-when; Measurement-only breaker is real paired not rubber-stamp; packaging hygiene stop ≠ Absolute Δ unlock; do not market EXIT grammar as measured loop-stop |
| Spine remint theater | Mode/title rename or prior-id churn resets full_rounds / ship-loop | Counter identity = artefact path set; inherit Full rounds used via prior id (id churn does not zero); Mode/title-only drift does not remint without quoted waiver |
| Chair-forged waiver | Checkbox `waiver documented` without user text reconstitutes unbounded ceremony | Waiver valid only when package **quotes** Frame/user text; Chair paraphrase fails; severity `waived` without quote stays still-P0 |
| Severity invent / downgrade | Relabel P0 as P1 to dodge gates; invent ids | Severity-id continuity: prior ship-blocker ids → fixed\|still-P0\|waived; no silent downgrade; waived needs quoted user waiver |
| Fake regression re-entry | Packaging hygiene sold as new safety/regression P0 | Regression re-entry needs observable Path evidence; packaging hygiene ≠ regression |
| Web theater | Snippet, title, or unopened URL treated as a source; a thin pack names a web winner | Each row is a claim plus a URL opened this run; same host counts as one source unless the pack states a separate investigation; under two independent fetched sources, insufficient and no web winner; the pack is not the external verifier; Chair must not use the pack to overrule the median |
| Always-on Scout | Fetch on a local audit, on Measurement-only, or against `-no-web`; Stake or an inferred external fact auto-seats | Default off; seat only on `+web` / `+src` or a verbatim quoted open-web ask; `-no-web` wins; sealed members do not fetch |
| Scout sibling paste | Pasting `multi-source-web-analysis` body into this package, or blocking the council when that folder is absent | Soft-tip if the folder is present (its own measured Claim; do not paste body or Absolute Δ). Soft-fail / N/A if absent; local Scout rules still apply. Never the only next step |
| Scout field drift | Recording `Scout: seated` without the evidence-pack enum, or a different enum in the template, protocol, checklist, or flag record | One field everywhere: `Scout: seated \| N/A; evidence pack: attached \| insufficient \| N/A` |

## Synthesis failures

| Anti-pattern | Why it hurts | Do instead |
|--------------|--------------|------------|
| Fake unanimity | Hides risk | Explicit dissent section |
| Delete-first rewrite | Loses working structure | Keep-list + ADD bias |
| Average of contradictions | Unusable mush | Rank P0/P1/P2; pick or escalate |
| Chair as first author | Skips independence | Chair only after peer round (or documented early-stop) |
| Confidence as calibrated probability | Overtrust | Treat confidence as ordinal unless measured |
| Agreement = correctness / majority conformity | Wrong consensus; silenced grounded minority | Treat agreement as efficiency signal; Chair may privilege grounded minority + external verifier (arXiv:2511.07784, 2509.05396; Du wrong-consensus) |

Wrong consensus is a known failure of multiagent debate: agents can agree
confidently on an incorrect answer. Prefer an external check (tests, rubric
against ground truth, human) on high-stakes P0 claims when available.

## Skill-package failures (optional specialization only)

These apply when the artefact happens to be a skill package. They are not the
default spine of this council skill.

| Anti-pattern | Why it hurts | Do instead |
|--------------|--------------|------------|
| Council invents a mega-manual | Context bloat; SkillsBench favors focused packs | Eval gap first; minimal instructions |
| Create despite overlap | Duplicate triggers | Scan existing skills; Improve instead |
| Ignoring harm P0 | Weaponized or unsafe skills | Blocking harm vote → user gate |
| Embedding sibling skill bodies | Token waste; drift | Link optionally; never paste bodies |
| Hard-wiring handoff → authoring-skills | Wrong default; skill-routes every task | Emit decision package; sibling authoring tip only if present and asked |
| Solo skill audit routed here | Extra ceremony for one reviewer | Solo skill audit → sibling `authoring-skills` Audit if present; multi-member panel (any topic) → this skill |
| Forcing a fixed author email on every consumer | Binds all users to one identity | Consumer/org git identity by default; package credit ≠ consumer identity |
| Missing challenge ledger on approve | Fake challenge; gates pass without attack trail | Ledger owner Skeptic/Red or Chair fallback; missing fails approve / approve-with-fixes |
| Vendor brand names in skill text | Non-portable skills | Vendor-neutral wording |

## Measurement theater

| Anti-pattern | Why it hurts | Do instead |
|--------------|--------------|------------|
| Citing global bench averages as local proof | Mixes task distributions | Paired sketch on *this* change |
| Unpaired before/after anecdotes | Confounds model/harness drift | Matched with/without on same stack |
| Exact string-match "evals" | Brittle false fails | Behavioural rubrics |
| Ignoring harmful/ineffective class | Ships skills that hurt | Track Δ and smell delta; optional Golden/Ineffective/Harmful |
| Full paired suite in Research with no measured ship | Cost without decision value | Harm one-liner or N/A per mode matrix |
| Endless councils without a metric | Process as cargo cult | Measurement-only mode or stop |

If the user only needs numbers, switch to **measurement-only** and skip roleplay.
