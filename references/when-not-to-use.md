# When not to use a council

Save the ceremony for decisions that can hurt if you are wrong.

## Contents
- Hard skips
- Prefer a lighter mode
- Prefer another skill
- Cost / latency abort

## Hard skips

Do **not** run a council when:

1. The task is a typo, rename of one symbol, or single-fact lookup with a clear
   source of truth.
2. There is already a binding human decision and the agent only needs to execute.
3. The user asked for speed and explicitly forbids multi-pass work.
4. No artefact and no decision question exists (vague "think about stuff").
5. Safety policy already forbids the requested outcome (refuse; do not deliberate
   how to do it).

## Prefer a lighter mode

| Situation | Prefer |
|-----------|--------|
| Two clear opposing theses | **Adversarial pair** (not full council) |
| Need numbers only | **Measurement-only** |
| Survey literature / options | **Research panel** (3 roles max) |
| Clear owner + uncontested execution | Single-pass answer; skip council |
| Skill Create/Improve without contested quality | Solo sibling `authoring-skills` path (tip if present) |
| Audit smells / solo audit on a small skill | Solo Audit from sibling `authoring-skills` (tip if present) |
| Multi-member review panel (any topic) | Stay on **this** skill (Full or Adversarial) |

Upgrade to **full council** only when stakes, conflict, or ship risk justify it.

## Prefer another skill (when applicable)

Council is general-purpose. Route elsewhere only when the user wants a
non-deliberation workflow:

- Authoring, migrating, or smell-auditing a skill package without multi-agent
  deliberation → sibling `authoring-skills/` if present (optional tip, not the
  council spine; soft-fail / N/A if absent).
- Solo single-reviewer skill audit → sibling `authoring-skills`
  Audit if present (not this council skill).
- Multi-member council / deliberation on **any** task → this skill
  (runs even when sibling is absent).
- Shortening text → `tldr-summary/` **if present** (soft-fail / N/A if absent;
  do not require that sibling to run a council).
- Capturing raw know-how dumps → `know-how-dump/` **if present** (soft-fail /
  N/A if absent; do not require that sibling to run a council).
- Comparing several public web articles as the whole task, with no
  deliberation → sibling `multi-source-web-analysis/` **if present**. That
  package carries its own measured public-ready Claim. Soft-fail / N/A if
  the folder is absent. Do not paste its body. A council Scout is not a
  substitute for that skill.

This skill owns **multi-member deliberation structure and council measurement**
for any contested task. It is not a skill-authoring router; handoff is a
decision package, not a hard-wired skill target.

- Open-web comparison with no deliberation is the sibling bullet above.
  A council Scout is only optional Frame enrichment (`+web` / `+src`,
  default off). If that sibling folder is absent, soft-fail / N/A and keep
  this skill's Scout rules. Never paste that body, and never make that
  sibling the only next step.

## Cost / latency abort

Abort or downgrade mid-flight when:

- Cross-validation would exceed the stated budget.
- Members produce near-identical independent outputs (agreement already high)
  and the question is low-stakes → Chair may synthesize immediately.
- Infrastructure failures prevent sealed independent passes → fall back to
  Delphi-like single-session seals or ask the user to postpone.

Record the abort reason in the report so the next run does not silently expand.
