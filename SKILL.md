---
name: deliberating-in-council
description: >-
  Runs multi-agent councils (independent passes, anonymized peer review, ranked
  consensus) for high-stakes contested work. Use when the user asks for a council,
  deliberation, multi-agent review, triangulation, Delphi-like rounds, oponentura rady,
  rada agentu, deliberace, panel oponentury, measuring whether a change helped, or
  invokes /deliberating-in-council or +inn. Not for solo single-reviewer audits of one skill
  package - those stay in sibling authoring-skills Audit when that sibling is present
  and the artefact is a skill; if the sibling is absent, this council still runs.
license: MIT
---

# Deliberating in Council

Run structured multi-perspective deliberation instead of a single-pass opinion.
Works for **any user** and **any** contested task (decisions, reviews, plans,
tradeoffs, research, ship calls), not only skill packages and not tied to one
person or org. Default protocol: **independent first, then cross-validate, then
ranked consensus** (ADD over delete; always emit a keep-list).

**Hard rules (universal):**
1. Dash ban (package-maintainer scope): No em dash (U+2014) or en dash
   (U+2013) in edits to *this* skill package text. Prefer ASCII hyphen `-` or
   rephrase. Do not impose this as law on all consumer artefacts unless the
   consumer chooses the same rule.
2. Vendor-neutral skill text. No IDE/agent product brand names.
3. Prefer ADD/refine over delete. Never propose ripping working sections without
   cause. Always output a **keep-list**.
4. Decision package is a skill-agnostic handoff for whoever executes next
   (human or agent). Do **not** hard-wire handoff to a specific skill.

**Optional specialization tip (sibling if present):** If the artefact is a skill
package and the user wants agreed edits applied, they *may* use sibling
`authoring-skills/` when that peer folder exists (Improve / Audit / Quick
fix) - **never required**. Soft-fail / N/A if absent; council still runs.
Solo skill audit / oponentura (one reviewer) → sibling Audit when present.
Multi-member rada / panel oponentury on any topic → this skill.

Load detail only when needed (also see mode-scoped matrix below):
- Protocol detail: [references/council-protocol.md](references/council-protocol.md)
- Compact launch flags: [references/cli-flags.md](references/cli-flags.md)
- Scout detail: [references/scout.md](references/scout.md)
- Ship checklist: [references/ship-checklist.md](references/ship-checklist.md)
- Human consider gate (`+human`): [references/human-gate.md](references/human-gate.md)
- Metrics: [references/measurement-metrics.md](references/measurement-metrics.md)
- Anti-patterns: [references/anti-patterns.md](references/anti-patterns.md)
- When not to use: [references/when-not-to-use.md](references/when-not-to-use.md)
- Report template: [references/output-template.md](references/output-template.md)
- Measurement quick sheet: [references/measurement-quick-sheet.md](references/measurement-quick-sheet.md)

## When not to use (summary)

Skip the council for typos, single-fact lookups, one clear owner decision, or
when latency/cost budget forbids multi-pass work. Full gates:
[when-not-to-use.md](references/when-not-to-use.md).

## Mode select (do this first)

| Mode | When | Members | Path |
|------|------|---------|------|
| **Research panel** | Survey options, synthesize evidence, design an approach/eval | 3 roles (Analyst, Skeptic, Executor) | Independent → peer notes → chair synthesis |
| **Adversarial pair** | Stress-test a claim, PR, plan, or change | 2 (Proposer + Red team) | Independent → clash → keep/fix ranked list |
| **Full council** | High-stakes ship, multi-member oponentura, conflicting advice | 3+ (diverse roles or models) | Full 7-step protocol below |
| **Measurement-only** | Prove whether a change helped | N/A as deliberators | Real paired procedure (no roleplay); see steps below |

### Effort select (pick with Mode, before Frame)

Canonical labels: `light` | `standard` | `deep`. Default: **standard**.

