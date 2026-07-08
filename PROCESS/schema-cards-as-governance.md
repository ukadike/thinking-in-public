# Schema Cards as Governance

## The Problem Schema Cards Solve

A project accumulates governance concerns as it grows — who this is for,
what accessibility requires, what an AI agent may and may not do, what
ethical constraints apply — and those concerns tend to scatter across
separate documents, or worse, live only in someone's memory. By the time a
new collaborator or a new AI session arrives, there's no single place that
says what the project actually is and what governs it.

A Schema Card is that single place. It is deliberately not a design
document, a technical spec, or a style guide — it's the bridge between all
of those: human intent, AI/code execution, accessibility requirements,
ethics and governance, project identity, and research purpose, in one
reusable document.

## Why "Card," Not "Document"

The name is intentional. A card is meant to be checked, not read once and
filed away. It's short enough to review at the start of a work session and
specific enough to actually constrain what happens in that session. See
[`TEMPLATES/schema-card.template.md`](../TEMPLATES/schema-card.template.md)
for the reusable form.

## What Makes a Schema Card Governance, Not Just Description

Three things:

1. **It's checked before work starts.** [`AGENTS.md`](../AGENTS.md) and
   every project `CLAUDE.md` require checking for a Schema Card before
   substantial changes — creating one if it doesn't exist, updating it if it
   does.
2. **It names what AI tools may and may not do**, specifically, in the "AI
   Handoff Rules" section — not as a general policy elsewhere, but attached
   to the project it governs.
3. **It defines "done."** The "Done Means" section is a gate, not a
   suggestion: a change isn't complete until the card, navigation,
   accessibility, ethics, and human review are all accounted for.

## The Cost of Skipping This

Without a Schema Card, governance concerns get relitigated project by
project, or worse, forgotten until something goes wrong — an accessibility
gap shipped, a claim published that wasn't actually true, an AI agent given
implicit authority no one meant to grant it. The card is cheap to write and
expensive to have skipped.

## Continuous Application

This isn't a one-time setup step. Per [`SCHEMA_CARD.md`](../SCHEMA_CARD.md),
"Done Means," and the continuous rule in [`CLAUDE.md`](../CLAUDE.md), every
future session on a Small Systems Lab project checks the Schema Card again.
