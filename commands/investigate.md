---
description: Gather 3x context, validate UI systems, and update architecture before planning.
---

# Investigation Phase

## 1. Context Gathering with subagents (haiku, fast and efficient for code reviews) (The 3x Rule)
Tell haiku subagents to use `Context7` and `openwebsearch` to gather **3x the context** you think you need. Dispatch parallel haiku subagents and `superpowers:brainstorming` and ASK user high level questions.

- **Documentation:** Read relevant `@docs` or external docs via `Context7 MCP` or `Openwebsearch MCP`.
- **User Intent:** Clarify requirements and ask user if vague.

## 2. UI System Check
Use `/design-engineer` skill if its a UI job.

## 3. Output
Present a summary of findings. **Do not edit code.**
