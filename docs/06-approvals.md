# 6. Human approval steps

An approval step is the point where an agent stops and a person decides. It is the single most effective control you have, and it is easy to design badly.

## Why "ask before everything" fails

The intuitive design is to make the agent ask before each action. It fails for a simple reason: people stop reading. Anthropic measured that users approved 93% of the permission prompts in Claude Code. A control that is confirmed by reflex protects nothing, and it trains people to click "yes".

There is a second problem. An agent explains its plans in fluent, confident language. OWASP lists "human-agent trust exploitation" as one of the ten main risks for agentic applications (ASI09): a polished explanation can persuade a reviewer to approve something harmful.

The answer is not more approvals, but approvals in the right places, with the right information on screen.

## Three tiers

Sort every action the agent can take into one of three tiers. Vendors have converged on this structure: Claude Code's auto mode and Codex's reviewer both let low-risk actions run, check medium-risk actions automatically, and block or escalate a defined critical set.

| Tier | What | Examples | Control |
|---|---|---|---|
| **1. Read** | Reads data, changes nothing | Search the CRM, read emails, open documents | Runs freely. Logged. |
| **2. Reversible, internal** | Changes something inside the company that can be undone | Create a draft, file a ticket in "new" status, write to a working folder, create a branch | Runs freely or behind an automated check. Logged. Easy to roll back. |
| **3. Irreversible or external** | Cannot be undone, or leaves the company | Send an email, pay, delete, publish, deploy, change master data, grant access | A person approves the exact action, or the agent has no tool for it at all. |

Two rules make this work:

1. **The tier belongs to the action, not to the agent.** The same agent can read freely and still need approval to send.
2. **When in doubt, tier 3.** You can move an action down a tier after you have measured that it is safe (chapter 7). Moving it up after an incident is more expensive.

Anthropic's default block list for auto mode is a useful checklist for tier 3. It groups more than twenty rules into four categories: destroy or exfiltrate (mass deletion, sending internal data out), weaken security (disabling logging, adding access keys, editing the agent's own permissions), cross trust boundaries (running code from outside, scanning stored credentials) and bypass review (pushing directly to production). Translate each category into your own systems.

## What a good approval request shows

The approver should be able to decide in under a minute without opening another system. An approval request contains:

- **The exact action and its parameters.** Not "send the reply to the customer", but the recipient address, subject and full text.
- **The evidence.** The source records the agent relied on, with links. For a reply: the CRM record and the original email.
- **What the agent was unsure about.** Missing data, assumptions, anything outside the normal pattern.
- **What happens on approve, reject and no answer.** Rejection and silence must both lead to a safe state. A request that is not answered within its deadline expires; it is not executed.

For the request desk, an approval card might look like this:

```
SEND REPLY                                    Ticket 4711 · Tier 3
To:       j.meyer@example.com
Subject:  Re: Delivery of order 20931

[full draft text]

Based on:  CRM order 20931 (status: shipped 12 Dec, carrier tracking linked)
           Customer email of 15 Dec
Unsure:    Customer mentions a second order; none found in CRM.

[Approve]  [Edit]  [Reject]          Expires in 24 h, then stays a draft.
```

## Enforce it outside the model

An approval rule written in an instruction file is a request to the model. An approval rule enforced by the harness is a control. The difference matters because a prompt injection (chapter 12) or a simple misunderstanding can talk a model out of a written rule.

Enforcement options, from simplest to strongest:

- **Do not give the agent the tool.** If the agent can only create drafts, it cannot send. This is the strongest control and the most underused.
- **Permission rules.** Claude Code and Codex let you deny specific tools or commands in every mode. Deny rules apply even in the most permissive modes.
- **Hooks.** Claude Code runs your own scripts before or after tool calls. A pre-tool hook can block an action or route it to an approval queue, regardless of what the model decided.
- **Approval in the framework.** The OpenAI Agents SDK lets you mark a tool as needing approval; the run pauses, saves its state and resumes after the decision, even days later.
- **Approval in the target system.** A separate service account for the agent that can only create objects in "draft" status, and a human role that can publish them.

## Give the agent its own identity

An agent should never act with a person's credentials. Give it its own service account per system, with write access limited to the objects and states it needs. This has three benefits: the logs show which actions came from the agent; you can revoke the agent's access without locking out a person; and a leaked agent credential can do far less damage. Anthropic's cloud version of Claude Code applies the same idea: credentials never enter the agent's sandbox, and a proxy checks each operation before it attaches the real token.

## Move the line with evidence

Approval steps are not permanent. A sensible progression for the request desk:

1. Weeks 1-4: every reply is a draft; a person sends.
2. When the evaluation set (chapter 7) shows that a category, for example "order status", is correct in at least 98 of 100 cases and the errors are harmless: replies in that category go out automatically, with a daily sample review.
3. Complaints, contract questions and anything flagged as unusual stay in tier 3.

Record each such decision with the evidence behind it in DECISIONS.md.

> **From practice.** In my context and approval system, every action the agent can take is listed in a capability register with its tier and whether it needs approval. Reading mail, documents and bank data runs freely; bank access is read-only by design. Drafting is free. Sending mail and writing to the calendar happen only after I approve the specific item, which I can do from a chat message on my phone. The register is enforced in code, outside the model, so no instruction in an email can change it. When I designed approval workflows in venture capital earlier, for processes between portfolio, investment and legal teams, the same principle held: the approval has to sit where the irreversible step happens, and the approver has to see what they are approving.

## Exercise

List every action of your agent and assign a tier. For each tier-3 action, write down how it is enforced: no tool, deny rule, hook, framework approval or target-system permission. Any tier-3 action enforced only by a sentence in the instruction file is an open finding.
