---
description: Record a design decision as an ADR, including one that overrules the review
argument-hint: "<the decision, and why>"
---

Record this decision: $ARGUMENTS

Load the `design-system-curator` skill. Write an ADR into `workspace/decisions/`
using the template at `templates/decisions/ADR-TEMPLATE.md` inside the
`design-system-curator` skill directory.

Capture, in this order of importance:

1. **The constraint that drove it** — especially if it overruled a
   recommendation. The reason a review was wrong is the most valuable thing in
   the whole knowledge base; it is what stops the same wrong review recurring.
2. What was decided.
3. What was **rejected**, and why. Alternatives-not-taken are what future readers
   actually need.
4. What it invalidates or supersedes — rules, components, screens.
5. Whether it binds future cases or is a one-off.

If the decision changes a rule or a component, propose those edits too, and
append a `CHANGELOG.md` entry. Do not argue the decision — record it.
