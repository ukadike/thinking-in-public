# Review Protocol

A practical procedure for running the human review described in
[`human-review.md`](human-review.md), and for handing off review results.

## Before Review

1. The person or agent proposing a change states, in a sentence or two, what
   changed and why — a commit message or a short summary is enough. Review
   without this context takes longer and misses more.
2. Confirm the relevant Schema Card is current. If the change affects
   purpose, audience, accessibility posture, or governance, the Schema Card
   update happens alongside the change, not after.

## During Review

Work through, in order:

1. **Read the whole change**, not a summary of it.
2. **Check against the Schema Card** — does this still match the project's
   stated purpose, audience, and constraints?
3. **Check accessibility** using
   [`TEMPLATES/accessibility-checklist.template.md`](../TEMPLATES/accessibility-checklist.template.md)
   if the change touches anything user-facing.
4. **Check for fabrication** — anything presented as fact, result, or
   canon that isn't actually backed by something in the repository.
5. **Check voice** — has anything been genericized that should have stayed
   specific? (See [`ai-use.md`](ai-use.md).)
6. **Check links and navigation** if the folder structure changed.

## After Review

- If accepted: merge or commit, and update the Schema Card if step 2 flagged
  a needed change.
- If accepted with edits: make the edits, and note what changed and why in
  a decision record if the edit reverses or meaningfully alters the original
  proposal.
- If rejected: say why, specifically enough that the next attempt doesn't
  repeat the same issue. A rejection with no reasoning attached is not
  useful to anyone picking this up later — human or AI.

## For AI-Proposed Changes Specifically

An AI coding agent's own summary of what it did is a starting point for
review, not a substitute for it. Treat agent-reported success the way you'd
treat a contractor's self-assessment: informative, not authoritative. Check
the actual files.

## Recordkeeping

Significant review outcomes — especially rejections and reversals — go in
[`TEMPLATES/decision-record.template.md`](../TEMPLATES/decision-record.template.md)
so the reasoning is preserved for whoever reads this project next.
