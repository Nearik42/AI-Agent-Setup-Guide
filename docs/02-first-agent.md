# 2. Your first agent

This chapter gets one agent running on one real task, with you watching. Plan an afternoon.

## Choose a tool

| You want to... | Use | Notes |
|---|---|---|
| Work with files, documents and data on your own machine | **Claude Code** or **OpenAI Codex** (terminal, desktop app or IDE extension) | The most capable general-purpose agents. Despite the names, both are not only for code: they read and write documents, run analyses and call tools. |
| Stay in a chat window and connect company tools | **Claude** or **ChatGPT** desktop apps with connectors | Lower barrier, less control over permissions and files. Good for exploring, weaker for repeatable work. |
| Automate a fixed process with a model in one step | **n8n**, **Make**, **Power Automate** | A workflow, not an agent. Often the right answer (chapter 1). |
| Run an agent as part of your own product or service | **Claude Agent SDK**, **OpenAI Agents SDK**, **Claude Managed Agents** | For chapter 10. Not the place to start. |

For this guide, pick Claude Code or Codex. Install it from the vendor's current instructions ([Claude Code](https://code.claude.com/docs), [Codex](https://developers.openai.com/codex)); install steps change too often to copy here. Both tools work with a subscription plan or with pay-per-use API keys. Start with a subscription: it caps your spend while you learn.

If the terminal is new to you, you need about five commands: `pwd` (where am I), `ls` (what is here), `cd` (go somewhere), `mkdir` (make a folder) and starting the agent itself. After that, you talk to the agent in plain language. The desktop apps of both tools offer the same agent without a terminal.

## Choose where it runs

| Where | Good for | Watch out for |
|---|---|---|
| Your laptop | Learning, interactive work, private files | Stops when the lid closes. The agent can reach everything your user account can reach, so use a dedicated working folder. |
| A cloud sandbox from the vendor (Claude Code on the web, Codex cloud) | Long tasks, parallel tasks, no setup | Your files and repositories go to the vendor's environment. Check what your company allows. |
| A server you control | Agents that run on a schedule or respond to events | You are now operating a server: updates, backups, access, monitoring. |
| A managed agent platform | Production agents inside a product | Chapter 10. |

Start on your laptop, in a new folder that contains only copies of the files the task needs.

## Understand the permission modes before the first task

An agent acts through tools. The permission mode decides which actions run without asking you. This is the most important setting you will touch.

Claude Code has six modes (as of December 2026):

| Mode | What runs without asking | Use it for |
|---|---|---|
| `default` | Reading only | Your first sessions; anything sensitive |
| `acceptEdits` | Reading, plus editing files in the working folder | Trusted document or code work in one folder |
| `plan` | Research and a proposal; no changes until you approve the plan | Any task where you want to see the approach first |
| `auto` | Everything, but a classifier checks each action first and blocks risky ones | Day-to-day interactive work once you know the tool |
| `dontAsk` | Only pre-approved tools; everything else is refused | Locked-down automation |
| `bypassPermissions` | Everything | Only inside an isolated container or virtual machine |

Codex uses the same idea with different names: sandbox modes (`read-only`, `workspace-write`, `danger-full-access`) and approval policies (`on-request`, `never`, `granular`), plus an optional reviewer agent that refuses critical actions. By default Codex runs without network access.

Two facts to keep in mind:

- **Auto mode is useful and imperfect.** Anthropic published its own error rates: the classifier blocks 0.4% of harmless actions and lets 17% of genuinely overeager actions through (on a small sample of 52). Anthropic itself says it is not a replacement for careful human review on high-stakes systems.
- **Rules you write in instruction files are not permissions.** If an action must never happen, block it in the permission settings or with a hook (chapter 6), not only with a sentence in a text file.

## The first session

1. Create a folder, copy in the material for one task (for the request desk: twenty anonymised past customer emails and your current reply templates).
2. Start the agent in that folder in **plan mode**.
3. Give it the goal, the constraints and the definition of done in one message:

```
Goal: For each email in /inbox, classify the request (order status, complaint,
contract question, other) and draft a reply using the templates in /templates.

Constraints: Do not invent order numbers, dates or prices. If information is
missing, write [MISSING: what] in the draft instead of guessing.

Done when: /out contains one draft per email, and /out/summary.csv lists file
name, category and a one-line reason for each.
```

4. Read the plan. Correct it if it misunderstands the task. Approve it.
5. Let it work. Watch which tools it calls.
6. Check five drafts by hand against what a good colleague would have written.

## What to look for

- **Did it ask, or guess?** A good first result has `[MISSING: ...]` markers where information was genuinely absent.
- **Did it follow the definition of done?** If the summary file is missing, your instruction was too soft or too long.
- **Where did it spend effort?** Long detours usually mean missing context, which is the subject of chapter 3.

Write down every correction you had to make. That list becomes your first instruction file (chapter 3) and your first test cases (chapter 7).

## Exercise

Run your chosen task from chapter 1 three times in fresh sessions with the same instruction. Compare the outputs. Where they differ, your instruction leaves room for interpretation. Tighten it and run again.
