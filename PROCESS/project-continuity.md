# Project Continuity

## The Failure This Guards Against

A project loses continuity when the next person (or the next AI session)
to touch it can't tell why things are the way they are — why a spelling was
locked, why a feature was scoped out, why a claim was retracted. Without
that context, work either stalls waiting for someone to remember, or moves
forward by guessing, which quietly overwrites decisions that were actually
settled for a reason.

Thinking in Public treats continuity as something to actively preserve, not
something that survives on its own.

## What Preserves Continuity

- **Decision records**, so a choice and its reasoning are findable later —
  see [`TEMPLATES/decision-record.template.md`](../TEMPLATES/decision-record.template.md).
- **Canon status labels** (`LOCKED / PROBABLE / EMERGING / OPEN QUESTION /
  RETIRED`, as used in UMADA) so it's clear at a glance what's settled and
  what isn't, preventing settled decisions from being reintroduced as live
  variants.
- **`AWAITING FRAGMENT` as a permanent, honest state**, rather than a gap
  quietly filled with a plausible guess.
- **Schema Cards updated after major changes**, so the governing document
  never drifts out of sync with the project it describes — see "Done Means"
  in [`SCHEMA_CARD.md`](../SCHEMA_CARD.md).
- **Research logs that keep dead ends**, not just findings — a dead end
  recorded saves the next person from re-walking it.

## Continuity Across AI Sessions Specifically

Every AI coding session starts cold — it has no memory of a previous
session unless the repository tells it. This makes continuity the
repository's job, not the agent's. A well-maintained Schema Card, decision
record set, and research log let a new session pick up real context in
minutes instead of guessing or re-deriving decisions that were already made.
This is the practical reason [`AGENTS.md`](../AGENTS.md) requires checking
for a Schema Card before substantial work begins.

## How This Method Itself Stays Continuous

Thinking in Public is subject to its own rule. Changes to the method —
new templates, revised governance, new examples — go through
[`WORKFLOW.md`](../WORKFLOW.md) steps 9 and 10 like any other project:
logged as a decision, reflected in this repository's own
[`SCHEMA_CARD.md`](../SCHEMA_CARD.md). The method does not get to skip the
discipline it asks other projects to follow.
