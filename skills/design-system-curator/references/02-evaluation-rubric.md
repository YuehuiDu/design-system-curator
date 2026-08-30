# Evaluation rubric

## Scoring the two dimensions

**Purpose overlap** is judged on the user's job, not the visual result.

| Score | Meaning | Test |
|---|---|---|
| same | identical job | swapping them would not change what the user accomplishes |
| adjacent | same job, different context or density | a variant could bridge them |
| different | different job | one could not substitute for the other at any size |

**Anatomy overlap** is the fraction of slots + states that coincide.

```
anatomy_overlap = (shared slots + shared states) / (union of slots + states)
```

Count honestly. A candidate with a `trailing` slot the existing component lacks
scores lower, but "add a trailing slot" is a one-line extension — so report the
*gap* alongside the score, because the size of the gap is what decides between
EXTEND and ADD, not the score itself.

## When the table does not decide it

The rubric in `SKILL.md` covers the ordinary cases. These are the hard ones:

**High anatomy overlap, different purpose.** Two components that look identical
but do different jobs. Keep them separate. Visual convergence is a coincidence
that will diverge the moment one job changes. Note the visual similarity as a
consistency asset, not a merge candidate.

**Same purpose, wildly different anatomy.** Usually means the existing component
is under-specified, not that a new one is needed. Investigate whether the
existing component's spec was written from a single screen.

**The proposal is a layout, not a thing.** See the composition trap. Output a
rule instead of a component.

**The proposal is a content type.** `InvoiceCard`, `ProductCard`, and `OrderCard`
are one `Card` with three content compositions. Components encode structure;
they must not encode domain content. This is the single most common source of
component sprawl.

## Anti-pattern catalog

Check every candidate against these. Report by name so the designer builds a
shared vocabulary for the failure modes.

| Anti-pattern | Signature | What to do |
|---|---|---|
| **Component sprawl** | new component differs only in padding, color, or content | EXTEND with a variant, or nothing at all |
| **Domain leakage** | name contains a business noun (Invoice, Product, Subscriber) | rename to structure; content is composition |
| **Variant explosion** | more than ~6 variants, or variants that multiply combinatorially | some variants are slots; some are separate components |
| **Boolean pileup** | `isCompact isBordered hasIcon isSelected …` | replace with one `variant` enum plus slots |
| **Orphan token** | a hex, px, or ms value not on any scale | either extend the scale deliberately or use the nearest step |
| **Snowflake spacing** | 14px between 12 and 16 | almost always drift; ask before extending the scale |
| **Screen-shaped rule** | rule text names a specific screen or feature | generalize the condition, or mark it `local` and scope it |
| **Silent override** | candidate contradicts an established rule without saying so | CONFLICT — resolve the rule first |
| **State amnesia** | only default state specified | list the missing states as blocking questions |
| **Nesting drift** | card inside card inside card | needs an explicit max-depth rule |
| **Name collision** | reuses a name that already means something else | rename; ambiguous names cost more than long ones |
| **Premature primitive** | proposed for the system after appearing once | keep it local until a second instance justifies promotion |

## The cost statement

Every verdict carries a cost. State it in one or two lines; never let ADD look free.

- **ADD** costs: spec, all states, responsive behavior, a11y review, docs, code,
  a Figma component, and permanent maintenance. Roughly, the second-most expensive
  thing a design system can do.
- **EXTEND** costs: variant surface area, more conditional logic, a harder
  component to explain. Cheap now, compounding later.
- **REUSE** costs: the candidate design bends to fit. Name exactly what the
  designer gives up — if the loss is real, they deserve to weigh it.
- **CONFLICT** costs: a rule change invalidates shipped screens. List which ones.

## Output format

Keep reviews scannable. Long reviews do not get read, and an unread review
changed nothing.

```markdown
## Verdict: EXTEND — `Card` gains a `grouped` variant

One-line reason.

### What exists already
| Component | Purpose | Anatomy | Note |
|---|---|---|---|
| Card | same | 78% | missing a group-header slot |
| Panel | adjacent | 41% | page-level, wrong altitude |
| ListItem | different | 12% | the contents, not the container |

### Rule check
- RULE-LIST-001 (established) — **violates**: … 
- RULE-SURF-002 (emerging) — passes
- No rule covers nesting depth here. **Gap.**

### Critique
- 3 of 8 states undefined (loading, empty, error)
- `#F4F6F8` is not on the surface scale — nearest is `surface-subtle` `#F5F7F9`
- 200-item group has no defined overflow behavior

### Cost
A new component here would cost … Extending costs … 

### Questions  (blocking marked ▲)
1. ▲ What happens with exactly one group? …
2. …

### Proposed diff
…
```