| Effort | Members | Cross rounds | Measurement depth | Early-stop eligibility |
|--------|---------|--------------|-------------------|------------------------|
| **light** | Mode minimum | 0-1; prefer early-stop when eligible | `none` or harm one-liner / N/A (unless Measurement-only) | Allowed if non-safety + within-1 |
| **standard** (default) | Mode default | 1 (max 2) | `harm` + light agreement/cost; `paired` only if shipping measured edits | Per protocol step-4 gates; contested ship → ineligible **or** mandatory red-team sidecar (ledger ≥3) |
| **deep** | Full 4-5, or mode default +1 diverse family; Skeptic required | 1-2 | No skip of clash/Skeptic; full paired sketch if measured ship, else agreement + residual risk + cost | **Always Forbidden / ineligible** (any topic) |

Canonical early-stop eligibility locus: **protocol / SKILL step 4** (wins over
older footnotes elsewhere). Effort=`deep` → early-stop always ineligible.

**Contested ship (operational test):** Treat as contested when any of:
(1) Frame Stake=`high`; (2) safety-critical risk cells ≠ `"none"`;
(3) ≥2 members disagree on ship class (`approve` vs `approve-with-fixes`
alone trips this; also approve-class vs `revise`); (4) user asked oponentura /
rada / panel on a ship decision. Else treat as uncontested for early-stop /
sidecar gates.

Worked example for (3): A=`approve`, B=`approve-with-fixes` → contested ship
even if Stake is medium and safety cells are `"none"`. Adding C=`revise`
beside split approve-class votes also trips (3). Future measured public-ready
claims need paired consumer scenarios + Absolute Δ (or user waiver) - not a
packaging-only ship.

**Knobs override** (when set, override Effort row defaults): `members=N`,
`rounds=R`, `full_rounds=N` (default **2**; orthogonal to `rounds=R`),
`measurement=none|harm|paired`, `models=auto|diverse|same` (default `auto`),
`families=minN` (binds `auto` and `diverse`; default `min2` if unset;
`models=same` ignores it), optional `council_model=<opaque>` (shared harness
id when `models=same` or auto/diverse same-fallback).
`rounds=R` caps **within-run** cross-validation. `full_rounds=N` caps
**cumulative AWF re-entry** on the same ship-unit spine across **every Mode**
(including Research; approve-with-fixes streak / Post-fix re-triage).
Counter identity = **artefact path set** (canonical roots). Inherit
`Full rounds used` through Prior decision-package id - a new, swapped, or
omitted id does **not** zero the count. Defer / revise / escalate /
Measurement-only do **not** reset the counter. `N` is a finite integer
(default **2**, knob max **3**); unknown / slang `waived` → default 2 unless
an explicit **quoted** user waiver is recorded. Knobs **cannot** remove
required Skeptic/clash for Effort/mode/Stake without an explicit **quoted**
user waiver in the decision package.

**Compact flags (preferred chat launch):** expand CLI-shaped tokens via
[references/cli-flags.md](references/cli-flags.md) into knobs before Triage.
Record the expanded knobs. `+inn` seats Innovator. `+human` prints
**Ke zvážení** and stops for a reply. `-no-web` beats `+web`. Example:
`/deliberating-in-council +inn` is Full, standard, Innovator seated.

**Model knobs (policy / honesty, not host spawn):**

