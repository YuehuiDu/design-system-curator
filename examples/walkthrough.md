# Walkthrough

A complete pass, from a habit in someone's head to a rule the system can check.
The design system in this example is fictional.

---

## 1. Capture the habit

```
/ds-intake When a list has more than one group, each group goes in its own card
with the items inside. If it's a plain ungrouped list, each item gets its own card
with a gap between.
```

The review restates it in `when` / `then` / `else` form, then pushes back:

> **Three gaps before this can be a rule.**
>
> 1. ▲ **Exactly one group — card or plain list?** You defined "more than one"
>    and "none." One named group is undefined.
>    *Recommendation:* treat it as grouped. A list that grows from one group to
>    two then does not reflow.
>    → If plain instead, the rule needs a threshold at n ≥ 2 **and** a spec for
>    what the transition looks like.
>
> 2. ▲ **Inside a group card, are the items themselves cards?** Your
>    `RULE-SURF-002` caps nesting at depth 2, so per-item cards inside a group
>    card would violate it.
>    *Recommendation:* plain rows inside the group card. Keeps one meaning for
>    "card boundary" — one semantic unit — across both branches.
>
> 3. **What is the largest group you expect?** No cap defined.
>    *Recommendation:* no structural cap, virtualize past ~100 rows.
>
> Non-blocking: does this hold below 480px? And what would make you break it
> on purpose?

The designer answers. The rule gets written with boundaries, an exception clause
for already-carded containers, and `status: emerging` — one screen of evidence,
which is a hypothesis, not a law.

## 2. Review the next screen

```
/ds-evaluate https://figma.com/design/.../Activity-Feed
```

Extracts from Figma, normalizes, and reports:

> **Verdict: EXTEND — `Card` gains a `grouped` variant.** Not a new component.
>
> **What exists already**
>
> | Component | Purpose | Anatomy | Note |
> |---|---|---|---|
> | Card | same | 78% | missing a header slot for the group name |
> | Panel | adjacent | 41% | page-level altitude, wrong here |
> | ListItem | different | 12% | the contents, not the container |
>
> **Rule check**
> - `RULE-LIST-001` (emerging) — **violates.** Three groups are present, but the
>   items inside each group are drawn as individual cards. The rule calls for
>   plain rows. This is also nesting depth 3, against `RULE-SURF-002`.
> - No rule covers what a group header does when the group is collapsible. **Gap.**
>
> **Critique**
> - `#F4F6F8` is not on the surface scale — nearest step is `surface-subtle`
>   `#F5F7F9`. *(orphan token)*
> - 5 of 8 states undefined: loading, empty, error, selected, disabled.
> - The frame shows 4 items per group. No overflow behavior defined at 200.
> - Two instances are detached from the library component — usually a signal that
>   the library component nearly fits, which is why the verdict is EXTEND.
>
> **Cost**
> Adding a `GroupedListCard` component would cost a full spec, 8 states,
> responsive behavior, an a11y review, docs, code, and permanent maintenance —
> for something that is `Card` + `ListItem` + a rule you already wrote. Extending
> `Card` with a `grouped` variant costs one variant and one slot.

Then the question list, then a concrete diff. **It stops there.**

## 3. Overrule it

Suppose the designer knows something the review does not:

```
/ds-decide Keeping per-item cards inside groups on the Activity Feed. Items are
individually actionable and reorderable by drag — the card boundary is the drag
handle affordance, which plain rows can't carry.
```

That writes an ADR recording the constraint the review missed — *drag affordance
requires a card boundary* — and proposes an amendment to `RULE-LIST-001`:

> **Exception**: when items within a group are individually draggable, they
> retain card boundaries. The drag affordance requires a discrete surface.
> Nesting depth 3 is permitted in this case only; `RULE-SURF-002` amended.

The rule got better because someone disagreed with it. That is the whole loop.

## 4. Watch it mature

```
/ds-rules
```

Three screens later, `RULE-LIST-001` has three pieces of evidence and shows up
flagged as ready to promote from `emerging` to `established`. From then on,
reviews treat it as near-binding — because it earned it, not because anyone
felt strongly about it in August.
