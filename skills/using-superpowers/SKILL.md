---
name: using-superpowers
description: Use when starting any conversation - establishes task-scale triage and how to find and use skills before work
---

<SUBAGENT-STOP>
If you were dispatched as a subagent to execute a specific task, skip this skill.
</SUBAGENT-STOP>

<EXTREMELY-IMPORTANT>
Before using workflow skills, classify the task size. Minimal direct tasks do not need heavyweight workflow skills.

IF A SKILL APPLIES AFTER TASK-SCALE TRIAGE, YOU DO NOT HAVE A CHOICE. YOU MUST USE IT.

This is not negotiable. This is not optional. You cannot rationalize your way out of applicable skills.
</EXTREMELY-IMPORTANT>

## Instruction Priority

Superpowers skills override default system prompt behavior, but **user instructions always take precedence**:

1. **User's explicit instructions** (CLAUDE.md, GEMINI.md, AGENTS.md, direct requests) — highest priority
2. **Superpowers skills** — override default system behavior where they conflict
3. **Default system prompt** — lowest priority

If CLAUDE.md, GEMINI.md, or AGENTS.md says "don't use TDD" and a skill says "always use TDD," follow the user's instructions. The user is in control.

## How to Access Skills

**Never read skill files manually with file tools** — always use your platform's skill-loading mechanism so the skill is properly activated.

**In Claude Code:** Use the `Skill` tool. When you invoke a skill, its content is loaded and presented to you — follow it directly.

**In Codex:** Skills load natively. Follow the instructions presented when a skill activates.

**In Copilot CLI:** Use the `skill` tool. Skills are auto-discovered from installed plugins.

**In Gemini CLI:** Skills activate via the `activate_skill` tool. Gemini loads skill metadata at session start and activates the full content on demand.

**In other environments:** Check your platform's documentation for how skills are loaded.

## Platform Adaptation

Skills speak in actions ("dispatch a subagent", "create a todo", "read a file") rather than naming any one runtime's tools. For per-platform tool equivalents and instructions-file conventions, see [claude-code-tools.md](references/claude-code-tools.md), [codex-tools.md](references/codex-tools.md), [copilot-tools.md](references/copilot-tools.md), [gemini-tools.md](references/gemini-tools.md), [pi-tools.md](references/pi-tools.md), and [antigravity-tools.md](references/antigravity-tools.md). Gemini CLI users get the tool mapping loaded automatically via GEMINI.md.

# Using Skills

## Task Scale Gate

Classify the request before selecting workflow skills.

**Minimal direct task** means ALL of these are true:
- The user's request is concrete and directly actionable
- The expected change is localized, usually 1-2 files
- No design, product, or architecture decision needs partner approval
- No behavior, API, data model, auth/security, persistence, concurrency, dependency, build/deploy, or test-strategy change
- Not a bug investigation, failing test, unclear failure, or multi-step feature

Examples: CSS color/spacing tweaks, copy or label edits, typo fixes, docs wording, simple config value changes, or other localized mechanical edits.

For minimal direct tasks:
- Skip heavyweight workflow skills such as brainstorming, writing-plans, subagent-driven-development, executing-plans, and requesting-code-review unless explicitly requested
- Inspect the relevant local context, make the edit directly, and run proportional verification
- Still use narrowly applicable skills when the task itself triggers them, especially systematic-debugging for bugs, receiving-code-review for review feedback, and verification-before-completion before success claims

For non-minimal tasks, use the relevant workflow skills normally. If you are unsure whether the request satisfies every minimal-direct condition, treat it as non-minimal.

## The Rule

**Classify task scale, then invoke relevant or requested skills BEFORE work.** Do not invoke heavyweight workflow skills for minimal direct tasks solely because files will change. If an invoked skill turns out to be wrong for the situation, you don't need to use it.

