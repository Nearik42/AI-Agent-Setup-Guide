# 10. Running agents in production

An agent is in production when it runs without you watching: on a schedule, on an incoming event, or as part of a service others use. This changes the questions from "does it work?" to "what happens when it does not, and who notices?"

## Triggers

| Trigger | Example | Note |
|---|---|---|
| Schedule | Every weekday at 7:00, summarise new requests | Simple. Make sure a run that finds nothing to do costs almost nothing. |
| Event | New email in the shared inbox, new file in a folder, webhook from the CRM | Needs a small always-on service that receives the event and starts the run. |
| Request | A colleague asks the agent in a team chat | The agent acts with its own permissions, not the colleague's. Decide which requests it accepts from whom. |

Both Claude Code and Codex can run without the interactive interface ("headless"), so the same agent, skills and instruction file you developed interactively can be started by a scheduler or a script. Headless runs need the permission settings from chapter 6 to be complete: there is nobody to ask. In Claude Code, auto mode in a headless run stops instead of asking when it would need a human.

## Put cheap checks in front of expensive agents

The most effective production pattern of 2026 is boring: let plain code decide whether the agent needs to run at all. Grafana described its always-on monitoring agents in November 2026. Each run first executes ordinary code, then makes a single call to a small model without tools that decides whether to escalate. Only then does a full agent investigate. The median monitor costs under 5 USD a month; a full agent investigation costs 0.56 to 1.26 USD, so running one every ten minutes would cost thousands a month.

For the request desk: a script fetches new emails and drops newsletters, auto-replies and duplicates. A small model sorts the rest into categories. The full agent only runs for requests that need a lookup and a draft.

## Platforms for production agents

When an agent becomes part of a service, you have three options:

- **Your own harness on your own infrastructure,** using an agent SDK (Claude Agent SDK, OpenAI Agents SDK). Most control, most work.
- **A managed agent service.** Claude Managed Agents provides the harness, sandboxes, credential handling and session history as a service; hosted use is billed as model usage plus a small fee per session-hour (0.08 USD as of December 2026). A self-hosted variant, in which everything except the model calls runs in your own environment, entered private beta in November 2026.
- **A workflow platform with agent steps** (n8n and similar). Good when most of the process is fixed and the agent handles one step.

Whichever you choose, the design principles of chapters 5 to 7 apply unchanged.

## What to have in place before go-live

- **An owner.** One named person who is responsible for the agent's behaviour, reviews its failures and approves changes.
- **A kill switch.** One documented action that stops the agent immediately: disable the schedule, revoke its credentials. Test it.
- **Budgets.** A hard spending limit per run and per month (chapter 11).
- **Logs and traces** of every run, kept for a defined period (chapter 13 on retention).
- **Alerts** on failure, on budget thresholds and on unusual volume. An agent that suddenly makes ten times the usual number of tool calls is either broken or under attack.
- **Rollback.** Instruction files, skills and tool configuration in version control, so that "go back to last week's version" is one step.
- **A regression eval** that runs on every change (chapter 7).
- **A sample review.** Someone reads a handful of real outputs every week, even when all metrics look fine.

## Change management

Treat changes to an agent like changes to a process:

- Change one thing at a time: the model, a skill, a tool or the instruction file.
- Run the eval set before and after. Record quality, cost and duration.
- Roll out to a share of traffic first if volume allows.
- When a vendor releases a new model version, do not switch on the day of release. Run your evals, then switch.

> **From practice.** My intake pipelines, which read new messages from a mailbox and turn them into structured records, run on timers without supervision. Each starts with plain code that fetches and filters new messages, uses a model only as an extractor whose quotes are checked against the source text, and stops at a fixed budget. The context and approval system has run daily since June 2026. What kept these systems stable was not the model choice but the dull parts: budgets, logs, a regression suite and a way to switch any of them off in one step.

## Exercise

Write the go-live checklist for your agent using the list above. For each item, name the person and the tool. Test the kill switch before the first unattended run.
