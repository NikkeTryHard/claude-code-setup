---
description: Aggressively clean all merged branches, stale worktrees, and temporary plans.
allowed-tools: Bash(find), Bash(git worktree prune), Bash(git branch --merged)
---

# Deep Clean

**Trigger:** Periodic maintenance.

## 1. Scan
- Identify **all** branches already merged to main.
- Identify **all** stale worktrees.
- Identify **all** temporary plan files in the doc folder. Pleaes check if its implemented by refering to git history and src.

## 2. Verify `src`
- Ensure no active source code is selected for deletion.

## 3. Action
List all targets. **Ask user for explicit confirmation before deletion.**