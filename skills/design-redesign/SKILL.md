---
name: design-redesign
description: Manual evidence-first flow for replacing an existing page or screen's visual world - audit the incumbent, choose a replacement world, brief gate, build, anti-slop, polish. Use when the current look must change, not merely improve.
disable-model-invocation: true
---

# Redesign an existing surface

Redesign replaces the visual world; refinement preserves it. Keep product truth, content, function, native affordances, and constraints. Treat the old look as evidence and anti-reference. Never split the difference into polish on the discarded look.

If the request is "make it better" rather than "make it different", use `design-page` or `design-screen` with `impeccable polish` instead.

## Loading skills

Use the runtime's skill mechanism (`skill://<name>` in this harness; otherwise its skill tool, or read `<skills-root>/<name>/SKILL.md` in full). Project-local copies override global ones.
A skill marked manual-only (like `prototype`) is still read and followed when this flow names it; the flag only stops automatic invocation.

## Phase 0 — Context and keep-list

- Load `impeccable` and run its Setup (`impeccable context`) from the working directory of the surface being redesigned.
- Read `PRODUCT.md`, `DESIGN.md`, and the surface being replaced.
- Write the keep-list before judging the look: facts, copy, flows, functions, native affordances, constraints, analytics and SEO requirements. The keep-list is not negotiable.

## Phase 1 — Evidence, read-only

- `audit-ai-design-slop` on the current surface.
- `impeccable critique`.
- `impeccable audit` for technical defects that must not carry over.
- `make-interfaces-feel-better` (full) when micro-craft is part of the complaint.
- Output: what fails, what is worth preserving, and the incumbent world named as the anti-reference.

## Phase 2 — Replacement world

- Load `impeccable` new-work plus `reference/new-work-world.md`; choose the replacement world and replace `DESIGN.md`.
- Two or more credible worlds → `prototype` for genuinely different variants; stop at the picker.
- `frontend-design` may generate the replacement thesis when the direction is open. The brief and keep-list still win.

## Phase 3 — Brief gate

Present: keep-list, anti-reference, replacement thesis, tokens, type, composition, migration scope, and what will not change. **Stop. No implementation before approval.**

## Phase 4 — Build

- Follow the `new-work-world.md` plan; read `reference/craft-floor.md` immediately before the first UI edit.
- `no-ai-design-slop` compact gates per section and component.
- Preserve keep-list items verbatim. Ask before changing factual copy or adding claims.

## Phase 5 — Retire the old world

- Where the replacement makes them unused, retire the old world's tokens, type, and decorative assets. Do not leave two worlds selectable and do not add aliases or shims for the old look.

## Phase 6 — Removal and technical gates

- `audit-ai-design-slop` on the rendered result; apply removal-first findings.
- `impeccable audit` (`audit.native` for native platforms).
- Re-render between passes.

## Phase 7 — Polish and handoff

- `impeccable polish`, then `make-interfaces-feel-better` full review.
- Report: files changed, `DESIGN.md` diff summary, keep-list verification, viewports or states checked, findings fixed, and what to look at on screen.
- **Stop before commit, merge, or deploy** unless told otherwise.

## Boundaries

- Redesign does not license changing product facts, removing features, or rewriting copy it was told to keep.
- No incremental restyle of the old world sold as a redesign.
