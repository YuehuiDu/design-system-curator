# Rule authoring

A component says *what exists*. A rule says *how to use what exists*. Most of a
mature designer's judgment is rules, and almost none of it is usually written down.

## Schema

One file per rule: `rules/RULE-<DOMAIN>-<NNN>.md`. Domain is a short tag —
`LIST`, `SURF`, `NAV`, `FORM`, `MOTION`, `DENSITY`.

```markdown
---
id: RULE-LIST-001
name: Group-to-card containment
status: emerging          # proposed | emerging | established | deprecated | superseded
scope: system             # system | platform:mobile | local:<feature>
applies-to: [list, card]
version: 1.0
since: 2026-08-30
supersedes: null
governs: [card, list-item]
---

## Rule
**When** <condition, stated in terms of data or context, not of one screen>
**then** <required treatment>
**else** <the treatment for the complementary case>

## Rationale
Why this and not the obvious alternative. A rule without a reason is overturned
by the first person who disagrees with it.

## Boundaries
The edge cases, answered explicitly: zero, exactly one, the maximum.

## Exceptions
When you may break it, and what to do instead. "None known" is a valid answer,
but say it — silence reads as an oversight.

## Evidence
| Screen | Date | Notes |
|---|---|---|
| … | … | … |

## Conflicts with
Other rules this interacts with, and how precedence resolves.

## Open questions
What is still unsettled. Gets emptied as the rule matures.
```

## The status ladder

Status is a claim about **evidence**, not about how strongly the designer feels.

| Status | Meaning | Promotion |
|---|---|---|
| `proposed` | stated, no instances yet | ships once, becomes `emerging` |
| `emerging` | 1–2 instances, still being tried | 3+ consistent instances, or explicit ratification |
| `established` | applied consistently; near-binding in review | — |
| `deprecated` | no longer applied; kept for history | — |
| `superseded` | replaced; `supersedes` points at the successor | — |

Enforce the ladder. A designer will often want to mark a fresh rule
`established` because they are confident in it. Confidence is not evidence. Set
it to `emerging`, note the confidence in the rationale, and promote it when the
third screen arrives. This is what makes the system's own history trustworthy
later — you can see which rules were *earned*.

Never delete a rule. Deprecate it and record what replaced it. The graveyard is
where the reasoning lives.

## Writing a good condition

The condition is the whole rule. Get it wrong and the rule fires on the wrong
cases forever.

- **Condition on data or context, never on a screen name.** "When the team directory
  page…" is not a rule. "When list items belong to two or more named groups…" is.
- **Make it decidable.** Someone reading the rule must be able to answer yes or no
  by looking at the design. "When the list feels dense" is not decidable.
- **Cover the complement.** Every `when` needs an `else`. A rule that only
  describes one branch guarantees that the other branch gets improvised.
- **Name the threshold.** "Several" and "a lot" become inconsistent screens.
- **One rule, one decision.** If a rule has two `then` clauses about unrelated
  properties, it is two rules.

## Worked example

A designer says:

> "If there's more than one group of list items, each group goes in its own card
> with the items listed inside. If there's no grouping and it's just a plain
> list, each item gets its own card with a gap between them."

That is a real rule, and it is also incomplete in three specific ways. The review
should ask before writing it down:

1. **Exactly one group.** The statement covers *more than one* and *none*. One
   named group is undefined. Does the group label survive?
2. **Nesting.** In the grouped case, items are inside a card. Are those items
   themselves cards? If so, this collides with any max-nesting rule.
3. **Transition.** A list can grow from one group to two. Does the layout reflow
   between the two branches, and is that acceptable?

Written up after those answers:

```markdown
---
id: RULE-LIST-001
name: Group-to-card containment
status: emerging
scope: system
applies-to: [list, card]
version: 1.0
since: 2026-08-30
governs: [card, list-item]
---

## Rule
**When** list items belong to two or more named groups,
**then** each group is contained in its own card, with the group name as the card
header and the group's items stacked inside it as plain rows — not as nested cards.

**Else** (items are ungrouped), each item is its own card, separated by
`space-3`, with no wrapping container.

## Rationale
The card boundary is the grouping signal, so grouped lists need no section
headers or dividers to be legible. In an ungrouped list every item is equally
top-level, so each one gets its own surface. This keeps exactly one meaning for
"card boundary" across both branches: *a card is one semantic unit*. Applying
per-item cards inside a group card would give the boundary two competing meanings.

## Boundaries
- **Zero items in a group**: the group card still renders, with its empty state.
  A named group that exists in the data is information.
- **Exactly one group**: treated as grouped. The card renders with its header.
  Chosen so a list that grows from one group to two does not reflow.
- **Zero groups, zero items**: single empty-state card, full width.
- **Large groups**: no cap; the card grows. Virtualize past ~100 rows.

## Exceptions
Inside an already-carded container (a modal body, a sidebar panel), drop one
level: grouped items use a header + divider instead of a nested card. Prevents
three-deep surface stacking.

## Evidence
| Screen | Date | Notes |
|---|---|---|
| Team directory | 2026-08-30 | three groups; origin of the rule |

## Conflicts with
RULE-SURF-002 (max nesting depth 2) — the exception clause above exists to
resolve it.

## Open questions
- Mobile: do grouped cards stay carded, or collapse to headers below 480px?
```

Note what the write-up added that the spoken version lacked: the one-group
boundary, an explicit no-nested-cards clause, an exception for already-carded
contexts, and a rationale that will let someone six months from now decide a case
neither of you anticipated. **That gap is the entire value of the intake process.**
