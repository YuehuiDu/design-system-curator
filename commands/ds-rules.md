---
description: List, inspect, or check the design system's rules
argument-hint: "[rule id, component name, or blank for the full index]"
---

Show the design system rules: $ARGUMENTS

Load the `design-system-curator` skill, then read `workspace/rules/`.

- **No argument** — render an index table: id, name, status, scope, applies-to,
  evidence count. Sort by status (`established` first). After the table, flag:
  rules stuck in `emerging` with 3+ pieces of evidence (ready for promotion),
  rules with open questions, and any pair that appears to conflict.
- **A rule id** — print the full rule, plus which components it governs and which
  rules it interacts with.
- **A component name** — print every rule that governs that component.

Do not modify anything. This command is read-only.
