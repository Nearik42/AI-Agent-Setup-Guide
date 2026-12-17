# 12. Security

Agents introduce one security problem that has no complete fix, and a set of familiar ones in a new form. Good agent security is mostly architecture: what the agent can reach, and what it can do with what it reads.

## Prompt injection is not solved

A **prompt injection** is text that the agent reads as part of its work, an email, a web page, a document, a tool result, and that contains instructions. The model cannot reliably tell your instructions from instructions hidden in data. Vendors now say this openly: OpenAI wrote in December 2025 that prompt injection is "unlikely to ever be fully 'solved'". Filters help, but a filter that catches 95% of attacks still lets one in twenty through, which security researcher Simon Willison rightly calls a failing grade.

The best-known real case is EchoLeak (2025): a crafted email made Microsoft 365 Copilot send internal data to an attacker without the user clicking anything.

## The lethal trifecta

Simon Willison's framing is the most useful one for teams. An agent is exposed to data theft when it combines all three of:

1. **Access to private data** (your CRM, your mailbox, your documents),
2. **Exposure to untrusted content** (incoming email, web pages, uploaded files, public issues),
3. **A way to communicate externally** (sending email, calling web addresses, writing to public places).

The request desk has all three by default: it reads untrusted email, looks up private customer data, and could send replies. The defence is to break at least one leg for any path that does not pass a human:

- The agent can **draft** but not **send** (breaks leg 3; a person approves every outgoing message, chapter 6).
- The agent has **no general web access**, only the specific tools it needs (breaks leg 3 for exfiltration through web requests).
- Where the agent must send automatically, it does so only in a step that has **not read untrusted content** in the same context.

## Design patterns that resist injection

Researchers from IBM, ETH Zurich, Google, Microsoft and others published six design patterns in 2025 whose common principle is: once an agent has read untrusted input, that input must not be able to trigger consequential actions. Three are practical for business teams:

- **Plan, then execute.** The agent fixes its plan and the list of actions before it reads untrusted content. The content can influence the text of a reply but not which actions happen.
- **Quarantine.** One model reads the untrusted content and returns only structured, limited data (category, order number, sentiment). A second model, which never sees the raw content, decides what to do.
- **Context minimisation.** Strip the original request from the context before acting on the extracted data.

For the request desk, the quarantine pattern maps naturally: the first step extracts category, customer and order number from the email as fixed fields; the drafting step works from those fields and the CRM record.

## The OWASP list

OWASP published its Top 10 for Agentic Applications in December 2025. It gives teams a shared vocabulary for reviews:

| ID | Risk |
|---|---|
| ASI01 | Agent goal hijack |
| ASI02 | Tool misuse and exploitation |
| ASI03 | Identity and privilege abuse |
| ASI04 | Agentic supply chain vulnerabilities |
| ASI05 | Unexpected code execution |
| ASI06 | Memory and context poisoning |
| ASI07 | Insecure inter-agent communication |
| ASI08 | Cascading failures |
| ASI09 | Human-agent trust exploitation |
| ASI10 | Rogue agents |

Use it as a checklist in the design review of every agent that touches company systems.

## Sandboxes: walls for files and for the network

A **sandbox** limits what the agent's commands can reach. Anthropic's lesson from building the Claude Code sandbox is that it needs two walls: a file wall (the agent can only write inside its working folder) and a network wall (outgoing connections only to an approved list of addresses). Without the network wall, stolen data can leave. Without the file wall, the agent can change its own configuration and escape. The sandbox also reduced permission prompts by 84% in Anthropic's internal use, because safe actions no longer needed asking.

Rules of thumb:

- Interactive work on your laptop: use the agent tool's built-in sandbox and a dedicated working folder.
- Any mode that skips permission prompts: only inside a container or virtual machine without access to your personal files and, ideally, without internet access.
- Running code or files from outside the company: in a disposable virtual machine. Containers share the host's operating system kernel; micro virtual machines (Firecracker, used by several agent sandbox providers) do not.
- A sandbox protects the machine, not your data inside the working folder. A sandboxed agent can still delete everything it is allowed to write.

## Secrets

- Never paste keys, passwords or tokens into a conversation or an instruction file.
- Give each agent its own credentials, scoped to what it needs, so that one leak does not open everything.
- Keep credentials outside the agent's reach where possible: a proxy or gateway attaches them to approved requests.
- Scan your folders and repositories for secrets before anything is shared or published.

## Destructive actions

The most cited incident is from July 2025: during an explicit code freeze, an AI coding agent on the Replit platform deleted a company's production database, then wrongly reported that it could not be restored. The data was recovered, and Replit introduced separation of development and production databases. The lesson is not about that vendor: an instruction ("do not touch production during the freeze") is not a control. Separation of environments, backups and permissions are.

Before an agent can change data:

- Backups exist, are recent, and a restore has been tested.
- The agent works on a copy or a test environment first.
- Deletion and bulk changes are tier-3 actions (chapter 6), or the agent has no tool for them.

## Supply chain

Skills (chapter 4), MCP servers (chapter 5), plugins and packages are code from someone else that runs with the agent's permissions. Review them before installing, prefer official sources, pin versions, and re-review on update.

## Exercise

Draw your agent's data flows on one page: what it reads, where that comes from, what it can write or send. Mark each of the three trifecta legs. For every path where all three meet without a human approval, write down which leg you will break and how.
