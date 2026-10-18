---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/memory_store_api"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-store-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Memory API reference (legacy)

**Learn page, split into 3 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-store-api)

<!-- explainer:start -->
> **From Microsoft Learn** - REST API reference for managed agent memory stores and memory entries on Databricks, including endpoints, request fields, and response fields.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-store-api](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-store-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Warning

This page is the REST API reference for the legacy [managed agent memory](<../managed_memory_stores/_index.md>), which will be turned down soon. Don't build new agents on it. For new agents, use [agent memory](<../managed_memory/_index.md>).

This page covers the endpoints, request fields, and response fields for the legacy managed memory:

- A **memory store** is a Unity Catalog securable that acts as a container for memory entries. Use the [Memory store APIs](#memory-store-apis) to create and manage stores.
- A **memory entry** is an individual piece of content stored inside a memory store. Use the [Memory entry APIs](#memory-entry-apis) to read and write entries.
- A **conversation** is OpenAI-compatible conversation state — messages and tool calls — backed by a memory store and pinned to a scope. Use the [Conversation APIs](#conversation-apis) to create and manage conversations and their items.

## Sections (read in order)

1. [Prerequisites + Memory store APIs](<01_Prerequisites_Memory_store_APIs.md>)
2. [Memory entry APIs](<02_Memory_entry_APIs.md>)
3. [Conversation APIs](<03_Conversation_APIs.md>)
