# Question bank

## How to build a question list

Do not ask all of these. Ask the 3–7 that close the gaps blocking *this* decision.

Rules for a good list:

- **Gap-driven.** If the answer is inferable from `workspace/`, do not ask it.
  Asking a designer something the system already records tells them the system
  is not being read, and they stop trusting it.
- **Ordered by consequence.** The question whose answer changes the verdict goes
  first. Mark it ▲ blocking.
- **Each carries a recommendation.** Give your proposed answer and one line of
  reasoning. The designer's job should be to confirm or correct, not to compose.
- **Answerable in a phrase.** If it needs a paragraph, it is two questions.
- **State the consequence.** "If A, then the rule reads X; if B, it reads Y."
  Designers answer far more decisively when they can see what the answer buys.

Format:

```markdown
1. ▲ **Exactly one group — card or plain list?**
   Recommendation: treat it as grouped (one card). Consistent with the multi-group
   case, so a list that grows from one group to two does not reflow.
   → If plain instead, the rule needs a threshold at n ≥ 2 and a transition spec.
```

## A. Purpose and scope

- What user job does this do that nothing existing does?
- Where else in the product would this appear? Name two screens.
- Is this a component, or an arrangement of existing components? *(the composition trap)*
- Should this live in the system, or stay local to this feature for now?
- If we did nothing, what breaks?

## B. Anatomy and slots

- Which parts are required and which are optional?
- Which slots accept arbitrary content vs. a fixed type?
- What is the maximum content each slot tolerates before truncating or wrapping?
- Can it nest inside itself? To what depth?
- What sits *outside* the boundary vs. inside it? *(the most common cause of
  inconsistent implementations)*

## C. Variants and states

- What actually differs between instances — structure, or just content?
- Should this be a variant, a slot, or a separate component?
- Which of default / hover / pressed / selected / disabled / loading / empty /
  error are defined? What do the undefined ones do today?
- Is there a selected state, and can multiple be selected at once?
- Does the empty state belong to this component or its container?

## D. Data and layout coupling  *(where most real rules live)*

- Does the shape of the data change the layout? How?
- What are the thresholds — at what count does the layout change?
- What happens at 0, 1, and 200 items?
- Is order meaningful? Can the user change it?
- Grouped data: are groups ever empty? Are they collapsible? Can they be reordered?
- Are group labels required, or can a group be anonymous?

## E. Layout, spacing, density

- What is the spacing inside vs. between? Which tokens?
- Does this change at higher density, or is density out of scope?
- What is the min and max width before it breaks?
- What does it do at the narrowest supported viewport?
- Is the container fixed-height with internal scroll, or does it grow?

## F. Interaction

- What is clickable — the whole surface, or the affordances inside it?
- If both, how does the user tell the difference?
- Are there hidden actions (hover-revealed, long-press, overflow menu)? What is
  the touch equivalent?
- Is there a destructive action here, and is it confirmed?
- Keyboard: what is the focus order, and is it a single tab stop or many?

## G. Content resilience

- Longest realistic string in each slot? Truncate, wrap, or scroll?
- What if an optional slot is empty — collapse or reserve space?
- Localization: does this survive a language that runs 40% longer? RTL?
- What renders while data is loading — skeleton, spinner, or last value?

## H. Accessibility

- What is the semantic role — list, table, group of buttons?
- Does the visual grouping need a programmatic equivalent?
- Contrast of text and non-text against its actual background?
- Minimum target size for the interactive parts?
- What does a screen reader announce on entry?

## I. Naming

- What do you call this out loud, in a meeting?
- Does that name already mean something else in the system?
- Does the name describe structure or content? *(structure is required)*

## J. Generalization  — turning a screen decision into a system rule

**These are the highest-value questions in this document.** Ask them whenever a
designer describes something they have been doing. They are what converts habit
into a rule other people can follow.

- Is this a property of the **data** (grouped vs. flat), the **screen**, or the
  **product**? A rule that is really about one screen must be scoped, not promoted.
- What is the smallest change to the input that would make you do something
  different? *(That edge is the rule's actual condition — not what they said first.)*
- **Boundary sweep**: what happens at zero, at exactly one, at the maximum?
  A rule stated for "more than one" almost never specifies "exactly one."
- Name two existing screens. Does the rule hold there? If not — is the screen
  wrong, or is the rule missing a condition?
- What would make you break this rule on purpose? That answer is the exception clause.
- If a teammate applied this rule literally without asking you, where would they
  get it wrong? *(This surfaces the tacit part — the part worth writing down.)*
- Does this compose with existing rules, or does it contradict one? Which?
- On mobile, does the rule still hold?
- Confidence: is this settled, or are you still trying it out? *(Sets the status
  honestly — an `emerging` rule that is labeled `established` is worse than no rule.)*

## K. Closing the review

- Verdict accepted, modified, or rejected?
- If rejected: what is the actual constraint I missed? *(This is the most
  valuable answer in the whole process — record it in an ADR.)*
- Should this decision bind future cases, or is it a one-off?