| Knob / field | Operability |
|--------------|-------------|
| `models=auto` | Prefer diverse when ≥`families=minN` (default 2) independent proposer families are available; else same-model roles and record `Models actual` as `same` or `same-fallback`. Optional `council_model` when falling back to same. |
| `models=diverse` | Prefer multi-family proposers; count families among independent proposers **not** Chair. If the harness lacks enough families, do **not** abort: fallback to same-model roles, record `Models actual`, keep going. Optional `council_model` on same-fallback. |
| `models=same` | **Fairness mode:** force one shared model for all actors so seats have equal capability/knowledge (`families=minN` not in force). Recommended when comparable role strength matters more than MoA diversity. Opt into `models=diverse` (or leave `auto`) when multi-family lift is the goal. |
| `council_model=<opaque>` | Optional shared harness id stated at launch when `models=same` or when auto/diverse falls back to same. Record in Frame / decision package as opaque id only - never brand or slug tables in skill body. Distinct from per-seat `seat_models`. |
| `families=minN` | Minimum distinct proposer families for `auto` and `diverse` (default 2). Not in force under `models=same`. |
| `Models actual` | Record in the decision package: `diverse \| same-fallback \| same \| models-waiver documented`. |
| Soft rules | Do not invent families the harness lacks. No vendor brands or model slug tables in skill body. Optional opaque `council_model` (shared) and `seat_models` (role→harness id map) live in Frame / decision package only. Measurement pairing stays orthogonal to member `models=` settings. Diversity claims must match independence (see anti-pattern Multi-model theater). Intentional fairness (`models=same`) is not theater. |

**Stake → Effort floor:** high Stake → Effort ≥ `standard`. Contested ship or
safety-critical cells → `deep` recommended; cannot use `light` without an
explicit user waiver documented in the decision package.

**Triage rule:** pick **Mode AND Effort** before Frame. At launch, treat
**`members=N` + model policy** (`models=` + optional `council_model=<opaque>`)
as first-class knobs (state or infer before independence). Record Effort and
all knobs (including Models actual + Council model when set) in the decision
package.

Anti-rationalization: do not invent excuses to skip independent passes or the
keep-list. If blocked (missing artefact, no rubric), stop and ask once.

### Mode-scoped load matrix

Open only what the selected mode needs; do not prefetch every reference.

| Mode | Open these | Skip unless blocked |
|------|------------|---------------------|
| **Research** | council-protocol (Frame + roles); when-not-to-use; sources if citing; output-template | Full measurement-metrics; anti-patterns deep dive |
| **Adversarial** | council-protocol (clash path); anti-patterns (process + synthesis); when-not-to-use; output-template | measurement-metrics beyond harm one-liner; sources catalog |
| **Full** | council-protocol; anti-patterns; measurement-metrics if shipping measured changes; output-template; when-not-to-use | sources full read unless citing |
| **Measurement-only** | measurement-metrics + measurement-quick-sheet; anti-patterns (Measurement theater); output-template | Role prompts; peer-rank ceremony; full 3+ deliberation |

### Mode × 7-step matrix

| Step | Research | Adversarial | Full | Measurement-only |
|------|----------|-------------|------|------------------|
| 1 Triage | Required | Required | Required | Required (budget = eval suite size) |
| 2 Frame | Required | Required | Required | Required (scenarios + pairing plan) |
| 3 Independent | Required (3 roles) | Required (Proposer + Red) | Required (3+) | **Skip** (no deliberators) |
| 4 Cross-validation | Peer notes or short; may early-stop | Clash pass (required) | Required unless early-stop | **Skip** |
| 5 Consensus | Chair synthesis + keep-list | Keep/fix ranked list | Full P0/P1/P2 + keep-list | One-liner decision: ship / revise / abandon |
| 6 Measure / harm | Harm one-liner or N/A unless shipping measured changes | Harm one-liner or N/A unless shipping measured changes | Full paired sketch **before** applying measured edits; else agreement + residual risk | **Full procedure** (required) |
| 7 Handoff | Decision package + next steps | Decision package + next steps | Full report = decision package | Metrics sheet + decision package |

**Measurement scope rule:** Full 3+ paired eval is required only in
**Measurement-only** or in **Full** before applying measured package edits.
Research / Adversarial default to a harm one-liner or N/A unless the user is
shipping measured changes from that run.

## Roles (pick a subset; do not invent a cast of ten)

