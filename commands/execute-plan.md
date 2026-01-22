---
description: Execute the current batch using TDD and Subagents in a Git Worktree
---

**TDD Enforcement:** You must use `superpowers:test-driven-development`

**USE PROMPT TEMPLATE***
- `~/.claude/plugins/cache/claude-plugins-official/superpowers/4.0.3/skills/subagent-driven-development/implementer-prompt.md` - Dispatch implementer subagent
- `~/.claude/plugins/cache/claude-plugins-official/superpowers/4.0.3/skills/subagent-driven-development/spec-reviewer-prompt.md` - Dispatch spec compliance reviewer subagent
- `~/.claude/plugins/cache/claude-plugins-official/superpowers/4.0.3/skills/subagent-driven-development/code-quality-reviewer-prompt.md` - Dispatch code quality reviewer subagent

# Execution Phase

## 0. Investigation
- Always gather enough context for the best possible code. Use haiku subagent for this (fast, efficient)

## 1. Environment Check
**Current Status:**
- You **MUST** be in a dedicated git worktree
- If not, create one using `superpowers:using-git-worktrees` before proceeding. Dont create new worktree inside another

## 2. Implementation Loop
Use `superpowers:subagent-driven-development`
- **TDD Enforcement:** You must use `superpowers:test-driven-development`
  - **Red:** Write failing test
  - **Green:** Write minimal code to pass
  - **Refactor:** Clean up
- **UI Tasks:** Apply `design-engineer` principles. Consistency > Perfection

## 3. Completion
Notify user only when all batches are complete. Do not review yet
