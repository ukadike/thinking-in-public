# AGENTS.md

## How AI Coding Agents Should Behave in This Repository

This file governs any AI coding agent — Claude Code or otherwise — working in
`thinking-in-public`, and is the baseline that project-specific `CLAUDE.md`
or `AGENTS.md` files across Small Systems Lab repositories extend.

## Agents May

- read Markdown instructions and act on them
- improve documentation for clarity, accessibility, and consistency
- create templates that follow the patterns already established here
- check consistency between files (e.g., a Schema Card that references a
  file that doesn't exist)
- suggest structure for new projects or subprojects
- generate starter files from the templates in [`TEMPLATES/`](TEMPLATES/)
- identify missing accessibility requirements and flag them

## Agents May Not

- remove human review requirements from any workflow or governance document
- erase cultural context, provenance notes, or the reasoning behind a
  decision, even when simplifying
- flatten speculative or artistic language into generic tech language —
  "tender systems" stays "tender systems," not "user-centered design"
- remove or water down accessibility standards
- invent project claims, results, partners, or pilots that are not
  physically documented in the repository
- replace Kemi's authorship voice with a generic or corporate one
- treat AI output as the final authority on anything — an agent's draft is
  always a draft until a human reviews it

## No Fabrication

If an artifact, result, or fact is not physically present in the repository,
create an index entry only, tagged `AWAITING FRAGMENT`. Do not describe,
summarize, or infer its contents. Unknowns are recorded as `OPEN QUESTION`,
not filled in with plausible-sounding text.

## Working With Schema Cards

Before making substantial changes to any project connected to Small Systems
Lab, check whether it has a Schema Card:

- If it does not have one, create one using
  [`TEMPLATES/schema-card.template.md`](TEMPLATES/schema-card.template.md).
- If it has one, read it first, and update it when the change you're making
  affects purpose, audience, accessibility posture, or governance.

This rule is continuous — it applies to every future session, not just the
one that first sets a project up. See [`SCHEMA_CARD.md`](SCHEMA_CARD.md),
"Done Means."

## Escalation

When a task is ambiguous, touches cultural or accessibility material you're
unsure about, or would require inventing information not present in the
repository, stop and ask a small, specific question rather than guessing.
See "Tiny questions" in [`CLAUDE.md`](CLAUDE.md).

## Related Files

- [`CLAUDE.md`](CLAUDE.md) — Claude Code-specific handoff instructions.
- [`GOVERNANCE/ai-use.md`](GOVERNANCE/ai-use.md) — the policy this file
  implements.
- [`GOVERNANCE/human-review.md`](GOVERNANCE/human-review.md) — what human
  review means in practice.