| Role | Job |
|------|-----|
| **Analyst** | First principles, load-bearing assumptions, structure |
| **Skeptic / Red team** | Failure modes, harm, false confidence, missing tests; when Innovator is seated, attack Innovator options |
| **Executor** | Shipability: smallest change, path to Monday |
| **Innovator** (optional) | Expand option space; option ledger 2-4 + falsification hooks (or `option-set: exhausted`). Not a challenge ledger. Protocol seating + prompt detail. |
| **Scout** (optional) | Frame enrichment before independence: open-web evidence pack for the Frame question. No vote. Outside `members=N` and Models actual. |
| **Domain** | Only when specialised knowledge is required |
| **Chair / Aggregator** | Synthesize after independence; may overrule majority with reason |

Prefer diversity of stance over decorative titles. Model policy is the table
above. Do **not** invent a cast of ten.

**Innovator seating:** use the Mode × Effort floors table. Override:
incremental-fix Full (`standard` or `deep`) is Innovator N/A unless Frame is
redesign / option-expansion or the package records a **quoted** user waiver.
**Full deep when Innovator N/A:** independent proposers are Analyst, Skeptic,
and Executor; Chair aggregates and is not a sealed proposer. Do not invent
decorative seats, and seat Domain only when specialised knowledge is required.

**Scout seating (optional, default off).** No vote, and outside `members=N`.
Seat on `+web` / `+src` or a verbatim quoted open-web ask; `-no-web` wins.
Pack is at most 5 rows, each a claim plus a URL opened this run. Under two
independent sources the pack is `insufficient`. Sealed members do not fetch.
The pack is not the verifier. When seated, add one source-independence ledger
bullet. Soft-tip sibling `multi-source-web-analysis/` and never make it the
only next step. Detail: [references/scout.md](references/scout.md).

### Mode × Effort numeric floors (short)

| Mode | light | standard | deep |
|------|-------|----------|------|
| Research | ≥2 (Analyst+Executor) | ≥3 (+Skeptic); Innovator optional on option-expansion Frame | ≥3; Innovator recommended on option-expansion Frame |
| Adversarial | 2 (Proposer+Red) | 2; Red/Skeptic required | 2; Red/Skeptic required; no Innovator |
| Full | ≥3 | ≥3; Skeptic required; Innovator optional on explicit option-expansion Frame or quoted waiver | ≥4; Skeptic required; Innovator only on redesign / option-expansion (or quoted waiver); when Innovator N/A: independent proposers Analyst+Skeptic+Executor, Chair aggregator (Domain only if specialised) |
| Measurement-only | 0 deliberators | 0 | 0; never Innovator |

### Must-challenge rules

Bind these attack gates to **Adversarial** and **Full** (and to Research when
a Skeptic is seated).

**Ledger owner:** Skeptic / Red when seated. If neither is seated, Chair must
emit the challenge ledger (≥3 bullets + evidence paths + ≥1 P0/P1, or
`challenge: exhausted`) before early-stop or verdict. Missing ledger fails
Decision gates for `approve` / `approve-with-fixes`.

- **Challenge ledger ≥3 bullets** per Skeptic/Red pass: claim attacked, failure
  mode, evidence gap (**evidence path required**), severity (`P0` / `P1` /
  `P2`). At least **one** bullet must be P0 or P1 unless
  `challenge: exhausted`.
  - Example evidence path: `SKILL.md §Must-challenge → early-stop still
    requires ledger ≥3` or `references/council-protocol.md §4 Sealed Skeptic`.
- **No empty Skeptic.** "Looks fine" is invalid. If genuinely nothing left to
  attack after steel-man, emit `challenge: exhausted` with why.
- **Steel-man then break:** restate the strongest case, then attack it.
- **Ledger attaches even under early-stop** (≥3 real challenges or
  `challenge: exhausted` - no ≥1-only early-stop escape).
- **Effort=deep or safety-critical:** clash / Skeptic mandatory; no skip.
- **Standard + contested ship:** early-stop ineligible **or** mandatory
  red-team sidecar with ledger ≥3.
- **Innovator options (when seated):** Skeptic must attack the option ledger
  (or document why options are exhausted alongside `challenge: exhausted`).
