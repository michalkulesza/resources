---
name: precommit
description: Review the uncommitted changes before committing. Checks quality, cleanup, reuse, performance, cross-platform impact, tests and security, runs the project's checks, then reports findings. Run as /precommit, optionally followed by a focus area.
argument-hint: [optional focus area]
disable-model-invocation: true
---

Before we call this implementation done, review every change since the last commit and confirm it is ready to commit.

Extra focus from the user, if any: $ARGUMENTS

## 1. Gather the changes

1. Run `git status` and `git diff HEAD` to see staged, unstaged and untracked work.
2. Read each changed file in full where the diff alone lacks context.
3. Note what the change is meant to do, from the conversation or the diff.

## 2. Review against this checklist

**Correctness**
- Does the change do what it set out to do, with no regressions?
- Are edge cases handled: empty, null, error, loading and boundary states?
- Are errors handled and surfaced, not swallowed?

**Cleanup**
- Remove leftover debug logs, commented-out code, unused imports, variables, files and dependencies.
- Flag TODOs and temporary workarounds that should not ship.

**Code quality and readability**
- Are names clear and consistent with the codebase?
- Is any logic more complex than it needs to be? Can it be simplified or split?
- Does the code follow the project's conventions and guidelines (CLAUDE.md, AGENTS.md, lint rules)?
- Does each function and component do one job? Prefer early returns over deep nesting.
- No magic numbers or strings: name them as constants.
- No type escapes (`any`, `as` casts, `@ts-ignore`, non-null `!`) without a stated reason.
- Is each piece of state owned in one place, with no derived values stored and kept in sync by hand?

**Scope**
- Does every change belong to this task? Flag unrelated edits, drive-by refactors and formatting churn for a separate commit.
- Is the diff as small as it can be while still being complete?

**Concurrency and async**
- Can a double click, a repeated request or an out-of-order response cause wrong state?
- Are in-flight requests cancelled or ignored when the user leaves or the input changes?

**Reuse**
- Is there an existing component, hook, utility or type we should have used or extended instead of writing new code?
- Did we duplicate logic that should be extracted and shared?

**Performance**
- Any unnecessary re-renders, repeated computation, redundant network calls or heavy work on hot paths?
- Any memory leaks: listeners, timers or subscriptions without cleanup?

**Impact on other platforms and areas**
- Do these changes affect other platforms (web, iOS, Android, desktop), screen sizes, or other features that share this code?
- If they do, is each affected case handled and verified?
- Are there breaking changes to APIs, types, data shapes or config? Are callers updated?

**Security**
- No secrets, keys or personal data in code or logs.
- User input is validated, and nothing unsafe is rendered or executed.

**Accessibility and UX** (for UI changes)
- Labels, roles, focus order, keyboard support and contrast are in place.
- User-facing text is consistent and translatable if the project uses i18n.

**Tests and docs**
- Are new behaviours and fixed bugs covered by tests? Do existing tests still reflect reality?
- Do README, docs, comments or types need updating to match the change?

## 3. Run the project's checks

Find the available scripts (package.json, Makefile, pyproject, CI config) and run whichever exist: format check, lint, type check, tests, build. Report each as pass or fail with the relevant output.

## 4. Report

Do not change any code yet. Report in this shape:

1. **Verdict**: ready to commit, or not ready.
2. **Check results**: one line per check run.
3. **Must fix**: bugs, failing checks, security issues, unhandled platform impact. Give `file:line` and the fix for each.
4. **Should fix**: cleanup, reuse, readability and performance improvements.
5. **Optional**: nice-to-haves.

Skip any empty section. Then ask which items to fix.
