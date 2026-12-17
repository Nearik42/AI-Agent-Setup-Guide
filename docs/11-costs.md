# 11. Costs

Agent costs are easy to underestimate and easy to control, once you know where they come from.

## Where the money goes

Models are billed per **token** (roughly three quarters of an English word). You pay for input tokens (everything the model reads) and output tokens (everything it writes, including its internal reasoning on models that think before answering).

An agent re-sends its whole context on every step: the instruction file, the tool descriptions, the conversation so far and every tool result. A task with 30 steps therefore pays for the same instruction file 30 times. This is why the cost of an agent grows much faster than the length of the task, and why the advice in chapters 3 and 5 (short instruction files, few tools, compact tool results) is also cost advice.

## Prices as of 17 December 2026

List prices in USD per million tokens. Check the vendor pages before you plan with them.

| Model | Input | Cached input | Output |
|---|---|---|---|
| Claude Fable 5.2 | 8.00 | 0.20 | 40.00 |
| Claude Opus 5.5 | 4.00 | 0.20 | 20.00 |
| Claude Sonnet 5.5 | 2.00 | 0.10 | 10.00 |
| Claude Haiku 5.5 (prompts up to 100k tokens) | 0.10 | 0.01 | 0.50 |
| OpenAI gpt-6.3-astra (up to 272k tokens) | 8.00 | 0.40 | 40.00 |
| OpenAI gpt-6.2-sol (up to 272k tokens) | 2.00 | 0.10 | 10.00 |
| OpenAI gpt-6-luna | 0.10 | 0.01 | 0.50 |

Sources: [Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing), [OpenAI pricing](https://developers.openai.com/api/docs/pricing).

Three things stand out:

- **An 80-fold spread** between the cheapest and the most capable tier. Choosing the model per step is the biggest single lever.
- **Price cliffs for long prompts.** Haiku 5.5 costs five times as much above 100k tokens; OpenAI bills the whole request at a higher rate above 272k. Agent loops whose context keeps growing can cross these lines without anyone noticing.
- **Cached input is up to 20 times cheaper** than fresh input.

## The four levers

**1. Prompt caching.** The unchanging start of every request (instructions, tool descriptions) can be cached by the provider. Later requests read it at a fraction of the price. Writing to the cache costs a little extra (1.25 times the input price for a five-minute cache on Claude, twice the price for one hour), so caching pays off from the first or second reuse. Agent tools use caching automatically. The cache expires after a period without use, which is why a session that sits idle and then continues can suddenly cost more. Default cache durations have changed during 2026; check your tool's current documentation.

**2. Model routing.** Use the cheapest model that passes your eval set for each step. Typical split: a small model for sorting and extraction, a mid-tier model for most agent work, the top model for planning, hard judgement and review. Anthropic's own advice is to start with the strongest model and then test whether lower effort settings or smaller models hold the quality, measured as cost per *completed* task, not per call.

**3. Batch processing.** Work that does not need an answer within minutes (overnight classification, weekly analysis) can go through the batch interfaces at half price.

**4. Remove waste.** Anthropic's December 2026 harness study priced common habits on a support-desk benchmark. None of them improved accuracy:

| Habit | Extra cost per task |
|---|---|
| Emphasis words ("IMPORTANT", "you MUST") | +11% |
| "Double-check your work" instruction | +23% |
| Forcing delegation to subagents | +55% |
| A reviewer on every tool call | +89% |

Removing these patterns cut cost per task by about a quarter while accuracy slightly improved. Note that the study also found the opposite failure: a token budget set too low cut the success rate from 100% to 41%. Budgets should stop runaway runs, not starve normal ones.

## Spending limits

Set limits before the first unattended run:

- **Organisation and workspace limits** in the vendor console for API usage.
- **Per-run limits.** Claude Code accepts a maximum budget per run when started from a script.
- **Subscription plans** cap spend for interactive use; for team plans, administrators can set limits per person.
- **A gateway** between your agents and the model providers can enforce per-agent budgets and log every call.
- **Cloud credentials.** The most expensive documented agent incidents of 2026 were not runaway prompts but cloud accounts. InfoQ reported a small agency billed 14,000 USD in one day after attackers used leaked keys with full access to a cloud AI service, and an autonomous agent with full cloud access that ran up 6,531 USD in a day for a job that would fit on a 5 USD server. Cloud billing alerts can lag by up to a day. Give agents scoped credentials and hard quotas, not account-wide access.

## What to expect

For orientation: Anthropic reports that Claude Code in companies averages about 13 USD per developer per active day, 150 to 250 USD per month, with 90% of users below 30 USD per active day. Business agents with narrow tasks are usually far cheaper per run. The request desk, with plain-code filtering in front and a mid-tier model for drafts, should cost cents per request. Measure it on your eval set before you promise a number.

> **From practice.** For a first-pass check of startup pitch decks, cost per check was one of the eval metrics from the start, next to quality. That made model decisions simple: when a cheaper model held the quality on the test set, it went in; when it did not, the price difference did not matter. My scheduled pipelines each have a hard budget and stop when it is reached.

## Exercise

Run your eval set and record the cost per task. Then try one change at a time: shorten the instruction file, remove unused tools, switch one step to a smaller model. Keep a change only if quality on the eval set holds.
