# Schema Card: Thinking in Public

## Project Identity

Name: Thinking in Public

Repository: https://github.com/ukadike/thinking-in-public

Status: EMERGING

Owner: Adekemi "Kemi" Sijuwade-Ukadike

Branch of Small Systems Lab: Method / governance layer (applies across all
projects)

Related domains: Omoluabi, UMADA, Earth Sensors Lab, Accessible by Design

## Purpose

**What this project does:** Documents and templates a reusable method —
Markdown workflows, Schema Cards, accessibility-first documentation, and
human-governed AI handoffs — for building AI-assisted creative technology
projects.

**Why it exists:** AI-assisted development moves fast enough to erase the
reasoning behind its own decisions. This repository exists to make that
reasoning a durable, versioned, public part of every project it touches.

**Who it serves:** Kemi and Small Systems Lab directly; more broadly,
artists, creative technologists, researchers, educators, accessibility
practitioners, civic technologists, AI-assisted developers, and small teams
building public-interest tools.

## Core Questions

What is this project trying to understand, prove, build, protect, or
preserve?

- Can Markdown files function as project memory, AI handoff instructions,
  accessibility scaffolds, ethical review records, and research logs — all
  at once, without becoming unreadable?
- Can a single reusable document (the Schema Card) hold enough structure to
  govern a project's identity, accessibility, ethics, and AI collaboration
  without becoming bureaucratic?
- Can AI coding agents be given enough context to do real work while a human
  stays the final authority on everything they produce?

## System Layers

- **Interface:** Plain Markdown files, rendered natively by GitHub. No build
  step required to read or use this repository.
- **Data:** The repository's own file tree — templates, examples, and prose —
  is the data.
- **Accessibility:** Plain language, descriptive link text, consistent
  heading structure, no color-only or hover-only meaning (none used).
- **Ethics:** No fabrication rule; provenance and consent are named
  explicitly in `GOVERNANCE/`.
- **Governance:** `GOVERNANCE/` folder; this Schema Card; `AGENTS.md`.
- **AI/automation:** Claude Code and other AI coding agents may draft,
  restructure, and template content per `CLAUDE.md` and `AGENTS.md`.
- **Human review:** Required before any content is considered final — see
  `GOVERNANCE/human-review.md`.
- **Cultural memory:** This repository itself models cultural-memory practice
  by documenting its own reasoning rather than presenting only conclusions.
- **Research:** Public-interest technology governance and AI-assisted
  creative workflows.

## Visual Language

Colors: None defined — this repository is plain Markdown, rendered by
GitHub's default styling. `OPEN QUESTION` — a shared visual token system may
be adopted from `variables.css` (used across Small Systems Lab, Echo,
Omoluabi, UMADA) if this method gains a rendered web presence.

Typography: GitHub default Markdown rendering.

Interaction style: Static documentation; navigation via Markdown links.

Symbols/glyphs: None. This repository does not use decorative or narrative
glyph systems (compare UMADA's Nago Symbology, which is project-specific).

Sound/motion language: Not applicable.

Material references: `AWAITING FRAGMENT`

## Accessibility Baseline

Keyboard navigation: Native to GitHub's Markdown rendering; no custom
interface to test.

Screen reader support: Semantic Markdown headings and lists throughout;
descriptive (non-"click here") link text used consistently.

Captions/transcripts: Not applicable — no audio or video content.

Alt text: Not applicable — no images in this repository at present.

Contrast: Governed by GitHub's own rendering, not by this repository.

Plain language: Prioritized throughout; jargon is defined inline where used.

Reduced motion: Not applicable — no motion or animation.

Offline/low-bandwidth use: Fully readable offline once cloned; no external
assets or dependencies.

## AI Handoff Rules

AI tools may: draft and revise Markdown content, create new templates
following existing patterns, check cross-file consistency, flag missing
accessibility requirements, generate starter files.

AI tools may not: fabricate project claims, remove human review
requirements, genericize Kemi's authorship voice or framing, treat their own
output as final without human review.

Human review is required for: all new or substantially revised files before
they are considered part of the canonical method.

Known risks: AI-assisted editing can silently flatten intentional, specific
language (e.g., "tender systems") into generic tech phrasing. See
`CLAUDE.md` and `AGENTS.md` for the explicit guard against this.

## Documentation Requirements

Required files: `README.md`, `SCHEMA_CARD.md`, `METHOD.md`, `WORKFLOW.md`,
`AGENTS.md`, `CLAUDE.md`, `LICENSE.md`.

Required examples: at least one Schema Card per active Small Systems Lab
project, in `EXAMPLES/`.

Required tests: link and navigation check (see `WORKFLOW.md` step 7); no
automated test suite.

Required links: every major file links to related files it depends on or
extends.

## Done Means

A project update is not complete until:

- the Schema Card is updated
- navigation is checked
- accessibility requirements are reviewed
- ethical constraints are preserved
- human review notes are added
