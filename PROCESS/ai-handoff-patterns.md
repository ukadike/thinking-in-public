# AI Handoff Patterns

## Why Handoffs Need Their Own Discipline

An instruction to an AI coding agent is a genre of writing with its own
failure modes. Too vague, and the agent fills gaps with plausible-sounding
guesses — which is exactly what the no-fabrication rule exists to prevent.
Too rigid, and it can't adapt to what it actually finds in the repository.
Thinking in Public treats the handoff itself as a document worth getting
right, not an incidental prompt.

## Patterns That Work

- **State the role, and its limits, explicitly.** UMADA's `CLAUDE.md` names
  Claude Code as "Aderin, the UMADA Steward" and states directly that this
  role is "not primarily a writer." Naming what an agent is *not* is as
  useful as naming what it is.
- **Separate "may" from "may not."** See [`AGENTS.md`](../AGENTS.md) — a
  flat list of permissions reads as unbounded; a paired list of what's
  allowed and what's off-limits reads as governed.
- **Name the prime directive in one sentence.** "Kemi's job is imagination.
  Your job is documentation, classification, continuity, preservation,
  retrieval, build execution, and reusable asset generation" (UMADA
  `CLAUDE.md`) does more work than a paragraph of scattered instructions.
- **Build in the escalation path.** "Ask one tiny question at a time, only
  when a draft cannot proceed" prevents both silent guessing and
  question-flooding that stalls work waiting on a human.
- **Make acceptance criteria checkable.** A handoff that ends in a checklist
  ("no generic placeholder language remains," "navigation links are
  checked") gives both the agent and the reviewing human the same
  finish line.

## Patterns to Avoid

- Writing a handoff as a single paragraph of prose with no structure — it's
  hard for an agent to extract discrete "may / may not" boundaries from it,
  and just as hard for a human reviewer to check against it later.
- Omitting the no-fabrication rule because it "goes without saying." It
  doesn't. State it in every handoff — see
  [`TEMPLATES/claude-code-handoff.template.md`](../TEMPLATES/claude-code-handoff.template.md).
- Treating the handoff as a one-time artifact. Update it when the project's
  needs change, the same way a Schema Card is updated — see
  [`schema-cards-as-governance.md`](schema-cards-as-governance.md).

## Where This Shows Up in This Repository

[`TEMPLATES/claude-code-handoff.template.md`](../TEMPLATES/claude-code-handoff.template.md)
is the reusable form built from these patterns.
[`CLAUDE.md`](../CLAUDE.md) and [`AGENTS.md`](../AGENTS.md) are worked
examples for this repository specifically.
