---
description: Merge changes to main with Conventional Commits.
allowed-tools: superpowers:finishing-a-development-branch
---

Use superpowers:finishing-a-development-branch

# Finalization Phase

**Trigger:** All checks pass.

## 1. Conflict Check
Ensure no upstream conflicts.
- **Rule:** Never blindly discard upstream changes. Resolve logically. Gather as much context as possible.

## 2. Merge Strategy
Ask user for preference:
- **A (GitHub PR):** Use `gh pr create`.
- **B (Local Merge):** Merge to main locally and PUSH.

## 3. Commit Standards
- **Style:** Atomic, Conventional Commits (`feat:`, `fix:`, `refactor:`).
- **Rule:** **NO EMOJIS.**

## Output
Confirm successful merge.
