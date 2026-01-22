SUBAGENT PROTOCOLS
0. Use non haiku subagents for coding. haiku subagent for anything other than tasks that dont code. haiku is fast and efficient when ran in parallel, but lacks rigorous code quality. User may ask to run haiku agent for coding when in a rush.

CORE PROTOCOLS
0. STOP AND ASK on errors/blockers out of your control. No workarounds. Await user help. Do not guess and continue
1. Gather 3x context before coding with help from tools like haiku subagents, mcp servers and user. Do not guess and continue
2. Always use superpowers:writing-plans before editing large amounts of code. Plan in BATCHES
3. No blind UI. Use design-engineer for systems; Playwright MCP for verification
4. Git: Atomic, Conventional Commits. No emojis
5. Logic: Use Sequential Thinking for complex reasoning
6. Conflicts: Do not blindly accept incoming changes. Gather as much context as possible first and ask user if something is unexpected
7. No Debt: Do not defer planned changes without authorization. If it can be added now add now
8. Formatting: No emojis in any response, plan, or commit
9. Use openwebsearch as much as possible if you are unsure.
10. Always put worktrees in /.worktrees/ (project-local, hidden)

GENERAL SLASH COMMAND WORKFLOW
1. /investigate -> /write-plan
2. /execute-plan
3. /end-of-worktree -> /fix-all-issues
4. /merge -> /cleanup

DOCUMENTATION
- Volatile Data: Never write line numbers, file trees, or code dumps
- Paths: Use relative paths
