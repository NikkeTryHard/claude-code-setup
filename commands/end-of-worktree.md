---
description: Run parallel code, design, and visual reviews. Do not fix issues yet
allowed-tools: superpowers:requesting-code-review, plugin:design-engineer:audit
---

# Review Phase

**Trigger:** Batch execution complete

Run the following checks in parallel if relevant. **DO NOT FIX ANY ISSUES YET**

## 1. Logic & Quality Check
Run `superpowers:requesting-code-review`
- Check for Spec Compliance and Code Quality (DRY, Typing)
- Make sure the two agents are in parallel

## 2. Visual Verification
Use `Playwright` MCP
- Verify rendering, animations, and cleanliness
- Take screenshots if necessary to confirm UI state

## Output
Compile a summary of all the issues and what they mean. And a table counting all the total issues count.
