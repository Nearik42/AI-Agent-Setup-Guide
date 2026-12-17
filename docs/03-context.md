# 3. Context: what the agent knows before it starts

A model knows nothing about your company, your customers or your conventions. Everything it needs has to be in its **context**: the text it sees when it decides the next step. Context engineering means deciding what goes in, when, and what stays out.

## Context is a budget, not a storage room

Every token in the context costs money on every step, because the agent re-sends the whole context with each call. It also costs attention: Anthropic describes "context rot", where the model's recall of any single detail gets worse as the context grows. The goal is the smallest set of high-signal information that lets the agent do the task.

In practice, context comes from four places:

| Source | Loaded | Use for |
|---|---|---|
| Instruction file (`CLAUDE.md`, `AGENTS.md`) | Always, at session start | Rules and orientation that apply to almost every task |
| Skills | Only a one-line description until needed, then the full skill | Procedures for specific recurring tasks (chapter 4) |
| Files and tools | When the agent decides to read or call them | Data, reference material, live system state |
| The conversation | Accumulates during the session | The task and your corrections |

The design question is always: does this belong in the always-loaded part, or can the agent fetch it when it needs it?

## Instruction files

Most agent tools read a Markdown file from the working folder at the start of each session. Claude Code reads `CLAUDE.md`; Codex and most other tools read `AGENTS.md`, which is now an open standard. Claude Code also reads `AGENTS.md`, but by default only when no `CLAUDE.md` is present. If your team uses several tools, keep the content in `AGENTS.md` and let `CLAUDE.md` import it with a single line: `@AGENTS.md`.

Files can be nested. A file in the root folder holds the general rules; a file in a subfolder adds rules that only apply there and is loaded when the agent works in that folder.

### How long?

Short. Anthropic's documentation recommends staying under 200 lines per file, because longer files reduce how well the agent follows them. OpenAI's guidance on the same point: give the agent "a map, not a 1,000-page instruction manual". Anthropic reports that it removed more than 80% of Claude Code's own system prompt with no measurable loss on its coding evaluations.

### What goes in

A good instruction file answers the questions a new colleague would ask in their first hour:

```markdown
# Request desk

## What this folder is
Customer requests from the shared inbox, drafts in /out, templates in /templates.
Customer data comes from the CRM via the crm tool (read-only).

## Rules
- Never state an order date, price or delivery time that is not in the CRM record.
- Reply in the customer's language. Formal "Sie" for German.
- Complaints about damage or safety: draft nothing, set category "escalate".

## Definition of done
One draft per request in /out, plus a line in /out/summary.csv.

## Where things are
- Reply style and examples: /templates/README.md
- Product list and prices: read via the crm tool, never from memory
```

### What stays out

- **Things the agent can find itself.** Folder listings, file contents, anything in the data. Point to where it lives instead.
- **Emphasis.** Capital letters, "IMPORTANT" and "you MUST" do not make rules stick. In Anthropic's December 2026 harness study, such boosters added about 11% cost with no accuracy gain.
- **Long procedures.** Move them into a skill.
- **Hard limits.** An instruction file is context, not enforcement. Anthropic's documentation is explicit: to block an action regardless of what the model decides, use a permission rule or a hook. Write the rule in the file so the agent understands it, and enforce it in the settings so it holds.
- **Contradictions.** If two rules conflict, the agent may follow either one. Read the file as a whole after every edit.

## Project files that carry state

For work that spans several sessions, three small files do more than any memory system:

- **STATUS.md**: where the work stands, what is next, what is blocked. The agent reads it at the start and updates it at the end.
- **DECISIONS.md**: decisions already made and why, so the agent does not reopen them.
- **A task list with explicit pass/fail checks.** Anthropic's pattern for long-running agents uses a feature list in which the agent may only flip a "passes" flag after an end-to-end check, plus a progress log and the version history as memory between sessions.

These files are readable by people, versioned, and reviewable. That is their main advantage over hidden memory (chapter 8).

## Keep sessions clean

- **One task per session.** Start a new session for an unrelated task instead of continuing a long one.
- **Compaction is a fallback, not a strategy.** Tools summarise the conversation when it gets too long. Summaries lose detail. Prefer writing state to STATUS.md and starting fresh.
- **Give goals with a check.** OpenAI's guidance for long tasks in Codex: state the end state, how it will be verified, and which constraints must hold. A task "should not be marked complete because the model believes it is probably done."

> **From practice.** Across my projects the instruction files stayed short, and the useful content moved into two other places: skills for recurring procedures, and status and decision files per project. The instruction file mostly says where things are and which few rules always apply. Everything that must never happen is also blocked in the tool settings.

## Exercise

Take the list of corrections from chapter 2. Sort each one: rule for the instruction file, procedure for a skill, data the agent should look up, or hard limit for the permission settings. Write the instruction file. Keep it under 60 lines.
