# WORKFLOW.md

## The Ten-Step Workflow

This is the process for applying [Thinking in Public](METHOD.md) to a real
project — a new repository, a new feature, or a significant revision of
existing work.

The steps are sequential the first time a project runs them, and cyclical
after that: step 10 feeds back into step 2.

### 1. Define the project purpose

Write, in plain language, what the project does, why it exists, and who it
serves. If you cannot state this in a few sentences, the project is not
ready for step 2.

### 2. Create a Schema Card

Copy [`TEMPLATES/schema-card.template.md`](TEMPLATES/schema-card.template.md)
into the project repository as `SCHEMA_CARD.md`. Fill in what you know.
Mark what you don't know as `OPEN QUESTION`. Do not fabricate answers to make
the card look complete.

### 3. Write the AI handoff

Copy [`TEMPLATES/claude-code-handoff.template.md`](TEMPLATES/claude-code-handoff.template.md)
and write explicit instructions for any AI coding agent that will work on
this project. State what the agent may do, what it may not do, and what
requires human review. See [`AGENTS.md`](AGENTS.md) for the baseline rules
that apply everywhere.

### 4. Define accessibility requirements

Use [`TEMPLATES/accessibility-checklist.template.md`](TEMPLATES/accessibility-checklist.template.md).
Accessibility is defined before design and code, not audited afterward.

### 5. Define ethical constraints

Note provenance requirements, consent boundaries, cultural sensitivities, and
anything that must never be fabricated, flattened, or automated without
review. Cross-reference [`GOVERNANCE/`](GOVERNANCE/).

### 6. Build or revise the repo

Do the work — by hand, with an AI coding agent, or both — governed by the
Schema Card, the AI handoff, and the accessibility and ethical constraints
already on record. The governance documents are written *before* this step
so the build has something to answer to.

### 7. Test navigation and usability

Check that links resolve, that a new reader can find their way through the
repository without prior context, and that the structure matches what the
Schema Card promises.

### 8. Review outputs manually

A human reads what was built — code, copy, structure, tone — before it is
considered done. See [`GOVERNANCE/human-review.md`](GOVERNANCE/human-review.md).
AI output is a draft until a person has reviewed it.

### 9. Record decisions

Log significant choices, especially ones that could be second-guessed later,
using [`TEMPLATES/decision-record.template.md`](TEMPLATES/decision-record.template.md).
This is what keeps future sessions — human or AI — from relitigating settled
questions or silently reversing them.

### 10. Update the Schema Card after major changes

The Schema Card is a living document. Any change that shifts purpose,
audience, accessibility posture, or governance must be reflected back into
the card before the change is considered complete. See "Done Means" in
[`SCHEMA_CARD.md`](SCHEMA_CARD.md).

## Notes on Using This Workflow

- Steps 1–5 can happen in one sitting for a small project, or over weeks for
  a larger one. The order matters more than the pace.
- It is normal for step 6 to reveal gaps in steps 2–5. Go back and fix the
  governance documents rather than letting the build drift ahead of them.
- This workflow itself is subject to step 9 and step 10 — see
  [`PROCESS/project-continuity.md`](PROCESS/project-continuity.md) for how
  the method evolves.