- **Scout pack (when seated):** one ledger bullet on source independence
  (fetched URL, same-host collapse, conflict, or insufficient). Required
  before early-stop or verdict. The pack is not a vote and not the external
  verifier.
- **Adversarial kill-condition:** when a fatal-flaw cell fails, or ≥1 stated
  kill-condition that Proposer failed to clear → verdict cannot be bare
  `approve`. Fatal-flaw cell: one scored cell for "does a ship-blocking flaw
  exist?" (fail → kill-condition).
- **Chair cannot drop unresolved P0 challenges.** Unresolved P0 → Dissent or
  blocking P0 in the decision package (not silently absorbed).

## Core protocol (7 steps)

Detail and templates: [council-protocol.md](references/council-protocol.md).

1. **Triage** - Confirm a council is warranted; pick **mode and Effort**; set
   cost/latency budget (max rounds, max members). Apply Effort table (or knobs
   overrides). Per-mode default budgets (before Effort/knobs):
   - Research: 3 members, 1 peer-notes round
   - Adversarial: 2 members, 1 clash round
   - Full: 3+ members, 1 cross round (max 2)
   - Measurement-only: 0 deliberators; budget = scenario count × paired runs
2. **Frame** - Write the question, artefact paths, success criteria, and a short
   rubric (domain-appropriate; for skill packages, may reuse sibling
   `authoring-skills` audit passes as an optional tip **if present**). Record
   Effort + knobs. Declare **safety-critical risk cells** (harm, irreversible
   ship, legal, auth) or `"none"` **before** independence. Constraints stay
   vendor-neutral and consumer/org git identity by default (no fixed author
   email as consumer identity). If Scout seating says seated, attach the
   evidence pack in this step, before independence. If N/A, do not fetch.
3. **Independent passes** - Each member answers **without** seeing peers. No
   shared draft. A Scout pack, when present, is evidence rows on the Frame,
   not a member draft and not a sealed label. Sealed members do not fetch.
   Label outputs A/B/C (anonymize model/vendor identities). Prefer
   diverse model families when available. Seat Innovator only per seating rules.
4. **Cross-validation** - Each member ranks or critiques anonymized peers for
   accuracy, blind spots, and missing checks. **Shuffle anonymized peer order
   per reviewer** (reduce position bias). Sealed Skeptic/Red challenge ledger
   required under Must-challenge rules. Full red-team required when
   Effort≥standard on contested ship or any safety risk cell; otherwise one
   optional red-team pass on the strongest emerging recommendation.
   - **Agreement early-stop (CollabEval-style):** After independent passes, if
     rubric cells agree within 1 point and nothing is safety-critical, skip or
     shorten cross-validation; Chair may synthesize immediately. Record the
     early-stop reason. **Not eligible when:** Effort=`deep` (**always**), a
     safety-critical risk cell is contested, standard+contested ship without
     red-team sidecar, or the challenge ledger has unresolved P0. Early-stop
     still requires an attached challenge ledger (≥3 bullets or
     `challenge: exhausted`). When a Scout pack is attached or insufficient,
     that ledger includes a source-independence bullet.
5. **Consensus** - Chair merges into ranked findings **P0 / P1 / P2**, plus an
   explicit **keep-list**. Prefer ADD. Flag unresolved dissent (do not fake
   unanimity). **Agreement ≠ correctness** and majority conformity is a known
   failure mode: Chair may privilege a grounded minority (hard constraint,
   measured harm, external verifier) over a confident majority. Document the
   override. Spot-check [anti-patterns.md](references/anti-patterns.md) before
   locking P0.
