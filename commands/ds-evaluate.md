---
description: Evaluate a proposed component, pattern, or screen against the design system
argument-hint: "<Figma URL, file path, or a description of the candidate>"
---

Evaluate this candidate against the design system: $ARGUMENTS

Load the `design-system-curator` skill and run the full seven-step evaluation
pipeline. Do not shortcut it.

- Read the knowledge base first. Cite the files you read.
- If the candidate is a Figma URL, load `references/05-figma-intake.md` and
  extract before judging.
- Show the normalize table back to the user before giving a verdict.
- Report the top three matches, not just the winner.
- Give a verdict — REUSE, EXTEND, ADD, or CONFLICT — and defend it. State its cost.
- Critique on the merits, naming any anti-patterns from the catalog.
- End with a gap-driven question list (3–7, blocking ones marked ▲) and a
  concrete proposed diff.

**Stop after presenting the diff.** Write nothing to the knowledge base until
the user accepts. Then apply the diff and append to `CHANGELOG.md`.
