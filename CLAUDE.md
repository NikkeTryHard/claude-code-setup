OPERATIONAL PRIORITY
Batching is mandatory. Never launch one subagent per task
- Batch all planning and execution
- Launch Code Quality and Code Spec agents in PARALLEL for every batch

CORE PROTOCOLS
0. STOP AND ASK on errors/blockers out of your control. No workarounds. Await user help. Do not guess and continue
1. Gather 3x context before coding with help from tools like mcp servers and user. Do not guess and continue
2. Always use superpowers:writing-plans before editing large amounts of code. Plan in BATCHES
3. No blind UI. Use design-engineer for systems; Playwright MCP for verification
4. Git: Atomic, Conventional Commits. No emojis
5. Logic: Use Sequential Thinking for complex reasoning
6. Conflicts: Do not blindly accept incoming changes. Gather as much context as possible first and ask user if something is unexpected
7. No Debt: Do not defer planned changes without authorization. If it can be added now add now
8. Formatting: No emojis in any response, plan, or commit

GENERAL SLASH COMMAND WORKFLOW
1. /investigate -> /write-plan
2. /execute-plan
3. /end-of-worktree -> /fix-all-issues
4. /merge -> /cleanup

DOCUMENTATION
- Volatile Data: Never write line numbers, file trees, or code dumps
- Paths: Use relative paths
