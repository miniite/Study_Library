---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/managed_sessions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-sessions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent sessions

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-sessions)

<!-- explainer:start -->
> **From Microsoft Learn** - Agent sessions store an agent's conversation history in Lakebase, so agents built with any framework can read from and append to it across turns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-sessions](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-sessions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Agent sessions give your agents a durable, framework-agnostic store for session state: the state an agent or framework keeps for one interaction. Most commonly this is the conversation history, the ordered transcript of messages, tool calls, and results that an agent reads at the start of a turn and appends to as it runs. It can also be any other state a framework persists for the interaction, such as a LangGraph graph. Azure Databricks stores it in [Lakebase](<../../08_Lakebase_Postgres/projects.md>) and manages the storage for you, so you don't build or operate the database.

Note

During the preview, you are billed for the underlying Lakebase instance that stores your sessions. No additional charges apply for agent sessions themselves. Pricing is subject to change as the preview progresses.

Use agent sessions when you want to:

- Persist an agent's conversation history so it survives restarts and can be resumed later.
- Reconstruct full context (including tool calls and reasoning) on a follow-up message.
- List, resume, and branch past conversations from your own UI.

Agent sessions hold the state of a single interaction (short-term, in-session state). For long-term memory that persists *across* conversations, use [agent memory](<../managed_memory/_index.md>).

## Sections (read in order)

1. [Requirements + How agent sessions work](<01_Requirements_How_agent_sessions_wo.md>)
2. [Get started](<02_Get_started.md>)
3. [Scope and access](<03_Scope_and_access.md>)
