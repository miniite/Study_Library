---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/managed_sessions/01_Requirements_How_agent_sessions_wo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-sessions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent sessions - Requirements + How agent sessions work

[← overview](<_index.md>) · [Get started →](<02_Get_started.md>) · section 1/3 of [Agent sessions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Agent sessions store an agent's conversation history in Lakebase, so agents built with any framework can read from and append to it across turns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-sessions](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-sessions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- Install **Python 3.10 or above**, to use the [AgentKit SDK](https://github.com/databricks/databricks-ai-bridge/tree/main/integrations/agentbricks). AgentKit SDK is the Databricks Python client for agent APIs which the examples below use. You can also call the [REST API](#get-started) directly from any language, with no Python requirement.

![Agent sessions resource hierarchy: a session store contains many sessions, and each session contains many ordered session items.](<../../_media/managed_sessions_hierarchy_06b707_7d2294.svg>)

Agent sessions have three levels:

- A **session store** is the workspace-scoped container for an agent's sessions. Creating a store provisions the backing Lakebase storage automatically. You choose a workspace-unique `session_store_name`.
- A **session** is one durable interaction (typically a conversation thread) within a store. A session is identified by:
  - `actor_id` (required): who the session belongs to, such as an end user or another agent. It groups all of one subject's sessions so you can list and filter them together. When you build a per-user app, set `actor_id` to the user's ID (for example, the verified end-user identity from your app's authentication) so each user's sessions stay grouped. Set it from trusted application context, never a model- or user-supplied value.
  - `session_id` (optional): a caller-chosen ID for the interaction. The service generates one when you omit it.
  - `parent_session_id` (optional): links a session to the one it was forked from, to represent branched conversations.
- A **session item** is one entry in a session's ordered history. Each item holds an opaque, JSON-compatible `data` value, such as a message, tool call, tool result, or reasoning block. Azure Databricks assigns each item an `item_id` and a `create_time` and does not inspect or validate its contents. Items are immutable after they are appended.

The service maintains a deterministic order for a session's items and authorizes every operation against the session store.
