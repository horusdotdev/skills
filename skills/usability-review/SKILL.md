---
name: usability-review
description: Audit an entire app against Nielsen's 10 Usability Heuristics using live captures, code inspection, and parallel reviewers, producing a verified interactive HTML report—and optionally fanning out selected findings into reviewable PRs with an interactive review checklist. Use when evaluating an app's usability, running a heuristic evaluation, or turning audit findings into reviewed PRs.
---

# Usability Review

Evaluate an app end-to-end against usability heuristics, deliver a verified interactive HTML report, and optionally turn user-selected findings into reviewable PRs.

## Heuristics Rubric

Evaluate against Nielsen's 10 Usability Heuristics (or a user-supplied checklist if provided):

1. **H1 Visibility of system status** — Keep users informed of where they are, what is happening, and whether actions succeeded or synced through immediate, clear feedback.
2. **H2 Match between the system and the real world** — Speak the user's language (no internal jargon), match mental models, and present information in a natural, logical order.
3. **H3 User control and freedom** — Provide clearly marked emergency exits (Cancel, Back, Undo/Redo) so users can leave unwanted states without traps or dead ends.
4. **H4 Consistency and standards** — Uphold both internal consistency (same words and controls behave the same across the app) and external conventions (platform/industry norms).
5. **H5 Error prevention** — Prevent high-cost problems upfront: curb slips with constraints, helpful defaults, and formatting hints, and curb mistakes with previews and confirmations before destructive or ambiguous actions.
6. **H6 Recognition rather than recall** — Minimize memory load by keeping relevant actions, options, and prior context visible where needed instead of forcing recall across screens.
7. **H7 Flexibility and efficiency of use** — Serve both novices and experts with accelerators, shortcuts, search/filters, and streamlined paths for frequent or high-volume tasks without cluttering defaults.
8. **H8 Aesthetic and minimalist design** — Focus content and visuals on primary user goals; every extra element competes with and dilutes essential information.
9. **H9 Help users recognize, diagnose, and recover from errors** — Express errors in plain language (no cryptic codes), highlight where the problem is, explain the cause without blame, and offer a constructive fix.
10. **H10 Help and documentation** — Aim to need none; when needed, make help concise, searchable, contextual to the current task, and structured as concrete steps.

## Rules

1. **Anchor on the core user goal and keep the repo clean during audit.** Ground the review in the app's primary job-to-be-done and key scenarios (ask if unclear). Do not modify production source during the audit. Reuse an existing visual-review directory if the repo has one; otherwise save the standalone report in a durable folder outside the repo, and stop any dev server when finished.
2. **Audit live behavior and source code in parallel.**
   - Map screens, states, and user journeys, then split evaluation across parallel subagents (by journey, area, or heuristic) when available.
   - Boot the real app and capture screenshots across realistic **and** stress-test scenarios (e.g. minimal/empty vs. high-volume/large data, scrolled views, offline/error/recovery states, compact mobile and desktop viewports). Only skip live capture if the app genuinely cannot run locally, and say why.
   - Inspect underlying code and data models alongside the UI to catch silent state/data bugs, permission gaps, and edge cases. Explicitly label each finding's basis (**observed in live run** vs. **code review**) and state what remains unverified (e.g. live multi-device sync, real-user testing).
3. **Write balanced, actionable findings.**
   - Classify issues by priority (**High**, **Medium**, **Low**) and include **Strengths worth preserving ("Keep")**.
   - Every finding includes: concise title, heuristic (`H1`–`H10`), priority, scenario/journey tags, verification basis and evidence, why it matters, recommended change (or what to preserve), how to verify, source `path:line` reference, and linked screenshot(s).
4. **Build and verify a self-contained interactive HTML report.**
   - Follow the project's visual identity (palette, theme, typography, chrome) with embedded screenshots so the single HTML file opens offline.
   - Include: executive summary with top priorities, quick-jump scenario highlights, filters (priority, search, scenario/segment, journey, heuristic, screen), master-detail navigator with prev/next stepping, multi-screenshot switcher with zoom lightbox, browsable screen thumbnail gallery, deep links (`#finding-id`), methodology modal, and Markdown export.
   - Verify the report in a headless browser (e.g. Playwright) at desktop and mobile widths: zero page/console errors, zero horizontal overflow, every image decodes, and all filters, detail views, zoom, deep links, and export work.
5. **Summarize concisely for triage.** Reply with a clickable link to the report, counts by priority (plus strengths), top 2–3 recommended priorities, and explicit scope/verification caveats.
6. **Optional follow-up — fan out fixes into reviewable PRs and a review checklist.** Only after the user selects findings (and any per-item directions) to address:
   - Assign one subagent per finding, coordinating shared files/dependencies and grouping related changes into clean, independent PRs against the default branch. Never merge or queue without explicit user sign-off.
   - Validate each PR individually **and** test overlapping changes together in real browsers (including compact viewports and keyboard/focus behavior) alongside workspace checks, tests, and builds.
   - Deliver a standalone interactive review checklist HTML (matching the project's visual identity) with PR links, captured screenshots, and persistent browser checkboxes, plus a brief table of PRs and any open trade-offs for human review.
