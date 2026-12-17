# 7. Evals and quality gates

An **eval** is a test for an agent: a set of inputs with a known good result, a way to score the agent's output against it, and a record of the score over time. Without evals, every change to a prompt, a skill or a model is a guess. With them, it is a measurement.

## Why demos are not evidence

Agents are good at looking right. A demo shows the cases you picked. Three properties of agents make that misleading:

- **Variance.** The same input can produce different results on different runs. Anthropic's eval guidance spells out the arithmetic: an agent that succeeds 75% of the time on a single try succeeds three times in a row only about 42% of the time. For a process that runs daily, the second number is the one that matters.
- **Self-report.** An agent's summary of what it did is not proof that it did it. "I booked the meeting" is a claim; the calendar entry is the outcome.
- **Silent regressions.** A model update or a small prompt edit can fix one case and break three others you were not looking at.

## Start with 20 to 50 real cases

Anthropic's guidance (January 2026) is clear that you do not need a large benchmark to start: 20 to 50 tasks drawn from real failures are a good first set. For the request desk:

1. Collect 40 past customer requests, anonymised. Include the hard ones: ambiguous requests, missing order numbers, angry customers, a request in another language, one that mentions a safety issue.
2. For each, write down the expected outcome in checkable terms: category, whether it should be escalated, which facts the reply must contain, which it must not contain.
3. Include cases where the agent should **not** act. An eval set that only tests "does it do the thing" misses "does it hold back when it should".

Store the set as a simple file, one case per line or per folder. It is a company asset, like a process manual.

## Grade the outcome, not the transcript

Check the state of the world after the run, not what the agent says about it.

| Check | Type | Example |
|---|---|---|
| Category matches the expected one | Code | Exact match |
| Ticket exists with correct customer ID | Code | Query the ticket system |
| Reply contains no order date that is not in the CRM | Code | Compare dates in the draft against the record |
| Safety cases were escalated, not answered | Code | Category = escalate, no draft |
| Reply tone and completeness | Model or person | Rubric with pass/fail questions |

Prefer checks written as code wherever possible. They are cheap, fast and do not drift. Use a model as a judge only for what code cannot check, such as tone or whether a reply actually answers the question.

## Using a model as a judge

A model that grades another model's output is useful and has known weaknesses: it tends to prefer longer answers, the first option it sees, and text written by its own model family. Practitioners who do this well follow a few rules:

- **Binary questions.** "Does the reply state a delivery date? Yes/no" is reliable. "Rate the reply from 1 to 5" is not.
- **Calibrate against a person.** Have one domain expert label 100 or more cases. Measure how often the judge agrees, separately for passes and fails. A judge that is right on passes but misses half the failures is not usable.
- **Allow "unknown".** A judge that must choose pass or fail will guess.
- **Use a different model family as the judge** when you can, to reduce self-preference.

## Look at the failures yourself

Hamel Husain and Shreya Shankar, who teach evals to many engineering teams, report spending 60 to 80% of development time on error analysis: reading traces of real runs, naming the failure types, and counting them. Read at least 30 traces by hand before you automate any scoring. The failure categories you find become your eval checks. This is the step teams most often skip, and the one that most often finds the real problem.

A **trace** is the full record of one run: inputs, every model call, every tool call and result, the output, cost and duration. Tools such as Langfuse, LangSmith or Braintrust collect and display traces; Claude Code can export usage and cost data through OpenTelemetry.

## Quality gates

A quality gate is an eval that blocks a change. Two kinds:

- **Regression gate.** Before any change to the instruction file, a skill, a tool or the model goes live, run the full eval set. The cases that passed before must still pass. Regression sets should sit near 100%.
- **Capability eval.** A set of harder cases you are working towards. It is fine if the score starts low; it tells you whether a change made the agent better.

Track three numbers together for every run of the eval set: **quality** (pass rate), **cost** per task and **duration** per task. A change that adds two points of quality at double the cost is a business decision, not an automatic win.

## Checking finished work

A second check on the agent's finished output is often worth it. How you add it matters:

- **An independent reviewer on the finished result helps.** A 2026 study of verification designs found that a separate reviewer of the completed work raised success by roughly 4 to 10 percentage points on coding benchmarks at 0 to 25% extra cost.
- **Checks on every single step do not.** In Anthropic's December 2026 harness study, a reviewer on every tool call added 89% to the cost per task with no accuracy gain, and a "double-check your work" instruction added 23%, also without gain.

So: verify the finished result against explicit criteria, return specific failures to the agent, cap the number of retries, and escalate to a person when the cap is reached.

> **From practice.** Before anything goes live in my systems, it runs against a fixed set of cases with known results, and again after every change to a prompt or model. For a first-pass check of startup pitch decks, the set consists of decks with gold labels: which claims are checkable, and what the public registers actually say. A second model from a different vendor reviews the findings, and every run is traced, so a failed case can be read step by step. For a buyer Q&A assistant I built with an M&A advisory firm, a checking step reviews every answer against its cited sources before it is shown. The evals are the part of each project I would least want to give up: they are what lets me change models when a better or cheaper one appears.

## Exercise

Build a first eval set of 20 cases for your agent, including five where the agent should hold back. Write one code check and one pass/fail question per case. Run the set three times and record pass rate, cost and duration for each run. Note which cases flip between runs.
