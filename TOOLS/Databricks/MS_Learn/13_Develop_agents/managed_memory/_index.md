---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/managed_memory"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent memory

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory)

<!-- explainer:start -->
> **From Microsoft Learn** - Give agents long-term memory backed by Lakebase. Save and search entries per user, or distill them from conversation history with a memory pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Agent memory gives your agents long-term memory that persists across conversations. Azure Databricks stores the memory in [Lakebase](<../../08_Lakebase_Postgres/projects.md>) and manages the storage, indexing, and semantic search for you, so your agents can remember user preferences, past decisions, and accumulated context without you operating a database.

Note

During the preview, you are billed for the underlying Lakebase instance that stores your memory entries. No additional charges apply for agent memory itself. Pricing is subject to change as the preview progresses.

Use agent memory when you want your agents to:

- Remember user preferences, facts, and decisions across separate conversations.
- Personalize responses based on what an agent learned in earlier sessions.
- Share accumulated knowledge across agents and projects.
- Improve in accuracy and efficiency over time.

Agent memory works with agents built on any framework. For short-term conversation history within a single interaction, use [agent sessions](<../managed_sessions/_index.md>).

## Sections (read in order)

1. [Requirements + How agent memory works](<01_Requirements_How_agent_memory_work.md>)
2. [Get started](<02_Get_started.md>)
3. [Partition and secure memory](<03_Partition_and_secure_memory.md>)
