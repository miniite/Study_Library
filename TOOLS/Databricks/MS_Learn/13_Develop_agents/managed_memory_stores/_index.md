---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/managed_memory_stores"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory-stores"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managed agent memory (legacy)

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory-stores)

<!-- explainer:start -->
> **From Microsoft Learn** - Use managed memory stores and memory entries to give your agents persistent, governed long-term memory backed by Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory-stores](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory-stores); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Warning

This is an earlier version of the managed agent memory store and is deprecated. For new agents, use [agent memory](<../managed_memory/_index.md>) instead.

Managed agent memory gives your agents long-term memory across conversations. Azure Databricks runs the infrastructure and isolates each scope's memories, so you don't have to manage storage or partitioning yourself.

With managed memory, your agents can:

- Remember user preferences, past decisions, and accumulated context across conversations.
- Secure that knowledge with Unity Catalog governance.
- Share memory across agents and projects.
- Improve their accuracy and efficiency over time.

## Sections (read in order)

1. [Requirements + How managed memory works](<01_Requirements_How_managed_memory_wo.md>)
2. [Get started with managed memory skills](<02_Get_started_with_managed_memory_sk.md>)
3. [Create and use a memory store manually](<03_Create_and_use_a_memory_store_manu.md>)
4. [Add memory to an agent with conversations](<04_Add_memory_to_an_agent_with_conver.md>)
