---
description: Execute the current batch using TDD and Subagents in a Git Worktree
allowed-tools: superpowers:subagent-driven-development, superpowers:test-driven-development, superpowers:dispatching-parallel-agents
---

BIG NOTE - ALWAYS BATCH PLANNING OR EXECUTION IN BATCHES FOR EVERY SUBAGENT. DONT LAUNCH ONE SUBAGENT PER TASK ITS TIME CONSUMING. FOR EVERY BATCH LAUNCH CODE QUALITY AND CODE SPEC AGENT IN PARALLEL
Use superpowers:dispatching-parallel-agents when batches can be worked in parallel with no dependency on other batches

# Execution Phase

**Trigger:** Plan approved by user

## 0. Investigation
Use `superpowers:dispatching-parallel-agents` for parallel investigation if needed.
- Always gather enough context for the best possible code.

## 1. Environment Check
**Current Status:** !`git worktree list`
- You **MUST** be in a dedicated git worktree
- If not, create one using `superpowers:using-git-worktrees` before proceeding. Dont create new worktree inside another

## 2. Implementation Loop
Use `superpowers:subagent-driven-development` for each batch
- **TDD Enforcement:** You must use `superpowers:test-driven-development`
  - **Red:** Write failing test
  - **Green:** Write minimal code to pass
  - **Refactor:** Clean up
- **UI Tasks:** Apply `design-engineer` principles. Consistency > Perfection

## 3. Completion
Notify user when all batches are complete. Do not review yet
