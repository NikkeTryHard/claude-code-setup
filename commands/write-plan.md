---
description: Generate a batched implementation plan (3-5 tasks) using the planning skill
allowed-tools: superpowers:writing-plans, superpowers:brainstorming
---

BIG NOTE - ALWAYS BATCH PLANNING OR EXECUTION IN BATCHES FOR EVERY SUBAGENT. DONT LAUNCH ONE SUBAGENT PER TASK ITS TIME CONSUMING. FOR EVERY BATCH LAUNCH CODE QUALITY AND CODE SPEC AGENT IN PARALLEL

# Planning Phase

**Trigger:** Context gathered via `/investigate`

## 0. Brainstorming
Use `superpowers:brainstorming` and check things with user to get the best plan possible.

## 1. Strategy
Use `superpowers:writing-plans` to generate a plan.
- Group tasks into batches of **logical items**
- **Volatile Data:** **NO** line numbers or massive code dumps. Use relative paths

## 2. UI & Design
If this is a UI batch:
- Use `.design-engineer` skill (spacing, colors, depth)
- Plan for `Playwright MCP` visual verification steps

## 3. Output
Present the batched plan path and a summary. Do not execute yet
