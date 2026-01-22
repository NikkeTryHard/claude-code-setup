---
description: Run parallel code, design, and visual reviews. Do not fix issues yet
---

# Review Phase

**Trigger:** Batch execution complete
Run the following checks in parallel with haiku subagents (fast, efficient) **DO NOT FIX ANY ISSUES YET**

## 1. Logic & Quality Check
Run `superpowers:requesting-code-review`
**Use prompt template** at `~/.claude/plugins/cache/claude-plugins-official/superpowers/4.0.3/skills/requesting-code-review/code-reviewer.md` and `~/.claude/plugins/cache/claude-plugins-official/superpowers/4.0.3/skills/subagent-driven-development/spec-reviewer-prompt.md`

- Check for Spec Compliance and Code Quality (DRY, Typing)
- Make sure the two agents are in parallel

## 2. Visual Verification
Use `Playwright` MCP
- Verify rendering, animations, and cleanliness
- Take screenshots if necessary to confirm UI state

## Output
Compile a summary of all the issues and what they mean. And a table counting all the total issues count.
