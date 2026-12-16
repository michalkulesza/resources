---
name: build
description: Implement a new feature end-to-end following project conventions. Run as /build followed by the feature description.
argument-hint: [feature description]
disable-model-invocation: true
---

Feature: $ARGUMENTS

## 1. Understand

- Read CLAUDE.md, general.md, and design.md if present. Their rules override this file.
- Find similar existing features and follow their patterns.
- Ambiguous? Ask questions. Otherwise state assumptions and proceed after confirming.

## 2. Plan

- Search for an existing component before creating one; prefer adding a variant.

## 3. Implement

- Styling: colours, fonts, spacing, radii only via theme tokens. No raw values.
- Interactive elements: accessible name, keyboard operable, visible focus, hover/active/disabled states, WCAG AA contrast.
- Motion: subtle (150–250ms) on toggles/dropdowns/sheets; respect `prefers-reduced-motion`.
- Handle loading, empty, error, and long-content states.
- Translations: if the app uses i18n or any other multi-language setup, add every new user-facing string to all supported locales. No hardcoded text.
- Clean up after yourself: when removing or replacing something, delete code, styles, translation keys, assets, tests and dependencies it leaves unused. No dead code.
- No new dependencies or unrelated refactors without asking.
- Write clean code, using current tools and techniques, for performant code and a smooth, polished user experience.
- Prefer well-known, industry-tested libraries over building something from scratch.

## 4. Verify

- Typecheck, lint, tests pass. Propose tests for new logic.

## 5. Report

- What changed, what was reused, what's new, what's unverified, follow-ups.
