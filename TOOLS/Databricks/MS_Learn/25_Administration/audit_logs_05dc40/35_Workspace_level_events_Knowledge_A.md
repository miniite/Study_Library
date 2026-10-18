---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/35_Workspace_level_events_Knowledge_A"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Knowledge Assistant events

[← Workspace-level events - Agent evaluation events](<34_Workspace_level_events_Agent_evalu.md>) · [Workspace-level events - Supervisor Agent events →](<36_Workspace_level_events_Supervisor.md>) · section 35/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 35/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to managing [Knowledge Assistants](<../../13_Develop_agents/knowledge_assistant/_index.md>), their knowledge sources, and example questions, using the SDK or the Agent Bricks UI.

#### Knowledge Assistant management events

The following events are related to creating, retrieving, updating, listing, and deleting Knowledge Assistants, and to syncing their knowledge sources.

These events are logged under the `service_name` of `knowledgeAssistant`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `create` | A user creates a Knowledge Assistant. | - `knowledge_assistant.creator` - `knowledge_assistant.display_name` - `knowledge_assistant.endpoint_name` - `knowledge_assistant.error_info` - `knowledge_assistant.experiment_id` - `knowledge_assistant.id` - `knowledge_assistant.name` - `knowledge_assistant.state` |
| `get` | A user retrieves a Knowledge Assistant. | - `name` |
| `update` | A user updates a Knowledge Assistant. | - `knowledge_assistant.creator` - `knowledge_assistant.display_name` - `knowledge_assistant.endpoint_name` - `knowledge_assistant.error_info` - `knowledge_assistant.experiment_id` - `knowledge_assistant.id` - `knowledge_assistant.name` - `knowledge_assistant.state` |
| `delete` | A user deletes a Knowledge Assistant. | - `name` |
| `list` | A user lists Knowledge Assistants. | none |
| `syncKnowledgeSources` | A user starts a sync of the knowledge sources for a Knowledge Assistant. | - `name` |

#### Knowledge source events

The following events are related to knowledge sources attached to a Knowledge Assistant.

These events are logged under the `service_name` of `knowledgeAssistant`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createKnowledgeSource` | A user creates a knowledge source for a Knowledge Assistant. | - `parent` - `knowledge_source.display_name` - `knowledge_source.file_table.table_name` - `knowledge_source.files.path` - `knowledge_source.index.index_name` - `knowledge_source.name` |
| `getKnowledgeSource` | A user retrieves a knowledge source. | - `name` |
| `listKnowledgeSources` | A user lists knowledge sources for a Knowledge Assistant. | - `parent` |
| `updateKnowledgeSource` | A user updates a knowledge source. | - `name` - `knowledge_source.display_name` - `knowledge_source.file_table.table_name` - `knowledge_source.files.path` - `knowledge_source.index.index_name` - `knowledge_source.name` |
| `deleteKnowledgeSource` | A user deletes a knowledge source. | - `name` |

#### Example events

The following events are related to example questions and guidelines used to tune a Knowledge Assistant.

These events are logged under the `service_name` of `supervisorAgent`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createExample` | A user creates an example for a Knowledge Assistant. | - `parent` - `example.example_id` - `example.guidelines` - `example.name` - `example.question` |
| `getExample` | A user retrieves an example. | - `name` |
| `listExamples` | A user lists examples for a Knowledge Assistant. | - `parent` |
| `updateExample` | A user updates an example. | - `name` - `example.example_id` - `example.guidelines` - `example.name` - `example.question` |
| `deleteExample` | A user deletes an example. | - `name` |
| `importExamples` | A user imports examples for a Knowledge Assistant from a Unity Catalog table. | - `name` - `table_name` |
| `exportExamples` | A user exports examples for a Knowledge Assistant to a Unity Catalog table. | - `name` - `table_name` |
