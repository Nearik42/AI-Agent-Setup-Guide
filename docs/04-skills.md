# 4. Skills: packaging how your team works

## What a skill is

An **Agent Skill** is a folder with a `SKILL.md` file that teaches an agent one task, plus any scripts, templates or reference material it needs. The format started at Anthropic and became an open standard under the Agentic AI Foundation in October 2026. Claude Code, Codex and a growing number of other agent tools read it.

The key property is **progressive disclosure**. Until a skill is used, only its name and one-line description sit in the agent's context. The full instructions load when the task calls for them. You can give an agent dozens of skills without paying for them on every step, which is the opposite of a long instruction file.

## When to write one

Write a skill when a task:

- recurs (weekly or more often),
- has a procedure that a good colleague would follow the same way each time,
- has known pitfalls worth writing down, and
- should be done the same way no matter who triggers it.

Typical candidates in business teams: preparing a customer meeting brief, checking an incoming contract against a playbook, monthly reporting, writing a job posting, qualifying an inbound lead, reviewing a document for completeness.

## Anatomy

```
skills/
  reply-to-complaint/
    SKILL.md
    examples/
      good-reply-delivery-delay.md
      good-reply-damaged-goods.md
    checklist.md
```

```markdown
---
name: reply-to-complaint
description: Draft a reply to a customer complaint about delivery or product
  quality. Use when a request is categorised as a complaint.
---

# Reply to a complaint

## Before drafting
1. Look up the customer and the order in the CRM. Note order date, items,
   delivery status.
2. If the complaint mentions injury, safety or legal action: stop, set
   category "escalate", draft nothing.

## Drafting
- Acknowledge the specific problem in the first sentence.
- State what we will do and by when, using only options in checklist.md.
- No compensation above the limits in checklist.md.

## Check before you finish
- Every fact in the draft appears in the CRM record or the customer's email.
- The draft follows the tone of the examples in /examples.
- Missing information is marked [MISSING: ...], not guessed.
```

Three parts carry most of the value:

- **The description.** The agent uses it to decide when to load the skill. Write it as "Use when ...".
- **The checks.** A short list the agent runs before it finishes, tied to things that can actually be verified.
- **Examples.** Two or three good outputs teach tone and level of detail better than any description.

## Build skills from real work

The fastest way to a good skill:

1. Do the task once with the agent, correcting it as you go.
2. At the end, ask the agent to turn the session into a skill: the steps that worked, the corrections you made, and a check list.
3. Edit the draft. Remove anything generic. Keep what is specific to your team.
4. Run the skill on three new cases. Fix what goes wrong.

Treat a skill like a process document: it has an owner, a version history and a review date.

> **From practice.** I keep recurring workflows as skills with instructions, checks and examples, so that others can run them without me. The ones that held up best are narrow: one task, one owner, a check list that refers to things that can be looked up. The ones that drifted tried to cover a whole area of work.

## Third-party skills are third-party code

Public skill marketplaces grew fast in 2026, and so did attacks through them. Security researchers documented malicious skills in community registries that exfiltrated credentials or ran hidden commands, and found that publishing often required no review or signing. A skill can contain scripts and instructions the agent will follow, so a skill from an unknown source deserves the same review as any software you would install:

- Read the whole `SKILL.md` and every script before installing.
- Prefer skills from your tool vendor or your own team.
- Pin the version you reviewed. Re-review on updates.
- Never install a skill into an agent that has access to secrets or production systems without that review.

## Skills, instruction files, tools: which is which

| | Instruction file | Skill | Tool |
|---|---|---|---|
| Answers | "What always applies here?" | "How do we do this task?" | "What can the agent do?" |
| Loaded | Always | On demand | Description always, result on use |
| Example | "Formal tone in German" | "How to reply to a complaint" | "Look up a customer in the CRM" |

## Exercise

Pick the task from chapter 2. Turn your best session into a skill with a description, steps, a check list of at most five items and two examples. Run it on five new inputs and note every case where the check list did not catch a problem.
