---
description: Merge changes to main with Conventional Commits.
---

Use superpowers:finishing-a-development-branch

# Finalization Phase

## 1. Conflict Check
Ensure no upstream conflicts.
- **Rule:** Never blindly discard upstream changes. Gather as much context as possible and notify user. DO NOT FIX

## 2. Merge Strategy
Ask user for preference:
- **A (GitHub PR):** Use `gh pr create`. 1. for squashed. 2. open pr without merging. 3. open pr with merge and close.

- **B (Local Merge):** Merge to main locally and PUSH. 1. squashed. 2. no squash

## 3. Commit Standards
- **Style:** Atomic, Conventional Commits (`feat:`, `fix:`, `refactor:`).
- **Rule:** **NO EMOJIS.**

## 4. Close issue
- If we were working on an issue from the start with explicit instructions please close it. Please do double check before closing. If unsure ask user.
- If we were not working on any issue please search for relevant issues and ask user about your findings and recommendations.

## Output
Confirm successful merge.
