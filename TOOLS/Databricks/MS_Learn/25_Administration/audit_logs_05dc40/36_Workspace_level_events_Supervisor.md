---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/36_Workspace_level_events_Supervisor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Supervisor Agent events

[← Workspace-level events - Knowledge Assistant events](<35_Workspace_level_events_Knowledge_A.md>) · [Workspace-level events - MLflow experiment events →](<37_Workspace_level_events_MLflow_expe.md>) · section 36/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 36/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to managing [Supervisor Agents](<../../13_Develop_agents/multi_agent_supervisor/_index.md>), their tools, and example questions, using the SDK or the Agent Bricks UI.

#### Supervisor Agent management events

The following events are related to creating, retrieving, updating, listing, and deleting Supervisor Agents.

These events are logged under the `service_name` of `supervisorAgent`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `create` | A user creates a Supervisor Agent. | - `supervisor_agent.creator` - `supervisor_agent.endpoint_name` - `supervisor_agent.experiment_id` - `supervisor_agent.name` - `supervisor_agent.supervisor_agent_id` |
| `get` | A user retrieves a Supervisor Agent. | - `name` |
| `update` | A user updates a Supervisor Agent. | - `supervisor_agent.creator` - `supervisor_agent.endpoint_name` - `supervisor_agent.experiment_id` - `supervisor_agent.name` - `supervisor_agent.supervisor_agent_id` |
| `delete` | A user deletes a Supervisor Agent. | - `name` |
| `list` | A user lists Supervisor Agents. | none |

#### Tool events

The following events are related to tools attached to a Supervisor Agent.

These events are logged under the `service_name` of `supervisorAgent`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createTool` | A user adds a tool to a Supervisor Agent. | - `parent` - `tool_id` - `tool.name` - `tool.tool_id` - `tool.tool_type` |
| `getTool` | A user retrieves a tool. | - `name` |
| `listTools` | A user lists tools for a Supervisor Agent. | - `parent` |
| `updateTool` | A user updates a tool. | - `tool.name` - `tool.tool_id` - `tool.tool_type` |
| `deleteTool` | A user deletes a tool. | - `name` |

#### Example events

The following events are related to example questions and guidelines used to tune a Supervisor Agent.

These events are logged under the `service_name` of `supervisorAgent`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createExample` | A user creates an example for a Supervisor Agent. | - `parent` - `example.example_id` - `example.guidelines` - `example.name` - `example.question` |
| `getExample` | A user retrieves an example. | - `name` |
| `listExamples` | A user lists examples for a Supervisor Agent. | - `parent` |
| `updateExample` | A user updates an example. | - `name` - `example.example_id` - `example.guidelines` - `example.name` - `example.question` |
| `deleteExample` | A user deletes an example. | - `name` |
