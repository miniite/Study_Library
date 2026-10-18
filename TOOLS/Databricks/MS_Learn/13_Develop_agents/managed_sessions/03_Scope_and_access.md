---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/managed_sessions/03_Scope_and_access"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-sessions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent sessions - Scope and access

[← Get started](<02_Get_started.md>) · [overview ↑](<_index.md>) · section 3/3 of [Agent sessions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Agent sessions store an agent's conversation history in Lakebase, so agents built with any framework can read from and append to it across turns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-sessions](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-sessions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Agent sessions store a session's items as opaque, JSON-compatible values: the service persists and returns whatever your agent or framework appends, without interpreting it. It doesn't add execution-control resources such as runs, checkpoints, or approvals as first-class concepts, though a framework that serializes such state can persist it as items.

Session stores are workspace-scoped, and access is authorized at the store level. The `actor_id` and `metadata` fields support grouping and filtering only; they do not grant or restrict access. Set the `actor_id` from trusted application context rather than a model- or user-supplied value.

To let another principal, such as your agent's service principal, use a store, grant it access with the store's grant-permission operation (`session_store.grant_permission(principal_id)` in the AgentKit SDK).

Agent sessions and [agent memory](<../managed_memory/_index.md>) are independent. Deleting a session or session store does not delete memory retained in a memory store. To build long-term memory from the sessions in a store, create a [memory pipeline](<../memory_pipelines/_index.md>).

## Next steps

- [Agent memory](<../managed_memory/_index.md>)
- [Agent memory pipelines](<../memory_pipelines/_index.md>)
- [Agent API reference](https://docs.databricks.com/api/workspace/)
