---
description: Remove current worktree, branch, and plan files.
allowed-tools: Bash(rm), Bash(git worktree remove), Bash(git branch -d)
---

# Housekeeping

**Trigger:** Merge complete.

## 1. Verification
Identify artifacts to delete:
- Worktree directory merged.
- Development branch merged.
- Temperary already implemented `.md` plans.

## 2. Action
**Ask user for final confirmation.**
- Upon confirmation, delete artifacts.