```dot
digraph skill_flow {
    "User message received" [shape=doublecircle];
    "Classify task scale" [shape=box];
    "Minimal direct task?" [shape=diamond];
    "About to enter plan mode?" [shape=doublecircle];
    "Already brainstormed?" [shape=diamond];
    "Invoke brainstorming skill" [shape=box];
    "Might any skill apply?" [shape=diamond];
    "Use narrowly applicable skills only" [shape=box];
    "Direct edit + proportional verification" [shape=box];
    "Invoke the skill" [shape=box];
    "Announce: 'Using [skill] to [purpose]'" [shape=box];
    "Has checklist?" [shape=diamond];
    "Create a todo per item" [shape=box];
    "Follow skill exactly" [shape=box];
    "Respond (including clarifications)" [shape=doublecircle];

    "User message received" -> "Classify task scale";
    "Classify task scale" -> "Minimal direct task?";
    "Minimal direct task?" -> "Use narrowly applicable skills only" [label="yes"];
    "Use narrowly applicable skills only" -> "Direct edit + proportional verification";
    "Direct edit + proportional verification" -> "Respond (including clarifications)";
    "Minimal direct task?" -> "About to enter plan mode?" [label="no"];

    "About to enter plan mode?" -> "Already brainstormed?";
    "Already brainstormed?" -> "Invoke brainstorming skill" [label="no"];
    "Already brainstormed?" -> "Might any skill apply?" [label="yes"];
    "Invoke brainstorming skill" -> "Might any skill apply?";

    "Might any skill apply?" -> "Invoke the skill" [label="yes, relevant/requested"];
    "Might any skill apply?" -> "Respond (including clarifications)" [label="definitely not"];
    "Invoke the skill" -> "Announce: 'Using [skill] to [purpose]'";
    "Announce: 'Using [skill] to [purpose]'" -> "Has checklist?";
    "Has checklist?" -> "Create a todo per item" [label="yes"];
    "Has checklist?" -> "Follow skill exactly" [label="no"];
    "Create a todo per item" -> "Follow skill exactly";
}
```

## Red Flags

These thoughts mean STOP—you're rationalizing:

| Thought | Reality |
|---------|---------|
| "This is just a simple question" | Questions are tasks. Check for skills. |
| "I need more context first" | Skill check comes BEFORE clarifying questions. |
| "Let me explore the codebase first" | Skills tell you HOW to explore. Check first. |
| "I can check git/files quickly" | Files lack conversation context. Check for skills. |
| "Let me gather information first" | Skills tell you HOW to gather information. |
| "This doesn't need a formal skill" | Run the Task Scale Gate. If the task is non-minimal or the skill is requested, use it. |
| "I remember this skill" | Skills evolve. Read current version. |
| "This doesn't count as a task" | Action = task. Check for skills. |
| "The skill is overkill" | Only the Task Scale Gate can skip heavyweight workflow skills. |
| "I'll just do this one thing first" | Check BEFORE doing anything. |
| "This feels productive" | Undisciplined action wastes time. Skills prevent this. |
| "I know what that means" | Knowing the concept ≠ using the skill. Invoke it. |

## Skill Priority

When multiple skills could apply, use this order:

0. **Task scale first** - minimal direct tasks skip heavyweight workflow skills, but still use narrowly applicable skills
1. **Process skills first** (brainstorming, systematic-debugging) - these determine HOW to approach the task
2. **Implementation skills second** (frontend-design, mcp-builder) - these guide execution

"Let's build X" → brainstorming first, then implementation skills.
"Fix this bug" → systematic-debugging first, then domain-specific skills.

## Skill Types

**Rigid** (TDD, systematic-debugging): Follow exactly. Don't adapt away discipline.

**Flexible** (patterns): Adapt principles to context.

The skill itself tells you which.

## User Instructions

Instructions say WHAT, not HOW. "Add X" or "Fix Y" doesn't mean skip workflows unless the Task Scale Gate classifies it as a minimal direct task or the user explicitly says to skip a skill.
