---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/managed_memory/01_Requirements_How_agent_memory_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent memory - Requirements + How agent memory works

[← overview](<_index.md>) · [Get started →](<02_Get_started.md>) · section 1/3 of [Agent memory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Give agents long-term memory backed by Lakebase. Save and search entries per user, or distill them from conversation history with a memory pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- Install **Python 3.10 or above**, to use the [AgentKit SDK](https://github.com/databricks/databricks-ai-bridge/tree/main/integrations/agentbricks). AgentKit SDK is the Databricks Python client for agent APIs which the examples below use. You can also call the [REST API](#get-started) directly from any language, with no Python requirement.

![Agent memory resource hierarchy: a memory store contains many memory entries, each identified by actor_id, optional session_id, and path, and holding content and a description.](<../../_media/managed_memory_hierarchy_e36c6b_a5c443.svg>)

Agent memory has two levels:

- A **memory store** is the workspace-scoped container for an agent's memories. Creating a store provisions the backing Lakebase storage automatically. You address a store by its `display_name`.
- A **memory entry** is an individual piece of content in a store. Each entry has a free-form text `content`, a short `description` used for retrieval, and a set of fields that organize and partition it:
  - `actor_id` (required): who the memory belongs to, such as an end user or another agent.
  - `session_id` (optional): records which session the memory was captured from, for tracing and provenance. Leave it unset for memory that isn't tied to a specific session.
  - `path` (required): a filesystem-like path that organizes entries within an actor, such as `/preferences/response-style.md`.

An entry is uniquely identified by the combination of `actor_id`, `session_id`, and `path`.

Entries get into a store in two ways: your agent or application writes them directly, or a [memory pipeline](<../memory_pipelines/_index.md>) distills them from the conversations in a session store.

### Retrieval

Retrieve memory two ways:

- **List** entries for an actor, optionally filtered by `session_id` or a `path` prefix. Use this to browse or render an index of what an agent knows.
- **Search** entries for an actor with a natural-language query. Search returns the most relevant entries ranked by a full-text (BM25) relevance score.
