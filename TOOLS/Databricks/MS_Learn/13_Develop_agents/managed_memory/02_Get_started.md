---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/managed_memory/02_Get_started"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent memory - Get started

[← Requirements + How agent memory works](<01_Requirements_How_agent_memory_work.md>) · [Partition and secure memory →](<03_Partition_and_secure_memory.md>) · section 2/3 of [Agent memory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Give agents long-term memory backed by Lakebase. Save and search entries per user, or distill them from conversation history with a memory pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These examples set up agent memory for a support agent: they create a memory store, save a user's preference, and recall it in a later conversation. Choose the client that fits your project. A memory store's `display_name` must be 3 to 56 characters, start with a lowercase letter, end with a letter or number, and contain only lowercase letters, numbers, and hyphens.

### AgentKit SDK

The [AgentKit SDK](https://github.com/databricks/databricks-ai-bridge/tree/main/integrations/agentbricks) is the Databricks Python client for agent APIs, distributed in the `databricks-agentbricks` package. It authenticates with the Databricks SDK's [`WorkspaceClient`](<../../23_Developers/sdk_python/_index.md>).

1. Install the AgentKit SDK:

   ```bash
   pip install databricks-agentbricks
   ```
2. Create a memory store for your agent. `AgentKitClient` authenticates with your `WorkspaceClient` credentials:

   ```python
   from databricks.sdk import WorkspaceClient
   from databricks_agentkit import AgentKitClient

   client = AgentKitClient(WorkspaceClient())
   memory_store = client.memory_stores.create("support-agent-memory")
   ```
3. Save a memory after the agent learns something durable about a user. `actor_id` is whose memory this is, `path` organizes it within that actor, and `description` improves retrieval:

   ```python
   memory_store.add(
       actor_id="user-123",
       path="/preferences/communication.md",
       content="Prefers email over phone. Timezone: PST. Enterprise subscription.",
       description="User 123 communication preferences",
   )
   ```
4. Recall the user's memories in a later conversation with a natural-language search:

   ```python
   results = memory_store.search(actor_id="user-123", query="communication preferences", limit=10)
   ```

### REST API

The clients call the REST API under `/api/2.0/agents/memory-stores`. Call it directly for languages other than Python.

1. Generate an OAuth token with the Databricks CLI:

   ```bash
   databricks auth login --host ${DATABRICKS_HOST}
   export DATABRICKS_TOKEN=$(databricks auth token | jq -r .access_token)
   ```
2. Create a memory store for your agent:

   ```bash
   curl -X POST "https://${DATABRICKS_HOST}/api/2.0/agents/memory-stores" \
     -H "Authorization: Bearer ${DATABRICKS_TOKEN}" -H "Content-Type: application/json" \
     -d '{"display_name": "support-agent-memory", "description": "Support agent memory"}'
   ```
3. Save a memory entry for a user. `actor_id` is whose memory this is, `path` organizes it, and `description` improves retrieval:

   ```bash
   curl -X POST "https://${DATABRICKS_HOST}/api/2.0/agents/memory-stores/support-agent-memory/entries" \
     -H "Authorization: Bearer ${DATABRICKS_TOKEN}" -H "Content-Type: application/json" \
     -d '{"actor_id": "user-123", "path": "/preferences/communication.md", "content": "Prefers email over phone.", "description": "Communication preferences"}'
   ```
4. Recall the user's memories with a natural-language search:

   ```bash
   curl -X POST "https://${DATABRICKS_HOST}/api/2.0/agents/memory-stores/support-agent-memory/entries:search" \
     -H "Authorization: Bearer ${DATABRICKS_TOKEN}" -H "Content-Type: application/json" \
     -d '{"actor_id": "user-123", "query": "communication preferences"}'
   ```

### Give your agent memory tools

To let an agent decide when to save and recall memory, wrap the client operations as tools and instruct the agent on when to use them in its system prompt. Set the `actor_id` in trusted application code from the verified end-user identity. Never let the model choose whose memory to read or write.

The following example wraps the AgentKit SDK `memory_store` from [Get started](#get-started) as tools for the OpenAI Agents SDK.

```python
from agents import Agent, function_tool

def make_memory_tools(memory_store, actor_id: str):
    @function_tool
    def search_memory(query: str) -> str:
        """Search long-term memory for relevant facts about the user."""
        results = memory_store.search(actor_id=actor_id, query=query, limit=10)
        return "\n\n".join(f"{r.memory.path}: {r.memory.content}" for r in results) or "No memory found."

    @function_tool
    def save_memory(path: str, content: str, description: str = "") -> str:
        """Save a durable, long-term memory about the user."""
        memory_store.add(actor_id=actor_id, path=path, content=content, description=description)
        return f"Saved memory at {path}"

    return [search_memory, save_memory]

agent = Agent(
    name="Support agent",
    instructions="Save durable user preferences and recall them when relevant.",
    tools=make_memory_tools(memory_store, actor_id="user-123"),
)
```

The same pattern works with the Claude Agent SDK and other frameworks: wrap the store's search and add operations as the framework's tool type.

If you also run a [memory pipeline](<../memory_pipelines/_index.md>) on the same memory store, the pipeline can rewrite, merge, split, or delete the entries your agent saves for any actor it processes.
