# Markdown as Memory

## The Idea

A repository usually remembers what the code does. It rarely remembers why.
The reasoning behind a decision — the option that got rejected, the
constraint that shaped a design, the thing left deliberately unfinished —
lives in a person's head, a closed pull request, or a chat log that expires.
Markdown as memory is the practice of writing that reasoning down, in the
repository, in plain text, so it survives the people and sessions that
produced it.

## Why Markdown Specifically

- **No build step.** Anyone — a collaborator, a funder, a future AI agent —
  can read it without running anything.
- **Versioned alongside the work it describes.** A decision record sits next
  to the code or content it governs, not in a separate wiki that drifts out
  of sync.
- **Legible to AI coding agents.** The same file that documents intent for a
  human is directly usable as context for an agent picking up the work
  later — see [`ai-handoff-patterns.md`](ai-handoff-patterns.md).
- **Low ceremony.** Headings, lists, and plain sentences are enough. The
  format doesn't compete with the content for attention.

## What Gets Remembered

Not everything belongs in a permanent file, but several categories reliably
do:

- **Decisions**, especially ones likely to be revisited or second-guessed —
  see [`TEMPLATES/decision-record.template.md`](../TEMPLATES/decision-record.template.md).
- **Open questions**, held explicitly as `OPEN QUESTION` rather than quietly
  dropped.
- **Research findings and dead ends**, logged as they happen — see
  [`TEMPLATES/research-log.template.md`](../TEMPLATES/research-log.template.md).
- **Project identity and constraints**, consolidated in a Schema Card — see
  [`schema-cards-as-governance.md`](schema-cards-as-governance.md).

## The Discipline This Requires

Writing things down is easy to defer. Markdown as memory only works if it's
treated as part of the work, not an optional extra done later "if there's
time" — because there rarely is, and by then the reasoning is gone. This is
why [`WORKFLOW.md`](../WORKFLOW.md) puts documentation steps before and
during the build, not only after.

## What This Is Not

It is not exhaustive logging of every micro-decision. The goal is continuity
for the decisions that matter — the ones a future reader would otherwise
have to reconstruct, guess at, or accidentally reverse.
