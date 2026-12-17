# Glossary

**Agent.** A model running in a loop with tools: it decides the next step, acts, looks at the result and decides again until it reaches a goal or a limit.

**AGENTS.md.** An open-standard instruction file that most agent tools read at session start. Governed by the Agentic AI Foundation.

**Agent Skill.** A folder with a `SKILL.md` file that teaches an agent one task, plus scripts and reference material. Only the description is loaded until the skill is needed. Open standard since October 2026.

**Agentic AI Foundation (AAIF).** A Linux Foundation fund, founded December 2025, that governs MCP, AGENTS.md, Agent Skills and other open agent standards.

**Approval step.** A point where an agent stops and a person decides whether a specific action happens.

**Auto mode.** A Claude Code permission mode in which a classifier checks each action and blocks risky ones instead of asking the user.

**Batch processing.** Sending many requests to a model provider for processing within hours instead of seconds, at a discount (typically 50%).

**CLAUDE.md.** The instruction file Claude Code reads at session start.

**Compaction.** Summarising a long conversation so it fits the context window. Loses detail.

**Context.** Everything the model sees when it decides the next step: instructions, tool descriptions, conversation and tool results.

**Context window.** The maximum amount of context a model can process at once, measured in tokens.

**Eval.** A test for an agent: inputs with known good results, a scoring method and a record of scores over time.

**Guardrail.** Any check that limits what an agent can do or output. Strong guardrails are enforced outside the model.

**Harness.** The software around a model that runs the agent loop, provides tools and enforces permissions. Claude Code and Codex are harnesses.

**Headless.** Running an agent without its interactive interface, started by a script or scheduler.

**Hook.** A script the harness runs before or after an agent action. Can block actions regardless of what the model decided.

**Human in the loop (HITL).** A design in which a person reviews or approves some of the agent's actions.

**Lethal trifecta.** The combination of private data, untrusted content and external communication that makes an agent vulnerable to data theft through prompt injection.

**LLM as a judge.** Using a model to grade another model's output. Needs calibration against human judgement.

**MCP (Model Context Protocol).** The open standard for connecting agents to tools and data. Current specification: 2026-07-28.

**MCP server.** A program that exposes tools and data to agents over MCP.

**Model routing.** Choosing a different model for different steps, usually by cost and difficulty.

**Orchestrator.** In a multi-agent setup, the agent that splits work and hands sub-tasks to other agents.

**pass@k / pass^k.** Probability that at least one of k attempts succeeds / that all k attempts succeed. The second matters for processes that must work every time.

**Permission mode.** A harness setting that decides which agent actions run without asking.

**Prompt caching.** Provider-side storage of the unchanging start of a request, billed at a fraction of the normal input price on reuse.

**Prompt injection.** Instructions hidden in content the agent reads (email, web page, document, tool result) that the model may follow.

**Regression eval.** An eval set that must keep passing after every change.

**Retrieval (RAG).** Searching a document collection and giving the relevant passages to the model, instead of loading everything.

**Sandbox.** An isolation layer that limits which files and network addresses an agent's commands can reach.

**Service account.** A dedicated account for an agent in a company system, with its own limited permissions.

**Subagent.** An agent started by another agent for a sub-task, with its own context.

**Token.** The unit models read and write, about three quarters of an English word. Prices are quoted per million tokens.

**Tool.** A function an agent can call: read a file, search, query a system, create a draft.

**Trace.** The complete record of one agent run: inputs, model calls, tool calls, outputs, cost and duration.

**Workflow.** A process with fixed steps defined in advance, possibly with model calls in some steps. Not an agent.
