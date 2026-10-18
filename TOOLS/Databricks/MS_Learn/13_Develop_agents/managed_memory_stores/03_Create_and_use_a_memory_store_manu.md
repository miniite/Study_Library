---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/managed_memory_stores/03_Create_and_use_a_memory_store_manu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory-stores"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managed agent memory (legacy) - Create and use a memory store manually

[← Get started with managed memory skills](<02_Get_started_with_managed_memory_sk.md>) · [Add memory to an agent with conversations →](<04_Add_memory_to_an_agent_with_conver.md>) · section 3/4 of [Managed agent memory (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Use managed memory stores and memory entries to give your agents persistent, governed long-term memory backed by Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory-stores](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory-stores); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section shows how to create and use a memory store without the [`managed-memory`](https://github.com/databricks/app-templates/tree/main/.claude/skills/managed-memory) Claude Code skill.

The following example sets up managed memory for a customer support agent that stores a user's preferences and retrieves them in a later conversation.

1. Generate an OAuth token using the Databricks CLI to call the APIs:

   ```bash
   databricks auth login --host ${DATABRICKS_HOST}
   databricks auth token
   ```
2. Create a memory store to hold your agent's memories:

   ```bash
   curl -X POST "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/memory-stores" \
     -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
     -H "Content-Type: application/json" \
     -d '{
       "name": "support_agent_memory",
       "catalog_name": "main",
       "schema_name": "default",
       "description": "Long-term memory for the customer support agent"
     }'
   ```
3. Write a memory entry after the agent learns something about a user. The `scope` partitions the entry to a single user. Use the `contents` field for the full memory text and the `description` as a short summary that improves retrieval:

   ```bash
   curl -X POST \
     "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/memory-stores/main.default.support_agent_memory/entries?scope=user-123" \
     -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
     -H "Content-Type: application/json" \
     -d '{
       "path": "/memories/preferences.md",
       "contents": "Prefers email communication. Timezone: PST. Has an Enterprise subscription.",
       "description": "User 123 communication preferences and account details"
     }'
   ```
4. Search memory entries for that user in a later conversation to retrieve what the agent learned:

   ```bash
   curl -X POST \
     "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/memory-stores/main.default.support_agent_memory/entries:search" \
     -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
     -H "Content-Type: application/json" \
     -d '{
       "scope": "user-123",
       "query": "communication preferences"
     }'
   ```

For the full REST API, including endpoints, request fields, and response fields, see [Memory API reference](<../memory_store_api/_index.md>).
