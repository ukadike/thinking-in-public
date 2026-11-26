# AI Use

## Principle

AI coding agents are collaborators under human governance, not autonomous
decision-makers. This policy is the source that [`AGENTS.md`](../AGENTS.md)
and project-specific `CLAUDE.md` files implement in practice.

## What AI Tools Are For Here

- Drafting Markdown documentation, templates, and structure.
- Checking consistency across files (broken links, contradictory statements,
  missing Schema Cards).
- Executing well-scoped build tasks — creating files, restructuring folders,
  generating starter content from templates.
- Flagging gaps, especially in accessibility and governance coverage.

## What AI Tools Are Not For Here

- Deciding what is true. Facts, canon, and research claims come from the
  repository's actual contents or from a human with the standing to assert
  them — not from what sounds plausible.
- Speaking as the final authority on anything published under a project's
  name. See [`human-review.md`](human-review.md).
- Making consent, attribution, or cultural-sensitivity judgment calls
  independently. See [`consent.md`](consent.md).
- Smoothing away specific, intentional language because it reads as unusual
  or "too artistic" for generic technical documentation.

## No Fabrication

This is the load-bearing rule across every repository this method touches:
if an artifact is not physically present in the repository, an AI agent
creates an index entry only, tagged `AWAITING FRAGMENT`. It does not
describe, summarize, or infer contents it hasn't seen. Unknowns are recorded
as `OPEN QUESTION`, not filled in with something that sounds right.

## Scoping AI Work

Every project should have an explicit AI handoff (see
[`TEMPLATES/claude-code-handoff.template.md`](../TEMPLATES/claude-code-handoff.template.md))
stating what an agent may do, may not do, and what requires human review
before an agent begins substantial work. A vague handoff produces vague, or
overreaching, results.

## Escalation

When an AI agent hits a genuinely ambiguous decision — one that isn't
answerable from the repository's own content or sensible defaults — it asks
a small, specific question rather than guessing. See "Tiny questions" in
[`CLAUDE.md`](../CLAUDE.md).
