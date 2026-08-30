---
description: Capture a design rule you have been evolving, and turn it into a checkable system rule
argument-hint: "<describe the rule or pattern in your own words>"
---

Capture this into the design system: $ARGUMENTS

Load the `design-system-curator` skill and run the "Capturing rules from screens"
flow, plus `references/04-rule-authoring.md`.

Do **not** simply transcribe what the user said. A rule stated once from one
screen is a hypothesis. Your job is to find what is missing from it:

1. Restate the rule in `when` / `then` / `else` form and show it back.
2. Ask for the rationale — why this, not the obvious alternative.
3. **Sweep the boundaries.** Zero, exactly one, the maximum. Statements about
   "more than one" almost never define "exactly one." Find that gap.
4. Test it against two existing screens in the knowledge base. Report any
   contradiction — it means either the screen is wrong or the rule is incomplete.
5. Check it against existing rules for conflicts and precedence.
6. Set `status` by **evidence**, not by the user's confidence. One instance is
   `emerging`. Say so plainly if the user wants `established` and it has not
   earned it yet.

Use the question-list format from `references/03-question-bank.md` — ordered by
consequence, each with a recommended answer.

Present the finished rule file for approval. Write it only after the user accepts.
