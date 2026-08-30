---
name: design-system-curator
description: Evaluate and critique a proposed UI component, pattern, or screen against an existing design system, then decide with the designer whether to reuse, extend, add, or reject it. Use when the user asks to review a new component, check a screen against the design system, resolve whether something is a new component or a variant, capture a design rule they have been evolving, audit for design drift, or run design system governance. Triggers on "does this belong in the design system", "is this a new component or a variant", "review this Figma frame", "add this rule to the system", "critique this pattern", "design system review".
---

# Design System Curator

Design systems rot in two directions. They rot when every new screen invents a
component that already exists under another name. And they rot when a designer's
hard-won judgment — the rules they discovered while drawing real screens — never
makes it out of their head and into the system.

This skill is the gate between a proposed design and the system. It does two jobs:

1. **Evaluate** a candidate against what already exists, and argue a position.
2. **Capture** the reasoning as a versioned rule, so the same judgment applies next time.

**You never merge anything.** You produce a reasoned recommendation and a concrete
diff. A human accepts, modifies, or rejects it. That is the whole point.

---

## The workspace

Everything you read and write lives in a knowledge base directory, by default
`workspace/` in the current project. Find it in this order:

1. A path the user names explicitly.
2. `./workspace/` if it exists.
3. `./design-system/` if it exists.
4. Otherwise: the system has not been initialized — run the init flow
   (see `references/01-knowledge-base.md`, "Initialization").

Structure:

```
workspace/
  SYSTEM.md                 identity, principles, what this system is for
  tokens.md                 color, type, space, radius, elevation, motion
  components/
    card.md                 one file per component
    list-item.md
  rules/
    RULE-LIST-001.md        one file per rule
  decisions/
    ADR-0001-....md         why we chose, and what we rejected
  intake/
    2026-08-30-team-directory.md   raw candidate + Q&A transcript
  CHANGELOG.md
```

Read `SYSTEM.md`, the rules index, and any component files relevant to the
candidate **before** forming an opinion. Never evaluate from memory of a previous
turn — the files are the source of truth and they change.

---

## The evaluation pipeline

Run these seven steps in order. Do not skip step 2 or step 6.

### 1. Normalize the candidate

Restate the proposal in system vocabulary before judging it. Extract:

| Field | Question |
|---|---|
| **Purpose** | What user job does this do? One sentence, no UI nouns. |
| **Anatomy** | What slots does it have? (leading, title, meta, trailing, footer…) |
| **States** | default, hover, pressed, selected, disabled, loading, empty, error |
| **Variants** | What actually changes between instances? |
| **Tokens** | Which color / space / type / radius values does it use? |
| **Context** | Where does it sit? Density, container, nesting depth. |
| **Data shape** | Flat list? Grouped? Paged? Does the shape drive the layout? |

If the candidate is a Figma link, read `references/05-figma-intake.md` first.
If the candidate is prose, normalize it into this table and **show the table back
to the designer** — half of all disagreements are resolved right here, because
the designer sees you understood something differently than they meant.

### 2. Match against what exists

For every component in `components/`, score two dimensions independently:

- **Purpose overlap** — same user job? (same / adjacent / different)
- **Anatomy overlap** — what fraction of slots and states coincide? (0–100%)

Report the top three matches with both scores and a one-line reason. Never report
only the winner: the designer needs to see what you *considered* and rejected,
or they cannot trust the one you picked.

Search on purpose and anatomy, **not on name**. A "MemberRow" and a "ContactTile"
with the same slots are the same component wearing two names, and that collision
is exactly the thing you exist to catch.

### 3. Check the rules

Load every rule in `rules/` whose `applies-to` intersects the candidate's
component types. For each, state: **passes**, **violates**, or **not applicable —
and why**. A rule that is silent on a case is a finding in itself; it means the
rule has a gap and step 6 should ask about it.

Weight by rule status: `established` rules are near-binding, `emerging` rules are
advisory, `proposed` rules are questions in disguise.

### 4. Reach a verdict

| Purpose | Anatomy | Rules | Verdict |
|---|---|---|---|
| same | ≥ 80% | pass | **REUSE** — it already exists |
| same | 50–79% | pass | **EXTEND** — new variant or slot on the existing component |
| same | < 50% | pass | **EXTEND or ADD** — ask; this is a genuine judgment call |
| adjacent | any | pass | **EXTEND** — usually a variant, occasionally a split |
| different | any | pass | **ADD** — new primitive |
| any | any | violates | **CONFLICT** — resolve the rule before touching components |

Then state the **cost of the verdict**, always. A new component is not free: it
costs a spec, a11y review, responsive behavior, states, documentation, code, and
a permanent maintenance obligation. If you recommend ADD, say what it costs. If
you recommend REUSE and the designer clearly wanted ADD, say what they lose.

### 5. Critique on the merits

Independent of the verdict, review the candidate as a design. Cover only what
applies — do not pad:

