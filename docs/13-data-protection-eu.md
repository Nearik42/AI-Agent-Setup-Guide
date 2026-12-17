# 13. Data protection and the EU AI Act

This chapter gives business teams in the EU an orientation for agents that read mail, documents or customer data. It is not legal advice. Involve your data protection officer early; a short design review before the build is much cheaper than a redesign after it.

## Which law matters for which agent

For the ordinary office agent, one that drafts replies, sorts an inbox, answers questions from documents or updates CRM fields, the binding constraint is the **GDPR**, not the AI Act. The AI Act becomes central when an agent is used in areas the Act classifies as high-risk, such as recruiting or credit scoring.

## The EU AI Act after the 2026 amendments

The "Digital Omnibus on AI", Regulation (EU) 2026/1744, entered into force on 27 July 2026 and moved several deadlines. Status as of December 2026:

| Obligation | Applies from | What it means for an agent deployer |
|---|---|---|
| Prohibited practices (Art. 5) | 2 Feb 2025 | No emotion recognition at the workplace, for example. Relevant for agents that read employees' messages. |
| AI literacy (Art. 4) | 2 Feb 2025, softened in 2026 | Take measures so that staff who use AI systems understand them. No certificate required. |
| Duties of general-purpose model providers | 2 Aug 2025 | Apply to the model vendor, not to you as a user. |
| Transparency (Art. 50) | 2 Aug 2026 | People must be told when they are interacting with an AI system, for example a customer chatting with your agent. |
| High-risk systems listed in Annex III (employment, credit scoring, life and health insurance pricing, and others) | **2 Dec 2027** (originally 2 Aug 2026) | Human oversight, logging, information duties. Postponed, not removed. |
| High-risk AI in regulated products (Annex I) | **2 Aug 2028** | Mostly relevant for manufacturers. |

Two points deserve attention:

- **Repurposing can make you a provider.** If a company takes a general-purpose agent and uses it to screen job applicants or score creditworthiness, it may take on provider obligations for a high-risk system, not just user obligations.
- **Disclosure applies now.** If customers talk to your agent directly, tell them. For the request desk, where a person approves each reply, this is less pressing; once replies go out automatically, say so.

## GDPR in practice

The questions a data protection officer will ask, and what good answers look like:

**What personal data does the agent process, and for what purpose?** List the data per step: email content, customer master data, order history. Each purpose needs a legal basis. Data the agent does not need should not reach it.

**Who processes it?** The model provider processes data on your behalf, so you need a data processing agreement with them (Art. 28 GDPR). The same applies to tracing and logging services.

**Where is it processed?** Options differ by provider and route, and they change often:

- OpenAI offers European data residency for new API projects, with processing in the region.
- Anthropic's models are available in EU regions through AWS Bedrock and Google Cloud Vertex AI; check the current status for other routes on Anthropic's compliance page, which was not consistent in December 2026.
- Microsoft's Azure "Data Zone EU" deployments keep processing inside the EU Data Boundary. "Global" deployment types on any platform may process data anywhere; choose them deliberately, not by default.
- Transfers to the US rely on the EU-US Data Privacy Framework, which the EU General Court upheld in September 2025. An appeal was pending at the Court of Justice in December 2026. EU processing reduces this exposure.

**Is the data used for training?** Major providers state that business API data is not used for training by default. Confirm it for your contract, and check retention periods; some providers offer zero data retention.

**Does the agent make decisions about people?** Decisions with legal or similarly significant effects may not rest solely on automated processing (Art. 22 GDPR). Since the Court of Justice's SCHUFA ruling (2023), "a human signs off" is not enough if the human relies heavily on the agent's score. Keep agents in a supporting role for such decisions and make the human's review real.

**Is a data protection impact assessment needed?** Likely, if the agent profiles people, processes sensitive data at scale or interacts with customers in new ways. The German supervisory authorities' list of processing operations that always require one is a good starting point.

## The German regulators on retrieval systems

The German data protection conference (DSK) published guidance on retrieval-augmented generation in October 2025. It is the most concrete official text for agents that answer from company documents. Key points:

- Access control can be enforced in the search layer, but **not in the language model itself**. Filter by user permissions before data reaches the model.
- Every processing step, including turning documents into a searchable index, needs a legal basis.
- Index entries can be deleted, so normal deletion rules can be applied there. Deleting information from a model itself remains largely unsolved.
- Smaller models running on your own infrastructure avoid sending personal data to an external provider.

As of December 2026 there is no official EU or German guidance specific to agents. Apply the GDPR principles and the DSK guidance by analogy.

## Controls that satisfy most reviews

1. **Inventory.** A one-page description per agent: purpose, data, tools, provider, region, owner.
2. **Minimisation.** Send the model the fields it needs, not whole records. Mask identifiers where the task allows.
3. **Provider setup.** Data processing agreement signed, region chosen deliberately, training use excluded, retention known.
4. **Least privilege.** Read-only where possible, service accounts per agent (chapter 6).
5. **Human approval** for anything with effect on a person (chapter 6).
6. **Trace retention.** Traces contain personal data. Define how long they are kept and who can see them; there is no official retention period for agent traces, so choose one with your data protection officer and document it.
7. **Sensitive data on local models.** For the most sensitive categories, a smaller model on your own hardware is a realistic option.
8. **Employee data.** Agents that read staff mailboxes or monitor work raise additional questions under German employment law and works-council co-determination. Clarify these before the pilot, not after.
9. **AI literacy.** A short, documented introduction for everyone who works with the agent.

> **From practice.** I choose the model route per data category: for financial transactions, a local model on my own infrastructure; for other personal data, cloud models under a data processing agreement and, where needed, in EU regions; frontier models where the data allows it. Tracing runs on an EU-hosted service. I also wrote a self-assessment of one of my systems against the AI Act. The exercise was worth it in itself: it forced a clear written statement of purpose, data flows and human oversight, which also made the design review with others much shorter.

## Exercise

Write the one-page inventory for your agent (control 1). Mark every field you are unsure about. Those are your questions for the data protection officer.
