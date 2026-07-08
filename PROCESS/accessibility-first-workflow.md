# Accessibility-First Workflow

## The Ordering Problem

Most accessibility work happens as an audit — a pass at the end of a
project that checks what was built against a standard, and files fixes as
follow-up tickets that may or may not happen. By the time the audit
happens, the architecture, the visual language, and the interaction model
are already set. Fixing them is expensive, so much of what the audit finds
doesn't get fixed.

Accessibility-first workflow moves the requirement earlier: accessibility
is defined in [`WORKFLOW.md`](../WORKFLOW.md) step 4, before the build in
step 6. The checklist exists to be filled in while a project is still
soft enough to shape, not after it has set.

## What Changes When Accessibility Comes First

- **Design decisions get tested against it, not around it.** A visual
  language that relies on color alone to convey state gets caught before
  it's built, not patched after.
- **"Prototype" stops being an accessibility exemption.** A prototype that
  skips accessibility tends to ship as-is — see
  [`GOVERNANCE/accessibility.md`](../GOVERNANCE/accessibility.md).
- **Accessibility becomes a design constraint, not a compliance task.**
  Constraints shape better design; compliance tasks get minimized.

## How This Interacts With AI-Assisted Development

AI coding agents are fast enough to build past an accessibility gap before
anyone notices it's there. The checklist in
[`TEMPLATES/accessibility-checklist.template.md`](../TEMPLATES/accessibility-checklist.template.md)
exists partly to give agents something concrete to check against, and
partly to give the human reviewer something concrete to check the agent's
work against — see [`GOVERNANCE/human-review.md`](../GOVERNANCE/human-review.md).

## A Worked Example

UMADA's Nago Symbology treats accessibility as narrative infrastructure
from the start — tactile form, gesture, and use context are required fields
for every sign, not an accessibility pass applied to finished worldbuilding
afterward. See
[`EXAMPLES/umada-schema-card.md`](../EXAMPLES/umada-schema-card.md).

## What Success Looks Like

A project where removing the "accessibility" label from a requirement
wouldn't change how it was built — because accessibility was never treated
as a separate category of work to begin with.
