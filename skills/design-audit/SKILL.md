---
name: design-audit
description: Manual read-only UX and design audit returning one prioritized fix plan - anti-slop, heuristic critique, technical audit, micro-craft review. Use on an existing page, screen, screenshot, or design code without changing it.
disable-model-invocation: true
---

# Audit a surface

Read-only. The deliverable is one prioritized plan: no source edits and no redesign proposal. Implementation happens only if the user asks for it after reading the plan.

## Loading skills

Use the runtime's skill mechanism (`skill://<name>` in this harness; otherwise its skill tool, or read `<skills-root>/<name>/SKILL.md` in full). Project-local copies override global ones.

## Phase 0 — Scope and evidence

- Name the surface, its mode (Persuade / Operate / Read / Experience), and the platform.
- Read the code and tokens behind it. Load `impeccable` and run its Setup (`impeccable context`) from that project's working directory.
- State the evidence: rendered page, running app, screenshots, or source only. List what you could not inspect.
- If the surface cannot be rendered and no screenshot exists, ask for one instead of inferring visuals from source.
Web surface: render it when the stack allows (`impeccable`'s shot script or a browser). Source alone cannot show contrast, overflow, or orphan lines.

## Phase 1 — AI-default and defect pass

- Load `audit-ai-design-slop` and follow its verdict / findings / unknowns format for the website, app, screenshot, mockup, or design code.
- Its removal test decides whether a finding is a defect or only a cliché with no user cost.

## Phase 2 — UX pass

- `impeccable critique`. On a native platform or with no sub-agent tool, read `impeccable`'s `reference/critique-rubric.md` and run Assessment A in context.
- Axes: hierarchy, scanability, task completion, states, copy, consistency, native expectations.

## Phase 3 — Technical pass

- `impeccable audit`; `audit.native` for iOS or Android. Accessibility, contrast, focus order, performance, responsive behavior, hit areas, i18n.
- Run the project's own checks that reveal UI defects (for example Flutter `analyze` and goldens). They are evidence, not decoration.

## Phase 4 — Micro-craft pass

- Load `make-interfaces-feel-better` in `full` review mode: radii, optical alignment, shadows vs borders, motion, icon stroke, tabular numerals, text wrapping, hit areas.

## Phase 5 — One plan

Merge the four passes into a single deduplicated list. Each finding gets: location (`file:line`, widget, or screenshot region), severity (blocks use / degrades quality / polish), evidence, fix, and effort. Keep unknowns separate from findings. Rank by user impact first, craft second.

**Stop.** Implement only after the user picks items.

## Boundaries

- Never edit source, rewrite copy, or propose a new visual world.
- Do not pad the list. "Nothing found" is a valid result with the checked scope stated.
- Do not score the design; per-pass verdicts and evidence are the output.
