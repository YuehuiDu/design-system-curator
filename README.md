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

## Install

```bash
/plugin marketplace add YuehuiDu/design-system-curator
```

```bash
/plugin install design-system-curator
```

Or install it as a plain skill — no plugin machinery required:

```bash
ln -s "$PWD/skills/design-system-curator" ~/.claude/skills/design-system-curator
for f in commands/ds-*.md; do ln -s "$PWD/$f" ~/.claude/commands/$(basename $f); done
```

Use `.claude/` inside a project instead of `~/.claude/` to scope it to one project.
Restart your Claude Code session afterwards so the new skill and commands load.

## Use

```bash
/ds-init
```

Sets up `workspace/` and interviews you for the essentials. Deliberately
incomplete — it grows one review at a time.

| Command | Does |
|---|---|
| `/ds-init` | scaffold and interview for a new knowledge base |
| `/ds-evaluate <figma-url \| description>` | full review of a candidate |
| `/ds-intake <describe a rule>` | turn a habit into a versioned rule |
| `/ds-rules [id \| component]` | index or inspect rules |
| `/ds-decide <decision>` | record an ADR, including one that overrules the review |
| `/ds-publish [component]` | push accepted components to a Claude Design project |
| `/ds-audit` | drift, gaps, contradictions across the whole system |

Figma URLs work best with the [Figma MCP server](https://developers.figma.com)
connected; without it, use a screenshot plus a description.

## Publishing to Claude Design

Once you accept a component into your local system, `/ds-publish` renders it as a
self-contained, token-driven preview card and pushes it to a
[Claude Design](https://claude.ai/design) design-system project — so teammates
who will never open a Markdown file can still browse the system.

The knowledge base stays the source of truth. Claude Design gets a rendering of
it, pushed **incrementally** — only components whose spec changed since their
last publish, tracked by a hash in each component's frontmatter.

Guardrails, because this sends content off your machine:

- Drafts and proposals are never published. Only what a human accepted.
- Every publish shows its full path list and stops for confirmation. Confirming
  one publish does not confirm the next.
- It never deletes a remote path just because you have no local counterpart —
  someone else may own it.
- ADRs stay local by default. They record internal disagreement candidly, and
  that candour is for your team, not a browsable gallery.

Requires design-system authorization: run `/design-login` once from an
interactive Claude Code terminal.

## Your design system stays yours

```
design-system-curator/     ← the engine. Public, generic, no product content.
  skills/  commands/  templates/

workspace/                 ← YOUR system. Gitignored. Never published.
  SYSTEM.md  tokens.md  components/  rules/  decisions/  CHANGELOG.md
```

`workspace/` is in `.gitignore` from the first commit. Nothing about your
product, your tokens, or your rules ends up in this repo.

### Backing `workspace/` with a private repo

If your system is shared with a team, or you just want it versioned, clone a
private repo into `workspace/`:

```bash
git clone git@github.com:you/your-design-system.git workspace
```

Because `workspace/` is gitignored, the nested repo is invisible to this one.
You commit and push design system changes from inside `workspace/`, on their own
history, to their own remote.

> **Do not use a git submodule for this.** A submodule records the private
> repo's URL in `.gitmodules`, which *is* committed — so the name and location of
> your private design system would be published in this repo's public history.
> A plain nested clone leaks nothing.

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
