---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/multi_agent_supervisor/02_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Supervisor Agent to create a coordinated multi-agent system (legacy) - Requirements

[← What is Supervisor Agent?](<01_What_is_Supervisor_Agent.md>) · [Code execution →](<03_Code_execution.md>) · section 2/8 of [Use Supervisor Agent to create a coordinated multi-agent system (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how to create a supervisor agent to orchestrate a multi-agent system using Supervisor Agent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/multi-agent-supervisor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- A workspace that includes the following:
  - [Serverless compute](<../../18_Compute/serverless.md>) available (enabled by default in workspaces with Unity Catalog in a [supported region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#serverless-availability)).
  - Unity Catalog enabled. See [Enable a workspace for Unity Catalog](<../../27_Unity_Catalog/enable_workspaces.md>).
  - Access to [Model Serving](<../../15_Machine_learning/model_serving/_index.md>).
  - Access to a [serverless usage policy](<../../25_Administration/budget_policies.md>) with a nonzero budget.
- A workspace in one of the [supported regions](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support).
- You must have agents or tools ready to use. You must provide at least one [subagent](#subagents).
- End users of the supervisor agent need explicit access to interact with each subagent. See [Supported subagents and tools](#subagents) for required permissions.

### Supported subagents and tools

Warning

Executing arbitrary code in an agent tool can expose sensitive or private information that the agent has access to. Customers are responsible to run only trusted code, and implement guardrails and proper permissions to prevent unintended access to data.

When creating a supervisor, you must provide subagents for it to coordinate and grant end users explicit access to each one. The following table lists supported subagent types, how to create each, and the required end user permissions. The supervisor has built-in access controls, so that its end users only access the subagents and data they have access to. Without explicit access, the supervisor cannot return helpful responses from a subagent.

| Subagent type | How to create | Required end user permissions |
| --- | --- | --- |
| Genie Agent | [Create and manage a Genie Agent](<../../11_Genie/set_up/_index.md>) | Access to the Genie Agent and its underlying Unity Catalog objects. See [Share a Genie Agent](<../../11_Genie/set_up/_index.md>). |
| Published dashboard | [Create a dashboard](<../../16_Business_intelligence/create_dashboard/_index.md>), then [Publish a dashboard](<../../16_Business_intelligence/share/_index.md>) | `CAN VIEW` on the published dashboard. See [Manage dashboard permissions](<../../16_Business_intelligence/share/_index.md>). |
| Knowledge Assistant agent endpoint | [Use Knowledge Assistant to create a high-quality chatbot over your documents](<../knowledge_assistant/_index.md>) | `CAN QUERY` on the agent endpoint. See [Manage permissions](<../knowledge_assistant/07_Manage_permissions.md#manage-permissions>). |
| Model serving endpoint | [Create custom model serving endpoints](<../../15_Machine_learning/create_manage_serving_endpoints/_index.md>) | `CAN QUERY` on the serving endpoint. See [Manage permissions on a model serving endpoint](<../../15_Machine_learning/manage_serving_endpoints/_index.md>). |
| Unity Catalog function | [Create agent tools using Unity Catalog functions](<../create_custom_tool/_index.md>) | `EXECUTE` on the Unity Catalog function. See [EXECUTE](<../../27_Unity_Catalog/privileges_reference/_index.md>). |
| Unity Catalog table | [Azure Databricks tables](<../../21_Tables/tables.md>) | `SELECT` on the table, plus `USE CATALOG` and `USE SCHEMA` on its parent catalog and schema. See [Unity Catalog privileges reference](<../../27_Unity_Catalog/privileges_reference/_index.md>). |
| Unity Catalog volume | [What are Unity Catalog volumes?](<../../06_Data_guides/volumes/_index.md>) | `READ VOLUME` on the volume, plus `USE CATALOG` and `USE SCHEMA` on its parent catalog and schema. See [Unity Catalog privileges reference](<../../27_Unity_Catalog/privileges_reference/_index.md>). |
| AI Search index | [Create AI Search endpoints and indexes](<../create_ai_search/_index.md>) | `USE CATALOG` on the parent catalog, `USE SCHEMA` on the parent schema, and `SELECT` on the AI Search index. See [Unity Catalog privileges reference](<../../27_Unity_Catalog/privileges_reference/_index.md>). |
| Supervisor Agent | [Use Supervisor Agent to create a coordinated multi-agent system (legacy)](<_index.md>) | `CAN QUERY` on the Supervisor Agent. See  [Step 4: Manage permissions](#permissions). |
| Unity Catalog MCP Service | [External MCP servers](<../../12_Unity_Gateway/register_mcp_service.md>), or [install one from Azure Databricks Marketplace](<../../10_Data_sharing/get_started_consumer/_index.md>). | `EXECUTE` on the registered MCP Service, plus `USE CATALOG` and `USE SCHEMA` on its parent catalog and schema. See [Share an MCP](<../../12_Unity_Gateway/govern_mcp_service/_index.md>). |
| Custom MCP server | [Custom MCP servers](<../../12_Unity_Gateway/custom_mcp.md>) | `CAN_USE` on the Databricks app. See [Authentication for agents](<../agent_authentication/_index.md>). |
| Custom agent | [Run agents on Databricks Apps using the legacy agent server](<../author_agent/_index.md>) | `CAN_USE` on the Databricks app. See [Authentication for agents](<../agent_authentication/_index.md>). |

For new external MCP tools, use an MCP Service. Existing legacy connection-based MCP tools require `USE CONNECTION` on the connection.
