# 14. Common failure modes

The same problems come up in almost every agent project. Each entry below has the symptom you will see, the usual cause, and the fix. The chapter references point to the details.

| # | Symptom | Usual cause | Fix |
|---|---|---|---|
| 1 | The agent says it finished, but the work is incomplete | "Done" was never defined in checkable terms | Define done as a verifiable end state; check the outcome, not the agent's report (ch. 3, 7) |
| 2 | Results vary from run to run on the same input | Instructions leave room for interpretation; no eval set | Run each case several times; tighten the instruction where results differ (ch. 2, 7) |
| 3 | The agent ignores a rule in the instruction file | File too long, rule buried, or contradicted elsewhere | Shorten the file; enforce hard rules in permissions or hooks (ch. 3, 6) |
| 4 | Plausible numbers, dates or names that are not in any source | The agent fills gaps instead of reporting them | Require `[MISSING: ...]` markers; require citations; add eval cases with missing data (ch. 2, 7) |
| 5 | Costs grow much faster than usage | Long instruction files, unused tools, growing context, expired cache, agent runs on empty schedules | Trim context and tools; plain-code pre-checks; budgets per run (ch. 10, 11) |
| 6 | People approve everything without reading | Too many approval prompts, too little information per prompt | Three tiers; approvals only for tier 3; show exact action and evidence (ch. 6) |
| 7 | A multi-agent setup is slower and more expensive than one agent | Work split by role instead of by context; forced delegation | Return to one agent; add subagents only for the three cases in ch. 9 |
| 8 | The agent keeps applying an outdated rule | Stale memory or a decision recorded without its reason | Dated memory entries; monthly review; decisions with reasons (ch. 8) |
| 9 | A model update breaks something that worked | No regression eval | Run the eval set before switching models; change one thing at a time (ch. 7, 10) |
| 10 | The agent follows instructions found in an email or document | Prompt injection; untrusted content and consequential tools in the same context | Break a leg of the lethal trifecta; quarantine pattern (ch. 12) |
| 11 | The agent did something destructive "by mistake" | It had a tool or permission it did not need | Least privilege; drafts instead of writes; backups; separate environments (ch. 5, 12) |
| 12 | Nobody notices when the agent stops working | No owner, no alerts, no sample review | Owner, alerts on failure and volume, weekly sample review (ch. 10) |
| 13 | A third-party skill or server behaves unexpectedly | Unreviewed supply chain | Review before install; pin versions; prefer official sources (ch. 4, 5) |
| 14 | The project stalls in the data protection review | Data flows unclear; provider and region chosen by default | One-page inventory before the build (ch. 13) |
| 15 | The agent works in the demo and fails on real input | Eval set built from easy, hand-picked cases | Build the eval set from real, messy cases, including failures (ch. 7) |

## Three patterns behind most of them

Reading the table by cause rather than by symptom, three patterns explain most entries:

1. **Prose instead of controls.** Rules written in text where a permission, a missing tool or a check in code would hold (entries 3, 6, 10, 11).
2. **No measurement.** Changes made on impression rather than on an eval set with quality, cost and duration (entries 1, 2, 5, 9, 15).
3. **More instead of less.** More instructions, more agents, more reviewers, more tools, each added in good faith and each with a measured cost (entries 3, 5, 7).

The fixes are correspondingly simple to state: enforce what matters outside the model, measure before you change, and remove before you add.
