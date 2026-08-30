# The knowledge base

## Initialization

Run when `workspace/` does not exist, or when the user asks to set up their system.

Copy `templates/design-system/` into `workspace/`, then fill it by interview.
Do not attempt to write a complete system in one pass — an over-specified system
invented by an assistant is worse than an under-specified one written by the
designer, because it looks authoritative and nobody trusts it.

Fill in this order, stopping when the designer runs out of confident answers:

1. **`SYSTEM.md`** — the product, the platforms, the audience, the constraints,
   and 3–5 principles. Principles must be falsifiable. "Clean and modern" is not
   a principle. "Density over whitespace: this is a tool people use for six hours
   a day" is a principle, because it can be violated.
2. **`tokens.md`** — the scales. If they have a Figma variables collection or a
   CSS custom property block, ingest it verbatim; do not paraphrase values.
3. **`components/`** — start with the five or six components that appear on the
   most screens. Do not inventory everything. Coverage grows through intake.
4. **`rules/`** — usually empty at init. Rules arrive through review, which is
   correct: a rule invented before a screen exists is a guess.

Tell the designer the system is intentionally incomplete and will grow one
review at a time. That framing is what keeps them using it.

## Ingesting an existing system

When the source is a Figma library, a Storybook, or a token file, ingest
**values verbatim** and **usage rules not at all**. Tools describe what exists;
only the designer knows why. Mark every ingested component
`rules-documented: false` until someone states how to use it.

## Component file schema

One file per component, `components/<kebab-name>.md`:

```markdown
---
name: Card
status: stable            # draft | stable | deprecated | superseded
since: 2026-08-30
owner: design
tags: [container, surface]
rules-documented: true
published: null           # set by /ds-publish
---

## Purpose
One sentence. The user job, no UI nouns.

## Anatomy
| Slot | Required | Accepts | Notes |
|---|---|---|---|
| header | no | text, actions | omitted in nested use |
| body | yes | any | |
| footer | no | actions | |

## Variants
| Variant | When to use | Differs by |
|---|---|---|
| elevated | floating over content | shadow-2, no border |
| outlined | in a dense list | border-subtle, no shadow |

## States
default · hover · pressed · selected · disabled · loading · empty · error
(Mark any that are undefined. "Undefined" is honest; a guess is not.)

## Tokens
radius-lg, space-4 (padding), surface-default, border-subtle

## Composition
What it may contain. What it may NOT contain. Max nesting depth.

## Content rules
Truncation, min/max items, empty-state copy ownership.

## Accessibility
Role, focus behavior, label requirements, target sizes.

## Do / Don't
- Do: …
- Don't: …

## Governed by
RULE-LIST-001, RULE-SURF-002

## Instances
Screens where this is used. Keeps the component honest.
```

A component with fewer than three documented instances is a candidate for
deletion, not a foundation. Say so when you notice it.

## Precedence

When sources conflict, resolve in this order and **name the conflict out loud**:

1. A decision recorded in `decisions/` — most recent wins
2. An `established` rule
3. A component file
4. An `emerging` rule
5. Observed practice in shipped screens
6. General design convention

Silent resolution of a conflict is the failure mode that erodes trust in the
system. Always surface it.