6. **Measure / harm** - Apply the mode × step matrix. For measured package
   changes under Full or Measurement-only: paired with/without eval, before→after
   smell or quality signals when relevant, and a harm check before applying
   edits. For Research/Adversarial without a measured ship: harm one-liner or
   N/A. For decisions: record agreement rate, residual risk, and cost/latency of
   the council itself. High-stakes P0: run an **external check** (tests, rubric
   vs ground truth, human) before ship when available. Simulate-only Absolute Δ
   is non-decisive for measured-edit ship (see Decision gates).
   **Absolute Δ N/A discipline:** for non-measured packaging-only ships (docs,
   credit, hygiene, pointer moves with no paired protocol-behaviour change),
   record Absolute Δ as **N/A**. That N/A is not public-ready proof and must not
   be marketed as measured lift. Bare "public-ready" needs real paired Absolute
   Δ or an explicit user waiver.
7. **Handoff** - Emit the decision package via
   ([output-template.md](references/output-template.md)): verdict, keep-list,
   ranked P0/P1/P2, dissent, measurements if any, next concrete steps for the
   executor (human or agent). Apply **Decision gates** by verdict below. Expand
   **Next steps** to ≥1 Monday row: Who + Does what + Path + Done when + First
   action today. Do not route handoff through a fixed skill. Forbid skill-routing /
   sibling `authoring-skills` (if present) as the *only* next step.
   Stage/commit only when applying and only per the executing user's request
   and consumer/org identity. Stop
   after audit-only unless asked to implement.

### Decision gates (by verdict)

Fail-close: lock only when gates hold. Approve / approve-with-fixes /
defer also require **Models actual** and **Council independence** recorded
with their enums. `measurement=none` cannot lock Fix class `behaviour` or
`mixed`, and cannot rewrite Claim/Status.

| Verdict | Gate (must hold before lock) |
|---------|------------------------------|
| **approve** | Effort recorded (+ knobs if any); **Models actual** + **Council independence** recorded; ≥1 Monday five-field row; Monday Done-when **observable** (verified at Path by read/grep/diff), not mere five-field presence; challenge ledger attached (or exhausted; missing fails); no unresolved P0 challenges; keep-list present; clash/Skeptic/ledger-owner satisfied for Effort/mode/Stake; harm clear or N/A; measured-edit ship: Absolute Δ not simulate-only without user waiver; **Post-fix exit** recorded when prior verdict was approve-with-fixes (see Post-fix re-triage); **Ship-loop exit** when ship-loop re-entry applies; Chair must **not** force-approve to exit a loop |
| **approve-with-fixes** | Effort recorded (+ knobs if any); **Models actual** + **Council independence** recorded; ≥1 Monday five-field row; Monday Done-when **observable** (verified at Path by read/grep/diff), not mere five-field presence; every P0 has an owner + path; challenge ledger attached (or exhausted; missing fails); keep-list intact; fixes are ADD/refine-first; measured-edit ship: Absolute Δ not simulate-only without user waiver; **Post-fix exit** required (cannot be sole next step "re-run Full"); **Fix class required** (`packaging` \| `behaviour` \| `mixed` - no optional N/A escape on AWF); **Severity-id continuity:** prior ship-blocker ids marked `fixed` \| `still-P0` \| `waived`; **P0-clear rule:** cleared ship-blocking P0s may leave a P1 backlog under approve or approve-with-fixes, but ship-blockers **cannot** be severity-downgraded to dodge gates; **Ship-loop re-entry:** if Prior verdict was approve-with-fixes and prior P0 Done-whens cleared, **cannot** lock approve-with-fixes again unless new safety/regression P0 (cite observable Path evidence; packaging hygiene ≠ regression) or **quoted** user waiver - else choose approve \| revise \| abandon \| defer \| Measurement-only |
| **revise** | Effort recorded (+ knobs if any); blocking gaps named; what "good enough to re-run" looks like; who re-frames |
| **abandon** | Why abandon (evidence); what not to reuse; stop condition explicit |
| **defer** | Effort recorded (+ knobs if any); **Models actual** + **Council independence** recorded; ≥1 Monday five-field row; Monday Done-when **observable** (verified at Path by read/grep/diff), not mere five-field presence; **exit criteria required:** what unlocks, who owns, by when |

