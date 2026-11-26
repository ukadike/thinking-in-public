# Human Review

## Principle

AI output is a draft until a person has read it. This is true regardless of
how confident the output sounds, how complete it looks, or how much of the
repository's style it correctly imitates.

## What Counts as Review

Review means a human actually reads the content — not that a human clicked
"accept," ran a linter, or skimmed a diff summary. For substantial changes,
review should check:

- **Accuracy.** Does this match what's actually true, documented, or agreed?
- **Voice.** Does this still sound like the project's actual author, or has
  it drifted into generic phrasing?
- **Accessibility.** Have the requirements in
  [`accessibility.md`](accessibility.md) actually been met, not just
  asserted?
- **Ethics.** Have consent and attribution been handled per
  [`consent.md`](consent.md) and [`attribution.md`](attribution.md)?
- **Fabrication.** Has anything been invented — a claim, a result, a
  partnership — that isn't actually documented in the repository?

## When Review Is Required

Every project's Schema Card names what requires human review before it's
considered final — see "AI Handoff Rules" in
[`TEMPLATES/schema-card.template.md`](../TEMPLATES/schema-card.template.md).
As a baseline, human review is always required for:

- new or substantially revised public-facing documentation
- any claim about research outcomes, pilots, or partnerships
- any content touching real cultural or linguistic material
- canon or narrative decisions in speculative fiction projects

## What Review Is Not

Review is not a rubber stamp applied after the fact to make an AI-generated
change look governed. If review consistently finds nothing to change, that
is worth noticing — it may mean review is happening too quickly, not that
the AI has become infallible.

## After Review

Significant decisions arising from review are logged using
[`TEMPLATES/decision-record.template.md`](../TEMPLATES/decision-record.template.md),
so the reasoning behind an accepted or rejected change is preserved, not
just the outcome.
