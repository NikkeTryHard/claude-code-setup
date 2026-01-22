# Claude Code Setup

Shared configuration for consistent Claude Code workflows.

## 1. Install Superpowers Plugin

Follow the installation instructions at [github.com/obra/superpowers](https://github.com/obra/superpowers?tab=readme-ov-file)

After installing, replace the skills folder with our custom version:

```
~/.claude/plugins/cache/claude-plugins-official/superpowers/<version>/skills
# Also delete this since it conflicts with commands as in ./claude-code-setup/commands/execute-plan.md
~/.claude/plugins/cache/claude-plugins-official/superpowers/<version>/skills/executing-plans
```

Replace with: `superpowers/` from this repo.

**Important:** Delete any files in the superpowers commands folder to avoid conflicts with custom commands:

```
~/.claude/plugins/cache/claude-plugins-official/superpowers/<version>/commands/
# Also delete this since it conflicts with existing command

```

## 2. Install Slash Commands

Copy the contents of `commands/` to:

```
~/.claude/commands/
```

## 3. Add CLAUDE.md

Copy `CLAUDE.md` from this repo to your project root or global config:

- **Project-level:** `<project-root>/CLAUDE.md`
- **Global:** `~/.claude/CLAUDE.md`

## 4. Install MCP Servers

**Context7:**

```bash
claude mcp add --header "CONTEXT7_API_KEY: YOUR_API_KEY" --transport http context7 https://mcp.context7.com/mcp
```

**Brave Search:** [github.com/brave/brave-search-mcp-server](https://github.com/brave/brave-search-mcp-server)

**Sequential Thinking:** [github.com/modelcontextprotocol/servers/tree/main/src/sequentialthinking](https://github.com/modelcontextprotocol/servers/tree/main/src/sequentialthinking)

## 5. Documentation

See `claude-code-documentation/` for reference material on hooks, MCP, skills, and slash commands.

## Workflow

```
/investigate -> /write-plan -> /execute-plan -> /end-of-worktree -> /fix-all-issues -> /merge -> /cleanup
```
