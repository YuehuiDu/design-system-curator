# Contributing

This is a generic engine. It ships **no product-specific design content**, and
pull requests must not add any — no real tokens, no company component
inventories, no internal screen names. Examples must be fictional.

## Good contributions

- New entries for the anti-pattern catalog (`references/02-evaluation-rubric.md`)
  — named failure modes with a signature and a remedy
- Questions for the question bank (`references/03-question-bank.md`), especially
  generalization questions that turn a screen decision into a rule
- Sharper scoring heuristics for purpose/anatomy overlap
- Intake support for sources beyond Figma — Storybook, Penpot, token files
- Fixes where the skill is vague enough to produce inconsistent reviews

## Principles to preserve

1. **It never merges.** Every path ends at a human decision.
2. **It argues a position.** Hedged reviews are worthless.
3. **Status reflects evidence, not confidence.**
4. **Rules are never deleted, only deprecated.** The graveyard holds the reasoning.
5. **The designer owns the system.** This tool is a reviewer with a good memory.

## Testing a change

Run `/ds-init` in a scratch directory, write two or three fictional components
and one rule, then run `/ds-evaluate` on a candidate that should clearly land on
each of the four verdicts. If a verdict is unstable across runs, the guidance is
too vague — tighten it.
