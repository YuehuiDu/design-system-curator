# Design System Curator

A Claude Code plugin that reviews proposed UI against your design system — and,
more importantly, captures the rules you have been evolving in your head while
drawing real screens.

Design systems rot in two directions:

- Every new screen invents a component that already exists under another name.
- The designer's hard-won judgment never leaves their head, so nobody else can apply it.

This plugin is a gate between a proposed design and the system. It argues a
position, shows its work, and hands the decision to you. **It never merges
anything on its own.**

---

## What it actually does

Give it a Figma frame or a description of something new. It will:

1. **Normalize** the candidate into system vocabulary and show that back to you —
   half of all design disagreements are just a misread spec.
2. **Match** it against every component you have documented, scoring *purpose*
   and *anatomy* separately, and report the top three candidates — not just the
   winner, so you can see what it considered and rejected.
3. **Check** it against your rules, weighted by how much evidence each rule has.
4. **Decide**: REUSE / EXTEND / ADD / CONFLICT — with the cost of that verdict
   stated, so a new component never looks free.
5. **Critique** on the merits: token discipline, missing states, content
   resilience, accessibility, naming, and a catalog of named anti-patterns.
6. **Ask** a short, gap-driven question list — only what it genuinely cannot
   determine, ordered by consequence, each with a recommended answer.
7. **Propose a diff** — and stop, until you accept it.

## The part that matters most

`/ds-intake` turns a habit into a rule.

You say:

> "If there's more than one group of list items, each group goes in its own card
> with the items inside. If it's a plain ungrouped list, each item gets its own
> card with a gap between them."

It does not just write that down. It finds what is missing:

- **Exactly one group?** You covered "more than one" and "none." The single-group
  case is undefined — and that gap will produce two contradictory screens later.
- **Are the items inside a group card themselves cards?** If so, this collides
  with your nesting rule.
- **What happens when a list grows from one group to two?** Does the layout reflow?
- **Does it hold on mobile?**
- **What would make you break it on purpose?** That is the exception clause.
- **How many screens has this actually shipped on?** One instance is `emerging`,
  not `established`. Confidence is not evidence.

The answers become a versioned rule file with a `when` / `then` / `else`
condition, a rationale, explicit boundaries, an exception clause, and an evidence
log — checkable by the next review instead of decorative.

## Rules earn their status

| Status | Meaning |
|---|---|
| `proposed` | stated, no instances yet |
| `emerging` | 1–2 instances, still being tried — advisory in review |
| `established` | applied consistently — near-binding in review |
| `deprecated` / `superseded` | kept for history; never deleted |

Reviews weight rules by status. This is what lets the system say *"this
contradicts something you are still trying out — your call"* instead of treating
every rule as law.

---

# Setup

## Install as a plugin

```bash
/plugin marketplace add YuehuiDu/design-system-curator
```

Registers this repo as a plugin marketplace Claude Code can install from. Run
once. It only tells Claude where to look — nothing is installed yet.

```bash
/plugin install design-system-curator
```

Installs the plugin: the skill, all seven `/ds-*` commands, and the templates.
Restart your session afterwards so they load.

## Or install as a plain skill

No plugin machinery, and edits to the repo take effect immediately — useful
while you are still shaping the guidance.

```bash
ln -s "$PWD/skills/design-system-curator" ~/.claude/skills/design-system-curator
```

Symlinks the skill into your user-level Claude config, making it available in
every project you open. Run from the repo root.

```bash
for f in commands/ds-*.md; do ln -s "$PWD/$f" ~/.claude/commands/$(basename $f); done
```

Symlinks the seven slash commands the same way.

Swap `~/.claude/` for `.claude/` inside a project to scope it to that project
only. Restart your session either way — skills and commands load at startup.

```bash
rm ~/.claude/skills/design-system-curator ~/.claude/commands/ds-*.md
```

Uninstalls. Removes only the symlinks; the repo is untouched.

## Authorize publishing (optional)

```bash
/design-login
```