**Monday Next steps shape (required):** each next step lists Who, Does what,
Path, Done when, and First action today (≥1 full row before approve /
approve-with-fixes / defer). Done-when must be **observable** (verified at
Path by read/grep/diff), not mere five-field presence and not bare
"each P0 + Absolute Δ N/A". Skill-routing or sibling `authoring-skills` (if
present) alone is not a valid sole next step. Packaging approve-with-fixes
cannot use sole next step "re-run Full". Absolute Δ N/A is packaging hygiene
only - **not** a loop-closed Done-when.

<!-- ABLATE:EXIT:BEGIN -->
### Post-fix re-triage (ship-loop exit)

When a prior run in **any Mode** locked **approve-with-fixes** and fixes
landed, the **next** council on the same **ship-unit spine** must **re-triage**
and **fail-close**: choose approve | revise | abandon | defer | Measurement-only
| escalate (concrete exit - `re-triage` is the step name, not a lockable
verdict). Do **not** default to another Full redesign as the only exit.

**Spine key (identity):** **Counter identity** = canonical **artefact path
set** (primary). **Prior decision-package id** (or Prior verdict + fingerprint
when id absent) is required for continuity / inherit of `Full rounds used` -
it does **not** remint or zero the counter when swapped or omitted. Mode
rename / title-only Frame drift does **not** reset `full_rounds` or
ship-loop counters unless an explicit **quoted spine-remint waiver** is
recorded. Cycle / `full_rounds` caps bind on matching artefact path set.
Contested-ship amplify stays fenced to that spine - do not widen Stake/effort
solely because AWF streak exists.

**Waiver quote rule:** Any package field marked `waiver documented` /
`waived` is valid only when it **quotes** Frame or user text. Chair paraphrase
alone fails the gate. Severity-id `waived` without a quoted user waiver stays
`still-P0`.

**Post-fix exit (required field):** one of
`approve` | `revise` | `abandon` | `defer` | `Measurement-only` |
`escalate`. Ban Chair **force-approve** as an EXIT. Ban silent N+1 approve
(N+1 after AWF must record Prior verdict + Ship-loop exit explicitly).
Re-triage is the process step - pick a concrete exit from the enum after it.

**Ship-loop re-entry exit:** Prior verdict = approve-with-fixes **and** prior
P0 Done-whens cleared at Path → cannot lock approve-with-fixes again unless
(1) new safety/regression P0 with **observable Path evidence** (packaging
hygiene ≠ regression), or (2) explicit user waiver in the package.
Else lock approve | revise | abandon | defer | Measurement-only. Record
**Prior verdict** and **Ship-loop exit** (`fired` | `N/A` | `waiver documented`).

**`full_rounds` / AWF streak breaker:** count **cumulative** approve-with-fixes
locks on the artefact path set across **every Mode** (Full, Adversarial,
Research, and any other deliberative mode; including the current lock
attempt). Intervening defer / revise / escalate / Measurement-only do **not**
reset the count. When count would exceed `full_rounds=N` (default 2, max 3),
do **not** lock another approve-with-fixes: force defer | abandon | revise |
escalate, **or** switch to **Measurement-only** when claiming behaviour lift.
Unknown / slang `full_rounds waived` without a **quoted** user waiver → treat
as default 2. Packaging-only AWF stop ≠ Absolute Δ unlock (Claim/Status
unchanged unless a real paired sheet says otherwise). Measurement-only used as
breaker is a real paired procedure - not a rubber-stamp approve.

**Fix class (required on AWF):** `packaging` | `behaviour` | `mixed`. No
optional N/A escape when verdict is approve-with-fixes. Packaging class cannot
sole-next-step re-run Full; behaviour/mixed claiming lift → prefer
Measurement-only or Adversarial stress-test of the EXIT, not endless Full.

**Severity-id continuity (required on AWF / post-fix):** for each prior
ship-blocker id, record `fixed` | `still-P0` | `waived`. Inventing new
severity labels or silent downgrade fails Decision gates.

