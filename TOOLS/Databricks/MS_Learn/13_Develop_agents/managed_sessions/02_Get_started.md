---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/managed_sessions/02_Get_started"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-sessions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent sessions - Get started

[← Requirements + How agent sessions work](<01_Requirements_How_agent_sessions_wo.md>) · [Scope and access →](<03_Scope_and_access.md>) · section 2/3 of [Agent sessions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Agent sessions store an agent's conversation history in Lakebase, so agents built with any framework can read from and append to it across turns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-sessions](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-sessions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These examples set up agent sessions for a support agent: they create a session store, start a session for one conversation, append the conversation's turns, and read the history back on a later request. Choose the client that fits your project.

### AgentKit SDK

The [AgentKit SDK](https://github.com/databricks/databricks-ai-bridge/tree/main/integrations/agentbricks) is the Databricks Python client for agent APIs, distributed in the `databricks-agentbricks` package. It authenticates with the Databricks SDK's [`WorkspaceClient`](<../../23_Developers/sdk_python/_index.md>).

1. Install the AgentKit SDK:

   ```bash
   pip install databricks-agentbricks
   ```
2. Create a session store, then start a session for one conversation. `actor_id` is who the conversation belongs to; the optional `session_id` uniquely identifies this conversation:

   ```python
   from databricks.sdk import WorkspaceClient
   from databricks_agentkit import AgentKitClient

   client = AgentKitClient(WorkspaceClient())
   session_store = client.session_stores.create("support-agent-sessions")
   session = session_store.add(actor_id="customer-123", session_id="case-456")
   ```
3. Append the conversation's turns as the agent runs. Each item is any JSON-compatible value:

   ```python
   session.append_items(
       [
           {"type": "message", "role": "user", "content": "I need help with my cluster."},
           {"type": "message", "role": "assistant", "content": "Let's take a look."},
       ]
   )
   ```
4. On a follow-up request, reload the session and read its full history to rebuild context:

   ```python
   session = session_store.get("case-456")
   # Request chronological order; list_items defaults to newest-first and auto-pages.
   history = [item.data for item in session.list_items(order_by="create_time asc")]
   ```

### REST API

The clients call the REST API under `/api/2.0/agents/session-stores`. Call it directly for languages other than Python.

1. Generate an OAuth token with the Databricks CLI:

   ```bash
   databricks auth login --host ${DATABRICKS_HOST}
   export DATABRICKS_TOKEN=$(databricks auth token | jq -r .access_token)
   ```
2. Create a session store for your agent:

   ```bash
   curl -X POST "https://${DATABRICKS_HOST}/api/2.0/agents/session-stores?session_store_name=support-agent-sessions" \
     -H "Authorization: Bearer ${DATABRICKS_TOKEN}" -H "Content-Type: application/json" \
     -d '{"description": "Support agent conversation history"}'
   ```
3. Start a session for one conversation. `actor_id` is who it belongs to; `session_id` uniquely identifies this conversation:

   ```bash
   curl -X POST "https://${DATABRICKS_HOST}/api/2.0/agents/session-stores/support-agent-sessions/sessions?session_id=case-456" \
     -H "Authorization: Bearer ${DATABRICKS_TOKEN}" -H "Content-Type: application/json" \
     -d '{"actor_id": "customer-123"}'
   ```
4. Append a conversation turn as the agent runs:

   ```bash
   curl -X POST "https://${DATABRICKS_HOST}/api/2.0/agents/session-stores/support-agent-sessions/sessions/case-456/items:append" \
     -H "Authorization: Bearer ${DATABRICKS_TOKEN}" -H "Content-Type: application/json" \
     -d '{"items": [{"data": {"type": "message", "role": "user", "content": "I need help with my cluster."}}]}'
   ```
5. Read the history back in chronological order to rebuild context:

   ```bash
   curl -G "https://${DATABRICKS_HOST}/api/2.0/agents/session-stores/support-agent-sessions/sessions/case-456/items" \
     -H "Authorization: Bearer ${DATABRICKS_TOKEN}" --data-urlencode "order_by=create_time asc"
   ```

The clients also support removing the most recent item, clearing a session's items, and forking a conversation into an independent copy (optionally up to a specific item). Deleting a session that has child sessions requires a force option to cascade the deletion to them (for example, `session.delete(force=True)`).

## Back an agent framework's session with agent sessions

Agent frameworks such as the OpenAI Agents SDK and the Claude Agent SDK read conversation history at the start of a run and append new items at the end. The session store maps directly onto that pattern:

| Framework operation | Session store call |
| --- | --- |
| Read history | `list_items` in chronological order (`order_by="create_time asc"`) |
| Add turn items | `append` the new items |
| Undo last item | `pop` the most recent item |
| Clear the thread | `clear` the session's items |
