---
name: subagent-driven-development
description: Use when executing implementation plans with independent batches in the current session
---

# Subagent-Driven Development

Execute plan by dispatching fresh subagent per batch, with two parallel code review after each: spec compliance review and code quality review

**Core principle:** Fresh subagent per batch + two code review (spec and quality) = high quality, fast iteration

**USE PROMPT TEMPLATE***
- `~/.claude/plugins/cache/claude-plugins-official/superpowers/4.0.3/skills/subagent-driven-development/implementer-prompt.md` - Dispatch implementer subagent
- `~/.claude/plugins/cache/claude-plugins-official/superpowers/4.0.3/skills/subagent-driven-development/spec-reviewer-prompt.md` - Dispatch spec compliance reviewer subagent
- `~/.claude/plugins/cache/claude-plugins-official/superpowers/4.0.3/skills/subagent-driven-development/code-quality-reviewer-prompt.md` - Dispatch code quality reviewer subagent

## When to Use

```dot
digraph when_to_use {
    "Have implementation plan?" [shape=diamond];
    "Batches mostly independent?" [shape=diamond];
    "Stay in this session?" [shape=diamond];
    "subagent-driven-development" [shape=box];
    "executing-plans" [shape=box];
    "Manual execution or brainstorm first" [shape=box];

    "Have implementation plan?" -> "Batches mostly independent?" [label="yes"];
    "Have implementation plan?" -> "Manual execution or brainstorm first" [label="no"];
    "Batches mostly independent?" -> "Stay in this session?" [label="yes"];
    "Batches mostly independent?" -> "Manual execution or brainstorm first" [label="no - tightly coupled"];
    "Stay in this session?" -> "subagent-driven-development" [label="yes"];
    "Stay in this session?" -> "executing-plans" [label="no - parallel session"];
}
```

**vs. Executing Plans (parallel session):**
- Same session (no context switch)
- Fresh subagent per batch (no context pollution)
- Two code review after each batch: spec compliance and code quality
- Faster iteration (no human-in-loop between batches)

## The Process

```dot
digraph process {
    rankdir=TB;

    subgraph cluster_per_batch {
        label="Per Batch";
        
        // Implementation Phase
        "Dispatch implementer subagent (./implementer-prompt.md)" [shape=box];
        "Implementer subagent asks questions?" [shape=diamond];
        "Answer questions, provide context" [shape=box];
        "Implementer subagent implements, tests, commits, self-reviews" [shape=box];

        // Parallel Review Splits
        "Dispatch spec reviewer subagent (./spec-reviewer-prompt.md)" [shape=box];
        "Dispatch code quality reviewer subagent (./code-quality-reviewer-prompt.md)" [shape=box];

        // Spec Review Loop
        "Spec reviewer subagent confirms code matches spec?" [shape=diamond];
        "Implementer subagent fixes spec gaps" [shape=box];

        // Quality Review Loop
        "Code quality reviewer subagent approves?" [shape=diamond];
        "Implementer subagent fixes quality issues" [shape=box];

        // Completion
        "Mark batch complete in TodoWrite" [shape=box];
    }

    "Read plan, extract all batches with full text, note context, create TodoWrite" [shape=box];
    "More batches remain?" [shape=diamond];
    "Dispatch final code reviewer subagent for entire implementation" [shape=box];
    "DONE!" [shape=box style=filled fillcolor=lightgreen];

    // Flow Logic
    "Read plan, extract all batches with full text, note context, create TodoWrite" -> "Dispatch implementer subagent (./implementer-prompt.md)";
    
    // Implementation Loop
    "Dispatch implementer subagent (./implementer-prompt.md)" -> "Implementer subagent asks questions?";
    "Implementer subagent asks questions?" -> "Answer questions, provide context" [label="yes"];
    "Answer questions, provide context" -> "Dispatch implementer subagent (./implementer-prompt.md)";
    "Implementer subagent asks questions?" -> "Implementer subagent implements, tests, commits, self-reviews" [label="no"];

    // Split to Parallel Reviews
    "Implementer subagent implements, tests, commits, self-reviews" -> "Dispatch spec reviewer subagent (./spec-reviewer-prompt.md)";
    "Implementer subagent implements, tests, commits, self-reviews" -> "Dispatch code quality reviewer subagent (./code-quality-reviewer-prompt.md)";

    // Spec Loop
    "Dispatch spec reviewer subagent (./spec-reviewer-prompt.md)" -> "Spec reviewer subagent confirms code matches spec?";
    "Spec reviewer subagent confirms code matches spec?" -> "Implementer subagent fixes spec gaps" [label="no"];
    "Implementer subagent fixes spec gaps" -> "Dispatch spec reviewer subagent (./spec-reviewer-prompt.md)" [label="re-review"];

    // Quality Loop
    "Dispatch code quality reviewer subagent (./code-quality-reviewer-prompt.md)" -> "Code quality reviewer subagent approves?";
    "Code quality reviewer subagent approves?" -> "Implementer subagent fixes quality issues" [label="no"];
    "Implementer subagent fixes quality issues" -> "Dispatch code quality reviewer subagent (./code-quality-reviewer-prompt.md)" [label="re-review"];

    // Join on Completion (Both must pass)
    "Spec reviewer subagent confirms code matches spec?" -> "Mark batch complete in TodoWrite" [label="yes"];
    "Code quality reviewer subagent approves?" -> "Mark batch complete in TodoWrite" [label="yes"];

    // Next batch
    "Mark batch complete in TodoWrite" -> "More batches remain?";
    "More batches remain?" -> "Dispatch implementer subagent (./implementer-prompt.md)" [label="yes"];
    "More batches remain?" -> "Dispatch final code reviewer subagent for entire implementation" [label="no"];
    "Dispatch final code reviewer subagent for entire implementation" -> "DONE!";
}
```

