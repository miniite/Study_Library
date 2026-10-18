---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/managed_memory/03_Partition_and_secure_memory"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent memory - Partition and secure memory

[← Get started](<02_Get_started.md>) · [overview ↑](<_index.md>) · section 3/3 of [Agent memory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Give agents long-term memory backed by Lakebase. Save and search entries per user, or distill them from conversation history with a memory pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Within a store, `actor_id` is how you separate whose memories are whose. Every list and search is scoped to a single `actor_id`, so pick the strategy that matches what your agent needs to remember:

- **Private memory for each user:** Set `actor_id` to the verified end-user identity. Each user gets their own partition, and the agent only recalls that user's entries.
  - *Example:* A support agent remembers one user's communication preferences and past tickets.
- **Shared memory for a group:** Set `actor_id` to a fixed key you choose, such as a team, project, or organization ID. Everyone reads and writes the same memories.
  - *Example:* A team agent remembers a shared glossary of company terms and internal conventions.
- **Memory split by something else:** Build `actor_id` from your own values, such as a tenant ID or a `user:project` composite.
  - *Example:* A multi-tenant app sets `actor_id` to `{tenant}:{user}` so each customer's users stay isolated from one another.

Set `actor_id` in your application code from trusted caller context: the verified end-user identity for per-user memory, or a trusted team or project key for shared memory. Never let the model choose it. If your strategy depends on an end-user identity, reject requests that don't carry one rather than falling back to a shared `actor_id`.

Warning

`actor_id` separates memories, but it is not an access control. Memory stores are workspace-scoped, so any principal that can reach a store can read and write every entry across all actors. The store, not the actor, is the security boundary. For strict isolation between tenants or users, create a separate memory store per boundary.

To let another principal, such as your agent's service principal, use a store, grant it access with the store's grant-permission operation (`memory_store.grant_permission(principal_id)` in the AgentKit SDK).

## Limitations

- Agent memory provides long-term memory only. For short-term conversation history, see [agent sessions](<../managed_sessions/_index.md>).
- Search is a relevance-ranked, full-text (BM25) operation that returns a top-N result set of up to 100 entries. It does not support pagination or vector similarity search.
- Access control is enforced at the store level. Per-entry and per-actor access control are not available.
- The store `display_name` is immutable after creation. Only `description` can be updated.

## Next steps

- [Agent sessions](<../managed_sessions/_index.md>)
- [Agent memory pipelines](<../memory_pipelines/_index.md>)
- [Agent API reference](https://docs.databricks.com/api/workspace/)
