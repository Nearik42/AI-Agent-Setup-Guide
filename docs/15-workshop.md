# 15. Teaching this as a workshop

This chapter is for anyone who wants to teach the material to a team. The format is designed for business teams without a software background: operations, finance, sales operations, legal, investment and consulting teams.

## Before the workshop

- **One real use case per participant or pair,** chosen in advance with the exercise from chapter 1. Generic examples produce generic learning.
- **Anonymised sample data** for each use case: 20 to 40 real inputs (emails, documents, records) with personal data removed or replaced.
- **Agent tool access** for every participant, with a subscription plan or a capped API key, and the permission mode set to `default` or `plan`. Test the installation on the participants' actual machines a week before.
- **A data rule** agreed with the data protection officer: which data may be used in the workshop and with which provider.

## Half-day format (4 hours)

| Time | Block | Content | Chapters |
|---|---|---|---|
| 0:00 | Frame | Chat, workflow, agent; when not to use an agent; the request desk example | 1 |
| 0:30 | First run | Each pair runs their task in plan mode, then executes; records every correction | 2 |
| 1:30 | Break | | |
| 1:45 | Context | Turn the corrections into an instruction file of under 60 lines; run again; compare | 3 |
| 2:30 | Approvals | Assign tiers to every action of the use case; identify tier-3 actions and how they would be enforced | 6 |
| 3:15 | Evals | Write ten test cases including three "should hold back" cases; run them | 7 |
| 3:50 | Close | What would it take to run this unattended? Each pair names one blocker | 10 |

## Full-day format (7 hours)

The half-day agenda, plus:

| Block | Content | Chapters |
|---|---|---|
| Skills (45 min) | Turn the best session into a skill with checks and examples; test it on new inputs | 4 |
| Tools (45 min) | List the tools the use case needs; replace writes with drafts; discuss MCP and where servers come from | 5 |
| Security and data (60 min) | Draw the data flows; mark the lethal trifecta; write the one-page inventory | 12, 13 |
| Costs (30 min) | Measure cost per task on the eval set; try one change and compare | 11 |

## Teaching notes

- **Let people see failure early.** The first run in the morning should produce at least one confident, wrong result. It makes evals and approvals self-explanatory afterwards.
- **Keep the agent in plan mode** for the first hour. Reading a plan before execution is the fastest way to understand how an agent thinks.
- **Keep everything written.** Corrections, instruction files, tier lists, test cases. At the end of the day each pair takes home a folder that is the start of a real project.
- **Do not demo multi-agent setups** in a first workshop. They impress and they distract. Mention chapter 9 and move on.
- **End with ownership.** The most common reason pilots stall is not technology but the missing owner. Ask each pair who would own their agent.

## Exercises by chapter

Every chapter of this guide ends with an exercise. For a workshop series (for example, six sessions of 90 minutes), use one chapter per session in the order 1-2, 3-4, 5-6, 7, 8-11, 12-13, with the participants' own use case carried through all sessions.

> **From practice.** When I helped colleagues adopt AI in investment work, the sequence that worked was: first improve each person's own analysis work, then share what worked as a common knowledge base, and only then look at processes across teams. Tools came last. The workshop format above follows the same order: one person, one real task, then the shared structure around it.
