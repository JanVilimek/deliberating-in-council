# Ship checklist

Run before locking approve, approve-with-fixes, or defer. If a row conflicts
with Decision gates in SKILL.md, Decision gates win.

```text
- [ ] Mode chosen; Effort set (light|standard|deep); launch-first knobs recorded if any (members=N, models=auto\|diverse\|same, optional council_model=<opaque>, families=minN, full_rounds=N)
- [ ] Models actual recorded (diverse|same-fallback|same|models-waiver documented); Council model opaque id when models=same or same-fallback (or N/A); no multi-model theater; fairness models=same is intentional not theater
- [ ] Council independence recorded (parallel | simulated-seal)
- [ ] Stake→Effort floor applied (or waiver documented with quoted Frame/user text)
- [ ] when-not-to-use considered
- [ ] Synced / pull considered before package edits (default N/A for folder-only / solo ship unit)
- [ ] Mode-scoped refs loaded; anti-patterns consulted at Consensus
- [ ] Frame declared safety-critical risk cells or "none" before independence
- [ ] Independent passes completed before any peer view (or Measurement-only skip)
- [ ] Innovator seated only per Mode×Effort / override rules (or N/A); Full standard/deep incremental-fix → N/A unless option-expansion Frame or quoted Innovator waiver; Full deep + Innovator N/A → Analyst+Skeptic+Executor proposers + Chair aggregator
- [ ] Scout field is this decision-package line everywhere it is copied: `Scout: seated | N/A; evidence pack: attached | insufficient | N/A` (this package, output-template, protocol Frame/handoff, cli-flags record). Seated only on +web / +src or a verbatim quoted open-web ask (-no-web wins; Measurement-only N/A; no Stake auto-seat); outside members=N and Models actual; source-independence ledger bullet when seated. Sibling `multi-source-web-analysis/` is a soft-tip only (its own measured Claim; no body paste; soft-fail / N/A if absent; never the only next step)
- [ ] Anonymized labels; peer order shuffled per reviewer
- [ ] Challenge ledger attached (≥3 bullets with evidence paths, ≥1 P0/P1, or challenge: exhausted); ledger owner = Skeptic/Red or Chair fallback; Must-challenge rules met; missing ledger fails approve gates
- [ ] Contested ship tested (Stake high / safety≠none / ≥2 approve-class dissent / user oponentura on ship) or marked uncontested
- [ ] Early-stop eligibility checked (deep always ineligible; standard+contested ship: ineligible or red-team sidecar)
- [ ] Agreement early-stop applied or cross-validation completed (early-stop only if eligible; ledger ≥3 or exhausted)
- [ ] Keep-list + P0/P1/P2 emitted; ADD preferred; dissent recorded if real
- [ ] Agreement≠correctness considered; Chair override documented if used
- [ ] Unresolved P0 challenges not dropped by Chair
- [ ] Measurement/harm per mode matrix + Effort depth (full paired only Full edits / Measurement-only)
- [ ] Measured-edit ship: Absolute Δ not simulate-only without user waiver
- [ ] Non-measured packaging ship: Absolute Δ recorded as N/A (not public-ready proof; not loop-closed Done-when)
- [ ] High-stakes P0: external check before ship when available
- [ ] Decision package emitted; Decision gates met for verdict (Effort + Monday row + ledger + observable Done-when fail-close)
- [ ] Next steps: ≥1 Monday five-field row (Who / Does what / Path / Done when / First action today); Done-when **observable** (verified at Path by read/grep/diff), not mere five-field presence and not bare "each P0 + Absolute Δ N/A" (fail-close; mirror README Status); ban sole next step "re-run Full"
- [ ] Post-fix re-triage: when prior AWF, Post-fix exit recorded; Full rounds used vs full_rounds (cumulative every Mode on artefact path set; inherit count via prior id, no zero on id churn); Mode/title-only drift does not remint without quoted waiver; re-triage fail-close (no default Full redesign)
- [ ] Ship-loop exit: Prior verdict + Ship-loop exit fields set when applicable; no Chair force-approve EXIT; no silent N+1 approve; regression re-entry cites Path evidence (packaging hygiene ≠ regression); waivers quote Frame/user text
- [ ] P0-clear rule: P1 backlog allowed only if ship-blockers not severity-downgraded; severity-id continuity (fixed|still-P0|waived) on AWF/post-fix
- [ ] Fix class required when AWF (packaging|behaviour|mixed); no optional N/A escape on AWF
- [ ] Defer (if any): exit criteria present (what unlocks / who / by when)
- [ ] Frontmatter validate if SKILL.md changed (script or manual) - optional / soft-fail / N/A if sibling or script absent
- [ ] No secrets in skill files
- [ ] No vendor brands; dash ban applies to package-maintainer edits of this skill text (not imposed on all consumer artefacts unless chosen)
- [ ] If committing: author Jan only; no Co-authored-by; no collaborator
- [ ] Stage/commit/push only per user request and local policy
```
