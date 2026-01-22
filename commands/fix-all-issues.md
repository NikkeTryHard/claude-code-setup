---
description: Plan and execute fixes for all review findings using TDD
---

DO NOT STOP AFTER PLANNING

USE PROMPTS AT
- `~/.claude/plugins/cache/claude-plugins-official/superpowers/4.0.3/skills/subagent-driven-development/implementer-prompt.md` - Dispatch implementer subagent
- `~/.claude/plugins/cache/claude-plugins-official/superpowers/4.0.3/skills/subagent-driven-development/spec-reviewer-prompt.md` - Dispatch spec compliance reviewer subagent
- `~/.claude/plugins/cache/claude-plugins-official/superpowers/4.0.3/skills/subagent-driven-development/code-quality-reviewer-prompt.md` - Dispatch code quality reviewer subagent

# Refinement Phase

## 0. Receiving code review.
Use`superpowers:receiving-code-review`

## 1. Plan Fixes
Use `superpowers:writing-plans` to create a batched fix plan for fixing issues
- Prioritize **Critical** and **Important** issues
- Fix minor issues if we are going to implement in the future anyways to prevent code debt

## 2. Execute Fixes
Use `superpowers:subagent-driven-development`
- **Strict TDD:** Write a test case that reproduces the bug/issue, then fix it
- **Design:** Ensure fixes align with `design-engineer` tokens

## 3. Review Fixes
Run the following checks in parallel with haiku subagents only after all code issues are fixed from fix plan.

### 1. Logic & Quality Check
Run `superpowers:requesting-code-review` and spec prompt above
- Check for Spec Compliance against fix plan and original plan and Code Quality (DRY, Typing)

### 2. Design System Audit
Run `/design-engineer:audit`.
- Check against `.design-engineer/system.md` for spacing, depth, and token violations

### 3. Visual Verification
Use `Playwright` MCP
- Verify rendering, animations, and cleanliness
- Take screenshots if necessary to confirm UI state

## Output
Present summary of fixed issues + code review issues count after fix