## Prompt Templates

- `./implementer-prompt.md` - Dispatch implementer subagent
- `./spec-reviewer-prompt.md` - Dispatch spec compliance reviewer subagent
- `./code-quality-reviewer-prompt.md` - Dispatch code quality reviewer subagent

## Example Workflow

```
You: I'm using Subagent-Driven Development to execute this plan.

[Read plan file once: docs/plans/feature-plan.md]
[Extract all 5 tasks to batches with full text and context]
[Create TodoWrite with all tasks into batches]

Batch 1: Hook installation script

[Get Batch 1 text for all task under batch and context (already extracted)]
[Dispatch implementation subagent with full batch text + context]

Implementer: "Before I begin - should the hook be installed at user or system level?"

You: "User level (~/.config/superpowers/hooks/)"

Implementer: "Got it. Implementing now..."
[Later] Implementer:
  - Implemented install-hook command
  - Added tests, 5/5 passing
  - Self-review: Found I missed --force flag, added it
  - Committed

[Dispatch spec compliance reviewer]
Spec reviewer: ✅ Spec compliant - all requirements met, nothing extra

[Get git SHAs, dispatch code quality reviewer]
Code reviewer: Strengths: Good test coverage, clean. Issues: None. Approved.

[Mark Batch 1 complete]

Batch 2: Recovery modes

[Get Batch 2 text and context (already extracted)]
[Dispatch implementation subagent with full Batch text + context]

Implementer: [No questions, proceeds]
Implementer:
  - Added verify/repair modes
  - 8/8 tests passing
  - Self-review: All good
  - Committed

[Dispatch spec compliance reviewer]
Spec reviewer: ❌ Issues:
  - Missing: Progress reporting (spec says "report every 100 items")
  - Extra: Added --json flag (not requested)

[Implementer fixes issues]
Implementer: Removed --json flag, added progress reporting

[Spec reviewer reviews again]
Spec reviewer: ✅ Spec compliant now

[Dispatch code quality reviewer]
Code reviewer: Strengths: Solid. Issues (Important): Magic number (100)

[Implementer fixes]
Implementer: Extracted PROGRESS_INTERVAL constant

[Code reviewer reviews again]
Code reviewer: ✅ Approved

[Mark Batch 2 complete]

...

[After all batch]
[Dispatch final code-reviewer]
Final reviewer: All requirements met, ready to merge

Done!
```

## Advantages

**vs. Manual execution:**
- Subagents follow TDD naturally
- Fresh context per batch (no confusion)
- Parallel-safe (subagents don't interfere)
- Subagent can ask questions (before AND during work)

**vs. Executing Plans:**
- Same session (no handoff)
- Continuous progress (no waiting)
- Review checkpoints automatic

**Efficiency gains:**
- No file reading overhead (controller provides full text)
- Controller curates exactly what context is needed
- Subagent gets complete information upfront
- Questions surfaced before work begins (not after)

**Quality gates:**
- Self-review catches issues before handoff
- Two-stage review: spec compliance, then code quality
- Review loops ensure fixes actually work
- Spec compliance prevents over/under-building
- Code quality ensures implementation is well-built

**Cost:**
- More subagent invocations (implementer + 2 reviewers per batch)
- Controller does more prep work (extracting all batches upfront)
- Review loops add iterations
- But catches issues early (cheaper than debugging later)

## Red Flags

**Never:**
- Skip reviews (spec compliance OR code quality)
- Proceed with unfixed issues
- Dispatch multiple implementation subagents in parallel (conflicts)
- Skip scene-setting context (subagent needs to understand where batch fits)
- Ignore subagent questions (answer before letting them proceed)
- Accept "close enough" on spec compliance (spec reviewer found issues = not done)
- Skip review loops (reviewer found issues = implementer fixes = review again)
- Let implementer self-review replace actual review (both are needed)
- Move to next batch while either review has open issues

**If subagent asks questions:**
- Answer clearly and completely
- Provide additional context if needed
- Don't rush them into implementation

**If reviewer finds issues:**
- Implementer (same subagent) fixes them
- Reviewer reviews again
- Repeat until approved
- Don't skip the re-review

**If subagent fails batch:**
- Dispatch fix subagent with specific instructions
- Don't try to fix manually (context pollution)

## Integration

**Required workflow skills:**
- **superpowers:writing-plans** - Creates the plan this skill executes
- **superpowers:requesting-code-review** - Code review template for reviewer subagents

**Subagents should use:**
- **superpowers:test-driven-development** - Subagents follow TDD for each batch and tasks under it

**Alternative workflow:**
- **superpowers:executing-plans** - Use for parallel session instead of same-session execution
