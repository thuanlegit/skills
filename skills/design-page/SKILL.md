---
name: design-page
description: Manual flow for a new or redesigned public web page - direction, prototype gate, build, anti-slop removal gate, technical audit, polish. Use when starting a landing, marketing, pricing, article, or documentation page.
disable-model-invocation: true
---

# Design a public web page

One page, end to end: direction → approved brief → build → removal gate → technical audit → polish → handoff. Five skills do the work; this file fixes their order, the stop gates, and the exit.

The mode is **Persuade**, **Read**, or **Experience**, decided from the surface, not the product. A tool's landing page is still Persuade; a docs index is Read.

## Loading skills

Use the runtime's skill mechanism (`skill://<name>` in this harness; otherwise its skill tool, or read `<skills-root>/<name>/SKILL.md` in full). Project-local copies override global ones. Never substitute this file's summary for a skill you were told to load.
A skill marked manual-only (like `prototype`) is still read and followed when this flow names it; the flag only stops automatic invocation.

## Phase 0 — Context, no edits

1. Load `impeccable` and run its Setup (`impeccable context`) once for this session, from the working directory of the project that owns the page — not from a different repository.
2. Record: mode, whether an incumbent visual world exists, and the surface brief.
3. A new surface with no PRODUCT.md: let `impeccable` route through `init` before designing.

## Phase 1 — Direction

- **No visual world** → load `frontend-design`. Produce its design plan: 4–6 palette hexes with roles, typefaces and scale, layout concept, ASCII wireframe, principles, emotional target. Confirm subject, audience, and the page's job with the user.
- **World exists** → skip `frontend-design` and follow `impeccable` new-work on the incumbent world (preserve / expand / replace). Replace only on an explicit redesign request.
- **Direction open** (no `DESIGN.md`, nothing pinned, user unsure) → load `prototype` and build 3+ genuinely different variants on named axes. Stop at its picker; promote only the user's pick. Prototype code is never production code.

## Phase 2 — Brief gate

Present in one message: mode, world decision, tokens, type scale, section outline, the one thing the page must prove, and what it deliberately excludes. **Stop. No implementation before approval.**

## Phase 3 — Build

- Load `impeccable`'s new-work playbook: `reference/new-work.md`, plus `reference/new-work-world.md` when a world is created or replaced. Read `reference/craft-floor.md` immediately before the first UI edit.
- Load `no-ai-design-slop` and run its compact gates whenever you add a section, component, effect, or state. Fix at that boundary; never accumulate a slop list for a later sweep.

## Phase 4 — Removal gate

- Load `audit-ai-design-slop` against the rendered page. Apply its removal-first findings; it may not propose a new direction.
- Re-render after removal before judging again. This runs **before** the technical audit so you don't audit code that removal deletes.

## Phase 5 — Technical audit

- Load `impeccable` and run `audit` (web reference). Fix accessibility, performance, and responsive defects.
- Native platform in scope → use the `audit.native` variant instead.

## Phase 6 — Polish

- `impeccable polish`.
- Load `make-interfaces-feel-better` in `full` review mode: concentric radii, optical alignment, shadows vs borders, interruptible motion, hit areas, icon stroke, tabular numerals, text wrapping.
- Re-render at the widths it ships at.

## Phase 7 — Handoff gate

Report: files changed, route, viewports checked, findings fixed, failed checks, and what to look at on screen. **Stop before commit, merge, or deploy** unless told otherwise.

## Done when

- The approved brief is implemented and every slop finding is fixed or listed as an unknown.
- The technical audit is clean or its remaining issues are named with severity.
- Rendered evidence exists at shipping widths.

## Not this flow

- Isolating one component's alternatives → `prototype`.
- Reviewing without changing anything → `design-audit`.
- Replacing the page's whole visual world → `design-redesign`.
- Backend-only work → no design skill.
