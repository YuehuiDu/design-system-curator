---
description: Audit the design system for drift, gaps, and contradictions
argument-hint: "[optional: a path or area to scope the audit to]"
---

Audit the design system: $ARGUMENTS

Load the `design-system-curator` skill and read the whole knowledge base. Report,
with file citations and no padding:

- **Contradictions** — rules that disagree; components that violate a rule that
  governs them
- **Orphans** — components with fewer than three documented instances; rules with
  no evidence
- **Stalled rules** — `emerging` with enough evidence to promote, or `proposed`
  with none after a long time
- **Coverage gaps** — components with undefined states, no a11y section, or
  `rules-documented: false`
- **Anti-patterns** — run the catalog in `references/02-evaluation-rubric.md`
  across the whole system, especially domain leakage and variant explosion
- **Open questions** — collected from every rule file, ranked by how many
  components each blocks

End with the three highest-leverage fixes, in order, and why those three.
Propose nothing destructive. Write nothing without approval.
