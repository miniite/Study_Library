---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/existing_agent_tutorial/07_Step_7_Grant_your_deployed_agent_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Add sessions and memory to an existing agent - Step 7: Grant your deployed agent access

[← Step 6: Create a memory pipeline](<06_Step_6_Create_a_memory_pipeline.md>) · [Step 8: Test the agent end to end →](<08_Step_8_Test_the_agent_end_to_end.md>) · section 7/8 of [Tutorial: Add sessions and memory to an existing agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Add Azure Databricks agent sessions, memory, and memory pipelines to an existing OpenAI Agents SDK, LangGraph, or custom Python agent with the AgentKit SDK.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you run the agent locally, it uses your own credentials. A deployed agent usually runs as a service principal, which needs access to every store that it reads or writes. Grant access with the AgentKit SDK, passing the service principal's application (client) ID:

```python
from databricks.sdk import WorkspaceClient
from databricks_agentkit import AgentKitClient

w = WorkspaceClient()
client = AgentKitClient(w)

# For an agent deployed as a Databricks app, look up the app's service principal.
sp_client_id = w.apps.get("support-agent").service_principal_client_id

client.session_stores.get("support-agent-sessions").grant_permission(sp_client_id)
client.memory_stores.get("support-agent-memory").grant_permission(sp_client_id)
```

`grant_permission` grants write access by default. To grant read-only access, pass `permission="READ"`. If you created a transcript store for a LangGraph agent, grant access to it too. The memory pipeline doesn't need a grant for your agent's service principal, because pipeline runs use the identity that created the pipeline.
