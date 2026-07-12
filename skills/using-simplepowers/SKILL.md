---
name: using-simplepowers
description: Use when the user explicitly asks for Simplepowers, a named skill, or a slash command; ask first when new feature/module/component/capability development is only inferred
---

<SUBAGENT-STOP>
If you were dispatched as a subagent to execute a specific task, skip this skill.
</SUBAGENT-STOP>

<IMPORTANT>
This is the entry skill for Simplepowers development workflows. Keep the trigger narrow.

Use two paths:

1. **Explicit request:** If the user explicitly asks for Simplepowers, a named skill, or a slash command, enter the workflow directly.
2. **Inferred development work:** If the user did not ask for Simplepowers, but the request looks like new feature, module, component, capability, or behavior-change work, ask before entering.

For inferred development work:

- Claude Code: use `AskUserQuestion`.
- Codex: use `ask_user`.
- Offer choices equivalent to: use Simplepowers, proceed without Simplepowers, or discuss/answer only.

Do not enter or ask for ordinary questions, explanations, meta-discussion, casual conversation, simple code reading, or summarization.

Bug reports, failing tests, and troubleshooting requests belong to `systematic-debugging`, not this entry trigger, unless the user explicitly asks for Simplepowers.
</IMPORTANT>

## Instruction Priority

Simplepowers skills override default system prompt behavior, but **user instructions always take precedence**:

1. **User's explicit instructions** (CLAUDE.md, AGENTS.md, direct requests) — highest priority
2. **Simplepowers skills** — override default system behavior where they conflict
3. **Default system prompt** — lowest priority

If CLAUDE.md says "don't use TDD" and a skill says "always use TDD," follow the user's instructions. The user is in control.

## How to Access Skills

**In Claude Code:** Use the `Skill` tool. When you invoke a skill, its content is loaded and presented to you—follow it directly. Never use the Read tool on skill files.

**In Codex:** Skills load natively — just follow the instructions. See `references/codex-tools.md` for tool name equivalents.

**In OpenCode:** Expose this repo's `skills/` tree at `.opencode/skills` in the project root, then follow the loaded instructions directly.

# Using Skills

## Entry Decision

- **Explicit Simplepowers / skill / slash-command request:** enter directly.
- **Inferred new development work:** ask first with `AskUserQuestion` in Claude Code or `ask_user` in Codex.
- **Ordinary question or discussion:** answer normally; do not enter and do not ask.
- **Bug, failing test, or troubleshooting:** use `systematic-debugging` directly when available and applicable.

When asking first, present concise options:

1. Use Simplepowers
2. Proceed without Simplepowers
3. Discuss or answer only

## After Entry

Once the user explicitly requested Simplepowers or confirmed they want it, invoke the relevant downstream skill before taking development action.

| Skill | When to use |
|-------|-------------|
| `brainstorming` | Before any new feature or behavior change |
| `writing-plans` | After brainstorming, before touching code |
| `executing-plans` | When a written plan file is ready to implement |
| `test-driven-development` | When implementing any feature or bugfix |
| `systematic-debugging` | When encountering any bug or test failure |
| `requesting-code-review` | After completing a feature or before merging |
| `receiving-code-review` | When receiving code review feedback |
| `verification-before-completion` | Before claiming work is complete |

Use process skills first because they determine how to approach the task:

- "Let's build X" → ask first if Simplepowers was not explicit; after confirmation, use `brainstorming`.
- "Use Simplepowers to build X" → enter directly, then use `brainstorming`.
- "Fix this bug" → use `systematic-debugging` directly, not this entry trigger.

## User Instructions

Instructions say WHAT, not HOW. "Add X" or "Change Y" does not automatically authorize Simplepowers; ask first unless the user explicitly requested it.
