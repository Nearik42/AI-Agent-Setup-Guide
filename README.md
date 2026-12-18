# From First Agent to Production: A Practical Guide to AI Agents for Business Teams

**Version 2.0 · 17 December 2026** · [Changelog](CHANGELOG.md)

This guide shows how to go from a first AI agent on your own machine to a small multi-agent setup that a team can rely on. It is written for business-minded builders: operations leads, analysts, consultants, founders and anyone who owns a process and wants an agent to take over part of it. You do not need a software background. You do need the willingness to be precise about what "done" means.

The guide is vendor-neutral where it can be and concrete where it has to be. Most examples use Claude Code and OpenAI Codex, because they are the most widely used general-purpose agent tools at the time of writing. The principles carry over to other tools.

## What changed since the first edition

The first edition (March 2026) was a setup diary: install a tool, connect a chat bot, add more agents. A lot has happened since. Standards consolidated (MCP, AGENTS.md and Agent Skills now sit under the Linux Foundation's Agentic AI Foundation), agent tools gained proper permission systems, and the first controlled studies of what actually improves agents were published. The evidence points in one direction: **simple agents with hard gates beat elaborate ones.** This edition is rebuilt around that finding.

## The path

```
1  One agent, one task, you watching          Chapters 1-2
2  Make it reliable: context, skills, tools   Chapters 3-5
3  Make it safe to leave alone: approvals,
   evals, memory                              Chapters 6-8
4  Scale it: more agents, production,
   costs, security, data protection           Chapters 9-13
5  Know what breaks, teach it to others       Chapters 14-15
```

Every stage stands on its own. Many teams get most of the value at stage 3 and never need stage 4.

## Contents

**Part 1: Foundations**

1. [What an agent is, and when you need one](docs/01-what-an-agent-is.md)
2. [Your first agent](docs/02-first-agent.md)

**Part 2: Making one agent reliable**

3. [Context: what the agent knows before it starts](docs/03-context.md)
4. [Skills: packaging how your team works](docs/04-skills.md)
5. [Tools and MCP: connecting your systems](docs/05-tools-and-mcp.md)

**Part 3: Making it safe to leave alone**

6. [Human approval steps](docs/06-approvals.md)
7. [Evals and quality gates](docs/07-evals.md)
8. [Memory](docs/08-memory.md)

**Part 4: Scaling to production**

9. [Multi-agent setups: when they pay off](docs/09-multi-agent.md)
10. [Running agents in production](docs/10-production.md)
11. [Costs](docs/11-costs.md)
12. [Security](docs/12-security.md)
13. [Data protection and the EU AI Act](docs/13-data-protection-eu.md)

**Part 5: Practice**

14. [Common failure modes](docs/14-failure-modes.md)
15. [Teaching this as a workshop](docs/15-workshop.md)

**Reference:** [Glossary](docs/glossary.md) · [Sources](docs/sources.md)

## The running example

Most chapters use the same example so that the pieces connect: a **request desk agent** for a small company. It reads incoming customer requests from a shared inbox, looks up the customer in the CRM, drafts a reply, files a ticket and flags anything unusual. It is a realistic first production agent because it touches every hard problem at once: untrusted input (anyone can send an email), private data (the CRM), an external action (sending the reply) and a quality question (was the reply right?).

## How to use this guide

- **On your own:** read Part 1, then build. Come back to each later chapter when you hit the problem it solves. Each chapter ends with a short exercise.
- **As a team lead:** read chapters 6, 7, 12 and 13 before you let anyone connect an agent to company systems.
- **As a trainer:** chapter 15 has a half-day and a full-day agenda with exercises.

## A note on dates and numbers

Prices, product defaults and legal deadlines in this guide were checked on 17 December 2026 against primary sources, which are listed in [Sources](docs/sources.md). They change often. Where a number matters for a decision, check the linked source before you rely on it.

## About the author

Erik Waldenmaier designs, builds and runs AI automation for knowledge work: agents with human approval steps, document checks with source citations, and the evaluation setups that keep them honest. Before that he was an investment manager in venture capital, where he rebuilt his own due-diligence work around AI and helped colleagues adopt it. Coding agents write the code in his projects to his specifications; requirements, architecture, data flows, testing and operations are his. The "From practice" notes in this guide come from systems he runs daily. A public demo of one of them, a first-pass check of startup pitch decks against public registers, is at [scan.dd-assistant.de/demo](https://scan.dd-assistant.de/demo).

Corrections and suggestions are welcome as GitHub issues.

## License

© 2026 Erik Waldenmaier. This guide is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You may share and adapt it, including commercially, as long as you credit Erik Waldenmaier, link to this repository and the license, and indicate changes. Quoted third-party material stays with its owners.