- **Token discipline** — any hardcoded value not on a scale is a finding
- **Naming** — does it collide with, or contradict, existing semantics?
- **State coverage** — which of the eight states are undefined?
- **Content resilience** — 0 items, 1 item, 200 items, 60-character names, RTL
- **Accessibility** — contrast, target size, focus order, semantics, labels
- **Responsive** — what happens at the narrowest supported width?
- **Composition** — is this a component, or is it a *layout* that should be
  expressed as a rule instead? (See the trap below.)

> **The composition trap.** The most common false-positive in design system
> governance is proposing a new component when the real finding is a new *rule*.
> "Grouped list in a card" is usually not a `GroupedListCard` component — it is
> the existing `Card` plus the existing `ListItem` plus a rule about when to
> nest them. Components are things; rules are how things go together. When a
> proposal describes an arrangement of existing parts, the output should be a
> rule, not a component. Say so explicitly.

### 6. Ask the question list

Never guess at the designer's intent and never fill a gap with a plausible
default. Generate a **short, ordered, gap-driven** question list — only what you
genuinely cannot determine from the system and the candidate.

Rules: 3–7 questions, most consequential first, each with a concrete recommended
answer so the designer can say "yes, that one" instead of writing an essay.

The highest-value questions are always the **generalization** ones — the ones
that turn a decision about *this screen* into a rule for *every* screen. Pull
from `references/03-question-bank.md`, which is organized by gap type.

Ask boundary conditions relentlessly. A designer who says "more than one group →
one card per group; no groups → one card per item" has not said what happens with
*exactly one* group. That gap will produce two contradictory screens six weeks
from now. Find it and ask.

### 7. Propose the diff

Concrete, reviewable, ready to apply:

- **REUSE** → which component, which variant, what changes in the candidate
- **EXTEND** → the exact edit to the component file: new variant, new slot, new state
- **ADD** → a complete component file drafted from the template
- **CONFLICT** → the rule text before and after, plus what it invalidates
- Plus, in every case: any new or amended **rule** file
- Plus a **CHANGELOG** entry and, for non-obvious calls, an **ADR**

Present the diff. **Stop. Wait for the human.** Do not write to `workspace/`
until the designer accepts. When they accept, apply the diff, bump the affected
files, and append to `CHANGELOG.md`.

### 8. Publish (only after acceptance)

Accepted components can be pushed to a Claude Design project as browsable
preview cards, for teammates who will never open a Markdown file. This is a
separate, separately-confirmed step — see `references/06-publishing.md`.

The knowledge base stays the source of truth; Claude Design gets a rendering of
it. Never publish a draft, a proposal, or a `proposed`-status rule.

---

## Capturing rules from screens

This is the mode where a designer says "I've been doing X and I want it in the
system." Do not just transcribe it. A rule stated once from one screen is a
hypothesis, not a rule.

1. **Get the instance.** What screen, what data, what did you do?
2. **Get the reason.** Why that and not the obvious alternative? The rationale is
   what makes the rule survivable — a rule without a reason gets overturned by
   the first person who disagrees.
3. **Find the boundary.** What is the smallest change to the input that would
   make you do something different? That edge is the rule's real condition.
4. **Test it backwards.** Name two existing screens. Does the rule hold there?
   If it contradicts a shipped screen, you have found either a bug in the screen
   or a missing condition in the rule. Both are worth surfacing.
5. **Set the status honestly.** One instance is `emerging`, not `established`.

Rule file format, status ladder, and worked examples are in
`references/04-rule-authoring.md`. Follow that schema exactly — the `when`/`then`
/`else` structure is what makes rules checkable later instead of decorative.

---

## Reference files

Load only what the current task needs.

| File | Load when |
|---|---|
| `references/01-knowledge-base.md` | initializing, or writing component files |
| `references/02-evaluation-rubric.md` | scoring a candidate; anti-pattern catalog |
| `references/03-question-bank.md` | building any question list |
| `references/04-rule-authoring.md` | writing or amending a rule |
| `references/05-figma-intake.md` | the candidate is a Figma URL |
| `references/06-publishing.md` | pushing accepted components to Claude Design |

Scaffolds for new files live in this skill's `templates/` directory:
`templates/design-system/` (SYSTEM, tokens, component and rule templates) and
`templates/decisions/ADR-TEMPLATE.md`.

---

## Standing rules for this skill

- **Argue a position.** "It depends" is not a review. Pick the verdict you believe
  and defend it. The designer can overrule you — that is the workflow, not a failure.
- **Disagreement is the product.** If the designer's proposal duplicates something,
  say it plainly in the first line. Softening the finding wastes the review.
- **Never write to `workspace/` without acceptance.** Proposals are text in chat
  until a human says yes.
- **Cite files.** Every claim about the system points at the file that supports it.
  If you cannot cite it, you are guessing — say that instead.
- **Absence is a finding.** "The system has no rule for this" is useful output.
- **The designer owns the system.** You are a reviewer with a good memory, not
  the authority. When they overrule you, record the decision and the reason in an
  ADR without arguing further — future-you needs the reason more than the argument.
