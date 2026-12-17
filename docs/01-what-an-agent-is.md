# 1. What an agent is, and when you need one

## Three ways to use a model

It helps to separate three things that are all called "AI" in meetings.

| | Chat assistant | Workflow | Agent |
|---|---|---|---|
| Who decides the next step | You | The process designer, in advance | The model, at run time |
| Typical shape | Question, answer | Fixed steps, a model call in one or two of them | A loop: look, decide, act, check, repeat |
| Good for | Drafting, explaining, one-off analysis | Repeatable tasks with known steps | Tasks where the steps depend on what the agent finds |
| Example | "Summarise this contract" | Every new invoice: extract fields, check totals, post to accounting | "Find out why these three customers churned and draft a note for each account owner" |

An **agent** is a model running in a loop with tools. It reads the task, decides what to do, calls a tool (read a file, search, query a database, draft a message), looks at the result and decides again, until it reaches a goal or a limit. The software around the model that runs this loop, holds the tools and enforces the rules is called the **harness**. Claude Code, OpenAI Codex and the agent SDKs from both vendors are harnesses.

## Start with the least autonomy that works

The most useful advice from vendors and practitioners has not changed since Anthropic's "Building effective agents" (December 2024): use the simplest pattern that solves the problem. If you can write the steps down in advance, build a workflow. Reach for an agent when the path genuinely depends on what is found along the way.

This matters for three reasons:

- **Cost.** An agent sends its growing context to the model on every step. Anthropic measured that agents use roughly 4 times the tokens of a chat, and multi-agent systems roughly 15 times.
- **Predictability.** A workflow fails the same way every time, which makes it easy to fix. An agent can fail differently on each run.
- **Control.** In a workflow you decide which actions are possible at which step. In an agent, every tool is available at every step unless you restrict it.

A good test: describe the task to a capable new colleague. If you would hand them a checklist, build a workflow. If you would hand them a goal, a few rules and access to the right systems, an agent may fit.

## What changed in 2026

Three developments shape how agents are built today.

1. **The harness matters as much as the model, but mostly for cost and safety.** A December 2026 study compared Claude Code, Codex and a minimal four-tool agent with the same models. The harness barely changed how often tasks succeeded, but changed the cost by two to three times. The cost came from long system prompts, unused tool definitions and context that is re-sent on every call.
2. **Standards consolidated.** The Model Context Protocol (MCP) for connecting tools, AGENTS.md for project instructions and Agent Skills for packaged know-how are now open standards under the Linux Foundation's Agentic AI Foundation. You can move between tools without starting over.
3. **Permission systems grew up.** Claude Code and Codex both moved from "ask before everything" to tiered permissions with sandboxes and automated reviewers. Asking before every action had failed in practice: Anthropic found that users approved 93% of permission prompts anyway.

## When not to use an agent

- The task is a lookup or a calculation. Use a formula, a query or a script.
- The steps are fixed and the volume is high. Use a workflow tool (n8n, Make, Power Automate or a short script) and call a model only where you need language understanding.
- A wrong result is expensive and you cannot check it cheaply. Fix the checking first (chapter 7).
- Nobody owns the process. An agent amplifies a process; it does not replace the person who decides what good looks like.

## What a realistic first agent looks like

The running example in this guide, the request desk agent, is a typical first candidate:

- The input arrives anyway (customer emails).
- Today a person spends time reading, looking things up and drafting.
- The steps vary: some requests need the order history, some a contract clause, some an escalation.
- The output can be checked before it leaves the company: a draft reply and a ticket.

The last point is the important one. Start where the agent prepares and a person decides. Move the line later, based on measured quality, not on confidence.

> **From practice.** The first agent I put into daily use was a context and approval system for my own work: it prioritises incoming mail, drafts replies, proposes calendar entries and tasks, and answers questions with citations from my own documents. Since June 2026 it has prioritised more than 3,000 emails. It sends nothing and writes nothing to the calendar without my approval. That one rule made it possible to use it from week one, long before I trusted its judgement.

## Exercise

List five recurring tasks in your team. For each, write down: the input, the output, who checks the output today, and whether the steps are fixed or depend on what is found. Mark the one where the steps vary, the input already exists and the output can be checked before it has an effect. That is your first agent.