Bounded rounds: default **1** cross-validation round (max **2**), adjusted by
Effort/`rounds=R`. Cumulative AWF re-entry capped by `full_rounds=N`
(default 2, max 3) on the artefact path set across **every Mode**. Stop early
on full agreement, agreement-within-1 non-safety early-stop (when eligible),
or when scores stop changing (rank-stability proxy).
<!-- ABLATE:EXIT:END -->

## Measurement-only procedure

When mode is **Measurement-only**, skip roles and peer review. Run this instead:

1. Frame the change and the baseline gap.
2. Write **3+** paired scenarios (behavioural rubric, not exact string match).
3. Run **vanilla** and **treated** on the **same** stack/harness. Prefer
   **n≥3** replicates per cell. Compare the real procedure, not a prompt that
   says the change is absent.
4. Fill Absolute Δ, before→after quality signals, **tokens in/out**, **latency**,
   harm block ([measurement-quick-sheet.md](references/measurement-quick-sheet.md);
   detail in [measurement-metrics.md](references/measurement-metrics.md)).
5. Decide ship / revise / abandon. Emit the decision package. Optional tip: if
   shipping skill-package edits and sibling `authoring-skills/` is present, the
   user *may* apply them there - never required by this skill. Non-skill
   example: paired A/B on a plan doc (with vs without council P0 list) scored
   by rubric cells.

## Output template (stub)

Full markdown template: [references/output-template.md](references/output-template.md).

Measurement fields must include Absolute Δ (or N/A), before→after quality
signals when relevant, and a harm block when measured changes are in scope.

## Skill-package tip (optional specialization; sibling if present)

When the artefact happens to be an Agent Skill (not the default spine):

1. Run mode **Full council** or **Adversarial pair** against the skill folder
   (multi-member). Solo oponentura → sibling `authoring-skills` Audit when
   present (else soft-fail / N/A; council still valid for multi-member rada).
2. Align findings with smells / progressive disclosure / portable skill gates
   without pasting sibling body (if sibling present).
3. Before proposing body growth: require an eval gap. Do not invent large
   manuals for imagined problems. Design-cell names (disclosure-cut,
   eval_claim, harm_cells when execute_commands is not N/A) name the contract
   when a package exists. members<=5 is the authoring Phase 1c Create cap
   (Scout outside). When authoring-skills called Phase 1c, that caller owns
   members<=5. A live Full Improve already running stays on this skill's
   decision-package handoff. Same-session multi-hat is `simulated-seal`,
   not sealed parallel independence. Packaging Absolute Δ N/A must not
   rewrite a status claim.
4. If the council proposes skill **changes**, complete step 6 (measurement +
   harm) before editing. Prefer Improve over Create if overlap exists.
5. Applying edits is optional and executor-owned; if the user wants package
   machinery and sibling is present, they *may* use its ship checks and
   frontmatter validate. Preferred invocations (pick one that matches cwd):
   - from this package: `python ../authoring-skills/scripts/check-frontmatter.py SKILL.md`
   - from skills-root: `python authoring-skills/scripts/check-frontmatter.py <skill>/SKILL.md`
   Frontmatter check is **optional / soft-fail / N/A** when the sibling folder
   or script is absent - do not block the council or handoff.

### Decision package (required handoff)

Emit a skill-agnostic decision package titled **Council decision package** per
[references/output-template.md](references/output-template.md). Minimum required
fields: Mode, Effort, knobs, Models actual, independence, Verdict, keep-list,
P0, ledger, Monday row, Absolute Δ or N/A, and Fix class when approve-with-fixes.

## Measurement quick sheet (stub)

Pointer: [measurement-quick-sheet.md](references/measurement-quick-sheet.md) and [measurement-metrics.md](references/measurement-metrics.md).

## Ship checklist

Before approve, approve-with-fixes, or defer, run
[references/ship-checklist.md](references/ship-checklist.md).
Decision gates win on conflict.
Synced/pull and No secrets stay in that file.
