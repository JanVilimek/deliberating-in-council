# Council report template

Copy into the final report. Omit Independent / Cross-validation sections when
mode is Measurement-only (replace with the metrics sheet).

```markdown
# Council report: <topic>

## Mode / members
- Mode:
- Effort: light | standard | deep
- Knobs: members=N | rounds=R | full_rounds=N | measurement=none|harm|paired | models=auto|diverse|same | families=minN | council_model=<opaque> | none
- Models actual: diverse | same-fallback | same | models-waiver documented
- Council model: N/A | <opaque shared harness id> (when models=same or same-fallback; Frame/package only)
- Seat models: N/A | opaque role→harness id map (Frame/package only; per-seat; distinct from Council model)
- Council independence: parallel | simulated-seal
- Stake floor / knobs waiver: N/A | documented (quoted Frame/user text)
- Members (roles only; anonymize vendors):
- Innovator: seated | N/A
- Innovator waiver: documented (quoted) | N/A
- Scout: seated | N/A; evidence pack: attached | insufficient | N/A
- Rounds run / budget:
- Full rounds used: <n of full_rounds=N on artefact path set (cumulative AWF, every Mode)> | N/A
- Early-stop used: no | agreement-within-1 | rank-stability | budget
- Early-stop eligible: yes | no (deep always ineligible; safety; standard+contested without sidecar; unresolved P0)

## Frame
- Question:
- Artefacts:
- Scout: seated | N/A; evidence pack: attached | insufficient | N/A
- Safety-critical risk cells: <list or "none">
- Rubric / success criteria:

## Independent summary (anonymized)
- A:
- B:
- C:

## Cross-validation
- Peer order shuffled per reviewer: yes
- Strongest case:
- Biggest blind spot:
- Shared gap (all missed):
- Skipped/shortened because agreement-within-1 (non-safety): yes | no

## Challenge ledger
- Status: attached | exhausted | missing (missing fails approve gates)
- Ledger owner: Skeptic | Red | Chair (fallback when neither seated)
- Bullets (≥3: claim attacked, failure mode, evidence gap + evidence path,
  severity; ≥1 P0/P1) or `challenge: exhausted` (why):
- Fatal-flaw cell (one-liner: ship-blocking flaw exists?): pass | fail
- Kill-conditions (Adversarial): ...

## Option ledger (Innovator; omit if N/A)
- Status: attached (2-4 options + falsification hooks) | option-set: exhausted | N/A
- Options: ...

## Consensus (ranked)
### Keep-list
- ...

### P0 (must fix / decide now)
- ...

### P1 (should)
- ...

### P2 (nice)
- ...

### Dissent (unresolved)
- ...

### Chair override (if any)
- Majority said: ...
- Privileged minority / external verifier: ...
- Reason:

## Measurement / harm sketch
- Measurement depth (Effort): none | harm | paired
- Paired eval plan (or N/A per mode matrix):
- Absolute Δ (treated - vanilla):
- Simulated runs: N/A | labeled non-decisive | real paired | user waiver
- Quality signals before → after (or N/A):
- Agreement / confidence:
- Harm / misuse flags (blocking P0?):
- External check on high-stakes P0: done | N/A | blocked
- Cost / latency notes:

## Decision package (required)
- Verdict: approve | approve-with-fixes | revise | abandon | defer
- Decision gates for verdict: met | blocking gaps (see SKILL.md table)
- Keep-list: (summary or pointer above)
- P0 / P1 / P2: (summary or pointer above)
- Challenge ledger: attached (≥3 + evidence paths, ≥1 P0/P1) | exhausted | missing
- Human gate: off | pending | pending-mid | approved (quoted) | rejected (quoted)
- Human confirmer: requester | named-other:<name> | N/A
- Human scale: off | on (1-10, q=N)
- Human scores: Q1=.. | N/A
- Human mean: <n> | N/A
- Scout: seated | N/A; evidence pack: attached | insufficient | N/A
- Dissent: (summary or pointer above)
- Measurements: Absolute Δ / agreement / harm / N/A; Metrics scope:
  0.2.0-suite | EXIT-suite | packaging-N/A; packaging note: Absolute Δ
  N/A + not-public-ready label (packaging hygiene; not a Done-when substitute
  and not a ship-loop closed stamp)
- Full rounds used: <n of full_rounds=N on artefact path set (cumulative AWF, every Mode)> | N/A
- EXIT block: N/A (not AWF) | expanded when prior or current verdict is AWF:
  - Post-fix exit: approve | revise | abandon | defer | Measurement-only | escalate | N/A
  - Ship-loop exit: fired | N/A | waiver documented (quoted)
  - Fix class: packaging | behaviour | mixed | N/A (N/A only if not AWF)
  - Severity-id continuity: <prior ids → fixed|still-P0|waived> | N/A
    (waived requires quoted user waiver; else still-P0)
- Prior verdict: approve-with-fixes | <other> | N/A
- Prior decision-package id: <id or fingerprint> | N/A
- Spine remint waiver: documented (quoted) | N/A
- ship-loop waiver: N/A | documented (quoted)
- full_rounds waiver: N/A | documented (quoted)
- Next steps (Monday shape - ≥1 full five-field row required for approve /
  approve-with-fixes / defer; ban sole next step "re-run Full"):
  - Who: executor
  - Does what: apply ranked P0 from decision package
  - Path: artefact from Frame
  - Done when: each P0 verified at Path by read/grep/diff
  - First action today: open decision package P0 list
- Artefact paths: ...
- Defer exit (if defer): what unlocks | who owns | by when
- Optional tip: if artefact is a skill package and sibling authoring-skills is
  present and user wants edits applied, they may use it - never required
  (tip only; not sole next step; soft-fail / N/A if sibling absent)
- Authorship (if staging): executing user / org git identity (consumer default);
  stage/commit per user request. Package credit ≠ consumer identity. Upstream
  - do not paste a fixed author
  email here as consumer default
```
