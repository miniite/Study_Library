---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/multi_agent_supervisor/08_Manage_supervisor_agents_using_the"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Supervisor Agent to create a coordinated multi-agent system (legacy) - Manage supervisor agents using the Databricks SDK

[← Step 4: Manage permissions](<07_Step_4_Manage_permissions.md>) · [overview ↑](<_index.md>) · section 8/8 of [Use Supervisor Agent to create a coordinated multi-agent system (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn how to create a supervisor agent to orchestrate a multi-agent system using Supervisor Agent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Account admins can control access to this feature from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

You can use the [Databricks SDK for Python](https://databricks-sdk-py.readthedocs.io/en/latest/) to programmatically create and manage supervisor agents and their tools. For the full list of available operations, see the [Supervisor Agents SDK reference](https://databricks-sdk-py.readthedocs.io/en/latest/workspace/supervisoragents/supervisor_agents.html).

### Create a supervisor agent

The following example creates a new supervisor agent with a display name, description, and instructions.

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.supervisoragents import SupervisorAgent

w = WorkspaceClient()

supervisor_agent = SupervisorAgent(
    display_name="<display-name>",
    description="<description>",
    instructions="<instructions>",
)
created = w.supervisor_agents.create_supervisor_agent(supervisor_agent=supervisor_agent)
print(created)
```

Replace `<display-name>`, `<description>`, and `<instructions>` with the values for your supervisor agent.

### Manage tools (subagents)

You can add, update, and remove tools (subagents) on an existing supervisor agent using the SDK. Tools represent subagents such as knowledge assistants, Genie Agents, Unity Catalog functions, and other agent endpoints.

#### Add a tool (subagent)

The following example adds a knowledge assistant as a tool on an existing supervisor agent.

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.supervisoragents import Tool, KnowledgeAssistant

w = WorkspaceClient()

tool = Tool(
    tool_type="knowledge_assistant",
    description="<tool-description>",
    knowledge_assistant=KnowledgeAssistant(
        knowledge_assistant_id="<knowledge-assistant-id>",
    ),
)

created_tool = w.supervisor_agents.create_tool(
    parent="supervisor-agents/<supervisor-agent-id>",
    tool=tool,
    tool_id="<tool-id>",
)
print(created_tool)
```

Replace `<supervisor-agent-id>` with the ID of your supervisor agent, `<knowledge-assistant-id>` with the ID of the knowledge assistant to add as a tool, and `<tool-id>` with a unique identifier for the tool.

#### Update a tool (subagent)

The following example updates the description of an existing tool.

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.supervisoragents import Tool
from databricks.sdk.common.types.fieldmask import FieldMask

w = WorkspaceClient()

updated_tool = w.supervisor_agents.update_tool(
    name="supervisor-agents/<supervisor-agent-id>/tools/<tool-id>",
    tool=Tool(
        tool_type="knowledge_assistant",
        description="<new-description>",
    ),
    update_mask=FieldMask(["description"]),
)
print(updated_tool)
```

Allowed fields in `update_mask`: `description`.

#### Remove a tool (subagent)

The following example deletes a tool from a supervisor agent.

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

w.supervisor_agents.delete_tool(
    name="supervisor-agents/<supervisor-agent-id>/tools/<tool-id>",
)
```

## Limitations

- You cannot use more than 50 agents in a single supervisor system.
- AI Search index subagents support only Delta Sync indexes. See [Create AI Search endpoints and indexes](<../create_ai_search/_index.md>).

- Native web search is not supported. However, you can install a web search MCP server, such as [You.com](https://marketplace.databricks.com/details/32d5b7b6-0fab-4bba-9c57-5de23dd58996/Youcom_Youcom-MCP-The-1-AI-Web-Search-API) from Azure Databricks Marketplace, and add the resulting MCP Service as a tool.

## Next steps

[Supervisor Agent long-running tasks](<../multi_agent_supervisor_long_running_tasks.md>)
