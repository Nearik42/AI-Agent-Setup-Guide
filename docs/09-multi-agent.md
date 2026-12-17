# 9. Multi-agent setups: when they pay off

A multi-agent setup splits work across several agents, usually a lead agent (orchestrator) that hands sub-tasks to others (subagents or workers). It is the most over-recommended pattern in the field. It can work very well, and it always costs more.

## What the evidence says

- **It can win on hard, broad tasks.** Anthropic's 2025 research system, with a lead agent and several parallel subagents, beat a single agent by 90% on an internal research evaluation.
- **It always costs more.** In the same report, multi-agent systems used about 15 times the tokens of a chat. Anthropic's January 2026 guidance puts the typical overhead at 3 to 10 times the tokens of a single agent. Claude Code's experimental agent teams use about 7 times the tokens of a normal session.
- **Forced delegation does not help.** In Anthropic's December 2026 harness study, making the agent delegate to subagents raised cost per task by about 55% without improving accuracy. An independent study the same month found that switching on subagents in Codex tripled cost on a coding benchmark with no gain.
- **Splitting by job title backfires.** A planner agent, an implementer agent, a tester agent and a reviewer agent sounds like a team. In practice, Anthropic found it creates a "telephone game" in which agents spend more tokens coordinating than working. Cognition, the company behind the Devin coding agent, made the same argument in 2025: every action carries implicit decisions, and agents that do not share full context make conflicting ones.

## The three cases where it pays off

Anthropic's January 2026 guidance names three situations. They are a good test.

1. **Context protection.** A sub-task produces a lot of material that the main agent does not need: searching 200 documents to find the five relevant passages, reading a long log to find one error. A subagent does the search in its own context and returns only the result. The main agent stays focused.
2. **Truly independent parallel work.** Several pieces of work that do not depend on each other: research on five competitors, checking ten contracts against the same playbook. The gain is thoroughness more than speed.
3. **Specialisation.** One agent would need more than about 20 tools, or very different domains, or conflicting modes of working.

If your case is none of these, use one agent.

## Patterns that work

**Fan-out for reading, one agent for deciding.** Subagents read, search and summarise in parallel. One agent holds all decisions and all write actions. This keeps the coordination problem small because the subagents' work is read-only.

**Maker and checker.** One agent produces, a separate agent checks the finished result against explicit criteria (chapter 7). The checker sees the output and the criteria, not the maker's reasoning, so it is not talked into agreement. Cap the number of rounds.

**Parallel work in separate workspaces.** For tasks that change files, give each agent its own copy (in software teams, a separate branch or "worktree") so that they cannot overwrite each other, and merge the results deliberately.

**An expensive advisor, a cheaper worker.** Use the strongest model for planning and review and a faster, cheaper one for execution. Measure on your eval set whether the cheaper worker holds the quality; often it does for routine steps and does not for judgement calls.

## Hand-offs

Most multi-agent failures happen at the hand-off. A good task description for a subagent is self-contained:

```
Task: Check contract supplier_042.pdf against the playbook in /playbook.md.
Return: a table with clause, playbook rule, finding (ok / deviation / missing),
and the exact quote from the contract for every deviation.
Do not: suggest new wording, contact anyone, write any file.
Context you need: we are the buyer; governing law must be German.
```

It states the goal, the output format, what not to do and the one piece of context that is not in the files. The orchestrator checks the returned table before it uses it.

## The request desk with more than one agent

The request desk does not need multiple agents for single requests. It might use one for a second job: a weekly review agent that reads all of the week's tickets and drafts, groups recurring problems and proposes changes to the templates. That is a separate agent with its own instruction file, its own read-only tools and its own schedule. Separate agents for separate jobs are simpler than one agent orchestrating many.

> **From practice.** For software work I use a build-and-review setup: one agent builds to a written specification, a second agent from a different model vendor reviews the finished change against the same specification and the tests. For everything else, one agent with good skills has been enough. Each time I tried splitting a task by roles, the result got slower and more expensive without getting better.

## Exercise

Take a task you think needs several agents. Write down which of the three cases applies, and what each subagent would return to the lead. If you cannot name the case or the return value, run the task with one agent first and measure.
