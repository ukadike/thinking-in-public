# Accessibility Checklist: [Project Name]

Accessibility is defined before design and code, not audited afterward. Fill
this in during project setup (Workflow step 4) and revisit it whenever the
project changes meaningfully.

## Perception

- [ ] All images have meaningful alt text (or empty alt for purely
      decorative images)
- [ ] All video/audio has captions or a transcript
- [ ] Color is never the only way meaning is conveyed
- [ ] Text meets WCAG AA contrast minimums against its background
- [ ] Content is legible at 200% zoom without loss of function

## Interaction

- [ ] Every interactive element is reachable and operable by keyboard alone
- [ ] Focus order is logical and focus is visibly indicated
- [ ] No meaning or function depends on hover alone
- [ ] Interactive elements have accessible names (not just visual labels)

## Motion and Sensory Load

- [ ] Reduced-motion preference is respected (`prefers-reduced-motion` or
      equivalent)
- [ ] No content flashes more than three times per second
- [ ] Autoplay audio/video is avoided or easily stoppable

## Language and Cognition

- [ ] Plain-language summary exists for complex or technical content
- [ ] Headings are structured hierarchically and describe their sections
- [ ] Link text describes its destination (no bare "click here")
- [ ] Jargon is defined on first use

## Format and Access

- [ ] Content is usable offline or on low bandwidth where feasible
- [ ] Tactile or sign equivalents are considered where physically relevant
      (e.g. signage, physical artifacts)
- [ ] Screen reader behavior has been checked, not just assumed

## Sign-Off

Reviewed by:
Date:
Outstanding gaps (tracked, not hidden):
