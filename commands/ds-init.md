---
description: Set up a design system knowledge base in this project (workspace/)
argument-hint: "[optional: path to a Figma library, token file, or existing docs]"
---

Initialize a design system knowledge base.

Load the `design-system-curator` skill, then follow the "Initialization" section
of its `references/01-knowledge-base.md`.

1. Check whether `workspace/` or `design-system/` already exists. If it does,
   stop and report what is already there — do not overwrite.
2. Copy the scaffold from `templates/design-system/` inside the
   `design-system-curator` skill directory into `workspace/`.
3. If the user provided a source ($ARGUMENTS) — a Figma library URL, a token
   file, a CSS custom-property block, a Storybook — ingest **values verbatim**.
   Do not invent usage rules from a tool; tools show what exists, not why.
4. Interview for `SYSTEM.md`: product, platforms, audience, constraints, and 3–5
   *falsifiable* principles. Ask a few questions at a time, not a wall.
5. Document the five or six most-used components. Stop there.
6. Leave `rules/` empty unless the user already has stated rules. Rules are
   earned through review.

Close by telling the user the system is deliberately incomplete, and that
`/ds-evaluate` and `/ds-intake` are how it grows.