Grants design-system scopes so `/ds-publish` can write to your
[Claude Design](https://claude.ai/design) projects. Run once, from an
**interactive** terminal — it cannot run in a headless or SDK session. Skip this
if you are not publishing.

## Back your system with a private repo (optional)

```bash
git clone git@github.com:you/your-design-system.git workspace
```

Clones a private repo into `workspace/`. Because `workspace/` is gitignored, the
nested repo is invisible to this one — you commit design system changes from
inside `workspace/`, to its own remote.

> **Do not use a git submodule for this.** A submodule records the private
> repo's URL in `.gitmodules`, which *is* committed — so the name and location of
> your private design system would be published in this repo's public history.
> A plain nested clone leaks nothing.

---

# Commands

Seven commands. Two of them write to your knowledge base, one writes off your
machine, and all three stop for confirmation first.

| Command | One line | Writes? |
|---|---|---|
| [`/ds-init`](#ds-init) | create the knowledge base | `workspace/` |
| [`/ds-evaluate`](#ds-evaluate) | review a candidate against the system | on approval |
| [`/ds-intake`](#ds-intake) | turn a habit into a versioned rule | on approval |
| [`/ds-rules`](#ds-rules) | list or inspect rules | no — read-only |
| [`/ds-decide`](#ds-decide) | record a decision as an ADR | `workspace/decisions/` |
| [`/ds-publish`](#ds-publish) | push accepted components to Claude Design | off-machine |
| [`/ds-audit`](#ds-audit) | find drift, gaps, contradictions | no — read-only |

---

### `/ds-init`

```bash
/ds-init
/ds-init https://figma.com/design/abc/Library
/ds-init ./src/styles/tokens.css
```

**Creates `workspace/`** — your knowledge base — and interviews you to fill it.
The optional argument is a source to ingest: a Figma library, a token file, a
CSS custom-property block, a Storybook.

Values from a source are ingested **verbatim**; usage rules are not ingested at
all. Tools can show what exists, but only you know why. Anything pulled in this
way is marked `rules-documented: false` until somebody states how to use it.

It fills `SYSTEM.md` (principles, platforms, constraints), `tokens.md` (the
scales), and five or six of your most-used components. Then it stops. It leaves
`rules/` empty on purpose — a rule invented before a screen exists is a guess.

**Run it once, per design system.** The result is deliberately incomplete;
`/ds-evaluate` and `/ds-intake` are how it grows.

---

### `/ds-evaluate`

```bash
/ds-evaluate https://figma.com/design/abc/Activity-Feed
/ds-evaluate a card that holds a grouped list with a collapsible header
/ds-evaluate ./src/components/GroupedList.tsx
```

**The main review.** Runs the full seven-step pipeline and ends with a verdict:

| Verdict | Meaning |
|---|---|
| **REUSE** | it already exists — here is which component, and what your design gives up to fit it |
| **EXTEND** | near-match — here is the exact variant or slot to add to the existing component |
| **ADD** | genuinely new — here is a complete drafted spec, and what it will cost you forever |
| **CONFLICT** | it breaks a rule — resolve the rule before touching any component |

You also get the three closest existing components with scores, a rule-by-rule
pass/violate/not-applicable check, a critique naming any anti-patterns it found,
and a question list with blocking items marked ▲.

**It stops after presenting the diff.** Nothing is written until you accept.

Figma URLs work best with the [Figma MCP server](https://developers.figma.com)
connected. Without it, pass a screenshot plus a description — the skill will say
so rather than guessing at structure it cannot see.

---

### `/ds-intake`

```bash
/ds-intake grouped lists get one card per group; plain lists get one card per item
/ds-intake destructive actions always sit on the right and always confirm
```

**Turns something you have been doing into a rule the system can check.** This
is the command that captures what is currently only in your head.

It will not simply transcribe you. It restates the rule as `when` / `then` /
`else`, then hunts for what is missing: the boundary cases (zero, exactly one,
the maximum), conflicts with rules you already have, and whether it holds on two
existing screens. If it contradicts something you shipped, you find out here.

Status is set by **evidence, not confidence**. One screen makes a rule
`emerging`, and it will say so plainly if you try to call it `established`
before it has earned it.

Output is a rule file. Written only after you accept it.

---

### `/ds-rules`

```bash
/ds-rules                    # index of every rule
/ds-rules RULE-LIST-001      # one rule in full
/ds-rules card               # every rule governing the Card component
```

**Read-only.** With no argument you get an index — id, name, status, scope,
what it applies to, evidence count — sorted with `established` first. Below it,
three flags: rules with enough evidence to be promoted, rules with open
questions, and pairs that look like they contradict each other.

Modifies nothing, ever.

---

### `/ds-decide`

```bash
/ds-decide keeping per-item cards inside groups on the activity feed — items are
individually draggable and the card boundary is the drag affordance
```

**Records a decision as an ADR**, including — especially — one that overrules
the review.

The most valuable field is *what the review did not know*. When you overrule a
recommendation, the constraint you had and it lacked is the thing that stops the
same wrong recommendation recurring. That is worth more than the decision itself.

Also captures what was rejected and why, what the decision invalidates, and
whether it binds future cases or is a one-off. If it changes a rule, the
amendment is proposed alongside it.

It records; it does not argue.

---

### `/ds-publish`

```bash
/ds-publish                  # everything stale
/ds-publish card             # one component
```

**Pushes accepted components to a [Claude Design](https://claude.ai/design)
project** as browsable, self-contained preview cards — for teammates who will
never open a Markdown file.

Your knowledge base stays the source of truth. Claude Design gets a rendering of
it, pushed **incrementally**: each component carries a spec hash, and unchanged
specs are skipped.

Guardrails, because this sends content off your machine:

- Drafts and proposals are never published. Only what you accepted.
- Every run shows its full path list and stops. Confirming one publish does not
  confirm the next.
- It never deletes a remote path just because you have no local counterpart —
  a teammate may own it.
- ADRs stay local by default. They record disagreement candidly, and that
  candour is for your team, not a browsable gallery.

Requires `/design-login` first.

---

### `/ds-audit`

```bash
/ds-audit
/ds-audit components/
```

**Reads the whole knowledge base and reports what is wrong with it:**
contradictions between rules, components that violate a rule governing them,
orphans (components used on fewer than three screens, rules with no evidence),
rules stalled in `emerging` that have earned promotion, coverage gaps
(undefined states, missing accessibility notes), and system-wide anti-patterns —
especially domain leakage and variant explosion.

Ends with the three highest-leverage fixes and why those three.

Read-only. Proposes nothing destructive.

---

# How the pieces fit

```
design-system-curator/                ← the engine. Public, generic, no product content.
  skills/design-system-curator/       SKILL.md, references, templates
  commands/                the seven /ds-* commands

workspace/                 ← YOUR system. Gitignored. Never published here.
  SYSTEM.md                identity, principles, constraints
  tokens.md                the scales
  components/              one file per component
  rules/                   one file per rule
  decisions/               ADRs
  intake/                  raw candidates and Q&A transcripts
  CHANGELOG.md

build/                     ← rendered previews for /ds-publish. Gitignored.
```

`workspace/` and `build/` are in `.gitignore` from the first commit. Nothing
about your product, your tokens, or your rules ends up in this repo.

## A normal week

```bash
/ds-evaluate <figma-url>     # new screen has something unfamiliar in it
/ds-decide <what you chose>  # you overruled the verdict; record why
/ds-intake <the pattern>     # the third instance — it is a rule now
/ds-rules                    # check whether it is ready to promote
/ds-publish                  # share what stabilized
```

## Design decisions in this tool

- **It argues.** "It depends" is not a review. It picks a verdict and defends it,
  and you overrule it — that is the workflow, not a failure.
- **It stops before writing.** Proposals are text in chat until a human says yes.
- **It cites files.** Every claim about your system points at the file behind it.
  No citation means it is guessing, and it says so.
- **Absence is a finding.** "Your system has no rule for this" is useful output.
- **Being overruled is the most valuable event.** `/ds-decide` records what the
  review did not know, which is what stops the same wrong recommendation recurring.

## License

MIT. See [LICENSE](LICENSE).
