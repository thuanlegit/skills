---
name: design-screen
description: Manual flow for a new or redesigned app screen - task discovery, Operate-mode design, build, anti-slop, native and technical audit, polish. Use for dashboards, settings, onboarding, forms, empty states, and native iOS/Android or Flutter screens.
disable-model-invocation: true
---

# Design an app screen

One screen or a small flow for an app surface: **Operate**, sometimes **Read**. Precision over expression; brand lives in precise details. This file fixes order, gates, and handoff.

## Loading skills

Use the runtime's skill mechanism (`skill://<name>` in this harness; otherwise its skill tool, or read `<skills-root>/<name>/SKILL.md` in full). Project-local copies override global ones. Never substitute this file's summary for a skill you were told to load.
A skill marked manual-only is still read and followed when this flow names it; the flag only stops automatic invocation.

## Phase 0 — Context, no edits

1. Load `impeccable` and run its Setup (`impeccable context`) once for this session, from the working directory of the app that owns the screen.
2. Read `PRODUCT.md`, `DESIGN.md`, the screen's route or widget, its state model, and the primitives it must reuse.
3. Record: mode, platform (web / ios / android / adaptive), what the user does here, and what success looks like.

## Phase 1 — Task and shape

- Flow, states, or information architecture unclear → `impeccable shape` before any visual decision.
- New product with no visual identity and the user wants one → `frontend-design` for brand direction only; usability still follows `impeccable`.
- Direction open between credible layouts → `prototype` (3+ variants on named axes), stop at the picker.
- Concrete pattern lookup only when the question is specific and the skill is installed: `ui-ux-pro-max`.

## Phase 2 — Brief gate

Present in one message: states covered (default, empty, loading, error, success), entry and exit, hierarchy, components reused, platform idioms, and what is out of scope. **Stop. No implementation before approval.**

## Phase 3 — Build

- Load `impeccable`'s new-work playbook: `reference/new-work.md`. Native platform → also its `ios.md` / `android.md` references and `adapt.native`.
- Read `reference/craft-floor.md` immediately before the first UI edit.
- Load `no-ai-design-slop` and run its compact gates per component, state, and effect.
- Flutter project with the skill installed: `flutter-build-responsive-layout` for multi-form-factor layout, `flutter-fix-layout-issues` on overflow or unbounded constraints. These are engineering aids, not the design direction.

## Phase 4 — Removal gate

- Load `audit-ai-design-slop` against the rendered states. Apply removal-first findings; no speculative redesign.

## Phase 5 — Technical audit

- Load `impeccable` and run `audit`; native platform → `audit.native`: tap targets, safe areas, platform idioms, accessibility, performance.
- Run the project's defined checks for the stack (Flutter: `flutter analyze` and the widget tests touching the screen). Code review alone is not visual evidence.

## Phase 6 — Polish

- `impeccable polish`; `impeccable animate` only when motion was in the brief.
- Load `make-interfaces-feel-better`: radii, optical alignment, hit areas, icon stroke, tabular numerals, motion restraint.

## Phase 7 — Handoff gate

Report: files changed, screen route, states verified, evidence source, and what to look at on screen. **Stop before commit, merge, or deploy** unless told otherwise.

## Evidence rule

If the app cannot be run (no emulator, or the project forbids it), say so and verify with widget tests, goldens, or a user-provided screenshot. Never imply visual inspection you did not perform.

## Not this flow

- Public marketing or docs page → `design-page`.
- Replacing the screen's whole visual world → `design-redesign`.
- Reviewing without changing anything → `design-audit`.
