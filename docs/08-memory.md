# 8. Memory

"The agent should remember" is one of the first wishes people have, and one of the easiest to get wrong. Memory that is wrong or out of date is worse than no memory: it keeps steering the agent in the wrong direction, quietly.

## Four kinds of memory

| Kind | What it holds | Where it should live |
|---|---|---|
| **Rules** | How we work here | Instruction file (chapter 3) |
| **Procedures** | How a task is done | Skills (chapter 4) |
| **Facts about the work** | Status, decisions, what was tried | Project files: STATUS.md, DECISIONS.md, the version history |
| **Preferences and lessons** | "This customer prefers phone calls", "Do not suggest X, it was rejected" | Agent memory |
| **Company knowledge** | Products, contracts, past cases | Your systems, reached through tools or search |

Most memory problems come from putting something in the wrong row. A product price stored in agent memory goes stale the day the price changes; looked up through the CRM tool, it is always current.

## The 2026 consensus: plain files

Vendor memory for working agents converged on readable files. Claude Code's auto memory writes short Markdown notes, typed as user, feedback, project or reference, into a memory folder and loads an index at the start of each session (up to the first 200 lines). Its documentation tells the agent to skip anything that can be derived from the files, the version history or the instruction file. The Claude API offers a memory tool that works the same way: a directory of files whose storage you control.

The advantage is the same as for project files: a person can read, correct and delete what the agent remembers.

Vector databases and knowledge-graph memory services (Mem0, Zep and others) are built for a different problem: products where many users each need their own long-term memory. For a team agent, start with files and add search over your documents (retrieval) when the knowledge base outgrows what a few files can hold.

## Retrieval: when the agent needs your documents

When the agent needs to answer from a large body of documents, it searches them instead of loading them. Two methods, often combined:

- **Keyword search** finds exact terms: contract numbers, product names, legal terms.
- **Vector search** finds passages with similar meaning even when the words differ.

Two rules for business use:

- **Answers cite their sources.** Every statement the agent takes from a document links to the passage. A person can check it in seconds, and an eval can check it automatically.
- **Access control sits in the search layer, not in the model.** The German data protection authorities made this point in their October 2025 guidance on retrieval systems: you can restrict what the search returns to a user, but you cannot reliably make a model keep a secret it has already seen. Filter by the user's permissions before anything reaches the model.

## Memory hygiene

- **Review memory like a document.** Once a month, read what the agent has stored. Delete what is wrong or outdated.
- **Date every entry.** "Customer prefers phone (as of March 2026)" ages visibly.
- **Store decisions with reasons.** "Do not offer free shipping" will be applied too broadly. "No free shipping for orders under 50 EUR, decided 03/2026 because of margin" will not.
- **Memory is an attack surface.** If an agent writes memory based on content it read, a malicious email can plant an instruction that persists. OWASP lists memory and context poisoning as a top-ten risk (ASI06). Let agents write memory only from your own corrections, not from external content, or review writes before they persist.

> **From practice.** My context and approval system answers questions from my own mail and documents with citations, using a combination of full-text and vector search, and the retrieval part has its own test set of questions with known source passages. The preferences and lessons it keeps are short, dated notes I can read and edit. When a note turned out to be wrong, the fix was a one-line edit, not a debugging session.

## Exercise

Write down ten things you wish your agent remembered. Sort each into the table at the top of this chapter. For each item that ended up in "agent memory", ask whether it would still be true in six months. If not, it belongs in a system the agent looks up.
