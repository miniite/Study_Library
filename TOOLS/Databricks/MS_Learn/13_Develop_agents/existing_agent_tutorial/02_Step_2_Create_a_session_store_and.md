---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/existing_agent_tutorial/02_Step_2_Create_a_session_store_and"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Add sessions and memory to an existing agent - Step 2: Create a session store and a memory store

[← Requirements](<01_Requirements.md>) · [Step 3: Choose actor and session IDs →](<03_Step_3_Choose_actor_and_session_ID.md>) · section 2/8 of [Tutorial: Add sessions and memory to an existing agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Add Azure Databricks agent sessions, memory, and memory pipelines to an existing OpenAI Agents SDK, LangGraph, or custom Python agent with the AgentKit SDK.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your agent uses two stores, which Azure Databricks manages for you:

- A **session store** holds conversation history. Each session in it is the transcript of one conversation, which the agent reloads to continue that conversation where it left off.
- A **memory store** holds durable facts about each user, such as preferences and past decisions. The agent searches it to recall what it learned in earlier, separate conversations.

The store is the security boundary: any principal with access to a store can read and write all of its entries. To isolate tenants from one another, create a separate pair of stores for each tenant. See [Partition and secure memory](<../managed_memory/03_Partition_and_secure_memory.md#partition-and-secure-memory>).

Create each store one time and reuse it for every conversation. Your agent refers to both stores by name.

### AgentKit SDK

```python
from databricks.sdk import WorkspaceClient
from databricks_agentkit import AgentKitClient

client = AgentKitClient(WorkspaceClient())
client.session_stores.create("support-agent-sessions", description="Support agent conversations")
client.memory_stores.create("support-agent-memory", description="Support agent long-term memory")
```

### Agent Bricks

```bash
agentbricks sessions stores create --name support-agent-sessions --description "Support agent conversations"
agentbricks memory stores create --display-name support-agent-memory --description "Support agent long-term memory"
```

### REST API

Set `DATABRICKS_HOST` to your workspace hostname, then run the following:

```bash
export DATABRICKS_TOKEN=$(databricks auth token --profile <profile> | jq -r .access_token)

curl -X POST "https://${DATABRICKS_HOST}/api/2.0/agents/session-stores?session_store_name=support-agent-sessions" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" -H "Content-Type: application/json" \
  -d '{"description": "Support agent conversations"}'

curl -X POST "https://${DATABRICKS_HOST}/api/2.0/agents/memory-stores" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" -H "Content-Type: application/json" \
  -d '{"display_name": "support-agent-memory", "description": "Support agent long-term memory"}'
```

Store names must be unique in the workspace. A memory store name must be 3 to 56 characters, start with a lowercase letter, end with a letter or number, and contain only lowercase letters, numbers, and hyphens. A session store name must be 3 to 63 characters.
