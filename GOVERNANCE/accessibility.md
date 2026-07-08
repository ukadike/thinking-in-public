# Accessibility

Accessibility is infrastructure, not a checklist bolted on at the end. It is
defined before design and code begin, and it is treated as a requirement
with the same weight as function or budget.

## What This Means in Practice

- **Perceivable.** Every image has meaningful alt text. Every video or audio
  clip has captions or a transcript. Meaning is never conveyed by color
  alone.
- **Operable.** Every interactive element works by keyboard alone. Nothing
  depends on hover. Motion respects reduced-motion preferences.
  Content does not flash in ways that could trigger seizures.
- **Understandable.** Plain-language summaries exist alongside technical or
  complex content. Headings are structured, not decorative. Link text
  describes its destination. Plain language is used without flattening the
  intellectual ambition of the work.
- **Robust and low-barrier.** Content works offline or on low bandwidth
  where feasible. It works for screen readers, not just sighted mouse users.
  Where physically relevant, tactile or sign equivalents are considered.

## Where This Applies

Every project connected to Small Systems Lab uses
[`TEMPLATES/accessibility-checklist.template.md`](../TEMPLATES/accessibility-checklist.template.md)
during setup (Workflow step 4), and revisits it whenever the project changes
meaningfully.

## What Accessibility Is Not

- It is not a feature to add once the "real" work is finished.
- It is not satisfied by a single automated audit tool.
- It is not optional because a project is a prototype, a demo, or "just for
  now." Prototypes ship. Demos get shared. "Just for now" becomes permanent
  more often than anyone plans for.

## Who Owns This

A human reviews accessibility requirements before a project is considered
done — see [`human-review.md`](human-review.md). AI coding agents may flag
missing accessibility requirements and propose fixes, but do not have final
say on whether accessibility work is complete.
