---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills_reference/01_Agent_file_reference"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions hosted skills reference - Agent file reference

[← overview](<_index.md>) · [App-wide configuration (agents.config.yaml) →](<02_App_wide_configuration_agents_conf.md>) · section 1/11 of [Azure Functions hosted skills reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/11)** - Reference for agent file fields, app configuration, MCP servers, skills, tools, model providers, managed identity, and built-in endpoints in Azure Functions hosted skills.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An agent file (`.agent.md`) uses YAML front matter to configure the agent, followed by markdown instructions.

### Front-matter fields

Use these front matter fields to configure an agent:

| Field | Required | Description |
| --- | --- | --- |
| `name` | Yes | Display name for the agent. |
| `description` | Yes | Short description of what the agent does and when it should be used. |
| `trigger` | Yes (unless `builtin_endpoints` is enabled) | Defines how the agent is invoked. Only one trigger is allowed per agent file. |
| `builtin_endpoints` | No | Enables built-in debug and composition endpoints. Use `true` to enable all built-in endpoints, or configure `debug_chat_ui`, `chat_api`, and `mcp` individually. `debug_chat_ui: true` also enables the backing `chat` and `chatstream` [endpoint routes](#endpoint-routes) because the built-in UI calls those APIs. |
| `input_schema` | No | JSON Schema used to validate HTTP request bodies for HTTP-triggered agents. |
| `logger` | No | Controls whether runtime logging is enabled for the agent. Defaults to `true`. |
| `mcp` | No | Controls access to MCP servers discovered from [`mcp.json`](#mcp-server-configuration-mcpjson). Use `false` to disable MCP servers for this agent, or use `exclude` to remove specific servers. |
| `metadata` | No | Custom metadata for your own organization or tooling. |
| `model` | No | Overrides the default model configured in [`agents.config.yaml`](#app-wide-configuration-agentsconfigyaml) or app settings. |
| `response_example` | No | Example response shape used to guide structured responses from HTTP-triggered agents. |
| `response_schema` | No | JSON Schema used to validate structured responses returned by HTTP-triggered agents. |
| `skills` | No | Controls access to discovered [skills](#skills). Use `false` to disable skills for this agent, or use `exclude` to remove specific skills. |
| `substitute_variables` | No | Controls whether [environment variable substitution](#variable-substitution) is applied to the front matter and instructions. Defaults to `true`. |
| `system_tools` | No | Lets an agent opt out of configured system tools, such as [sandboxed execution](#sandboxed-execution). |
| `timeout` | No | Overrides the default execution timeout, in seconds. |
| `tools` | No | Controls access to discovered [custom Python tools](#custom-python-tools). Use `false` to disable custom tools for this agent, or use `exclude` to remove specific tools. |
| `workflows` | No | Enables experimental dynamic workflows, filters workflow-safe tools, and grants access to workflow subagents. For more information, see [Dynamic workflows in Azure Functions hosted skills](<../functions_hosted_skills_dynamic_workflows/_index.md>). |

### Trigger configuration

Each agent file supports one trigger, defined in the `trigger` object in the front matter.

| Field | Required | Description |
| --- | --- | --- |
| `type` | Yes | The trigger binding type. See the [supported types table](#supported-trigger-types) for allowed values. |
| `args` | Depends on type | Trigger-specific settings that configure which event starts the agent. |

### Supported trigger types

The following table lists the supported `trigger.type` values, their required `args`, and links to the full per-type reference:

| `trigger.type` | Required `args` | Reference |
| --- | --- | --- |
| `http_trigger` | `route` | [HTTP trigger](https://github.com/Azure/azure-functions-agents-runtime/blob/main/docs/triggers.md#http-trigger) |
| `timer_trigger` | `schedule` | [Timer trigger](https://github.com/Azure/azure-functions-agents-runtime/blob/main/docs/triggers.md#timer-triggers) |
| `queue_trigger` | `queue_name`, `connection` | [Queue trigger](https://github.com/Azure/azure-functions-agents-runtime/blob/main/docs/triggers.md#queue-trigger) |
| `blob_trigger` | `path`, `connection` | [Blob trigger](https://github.com/Azure/azure-functions-agents-runtime/blob/main/docs/triggers.md#blob-trigger) |
| `event_grid_trigger` | (none) | [Event Grid trigger](https://github.com/Azure/azure-functions-agents-runtime/blob/main/docs/triggers.md#event-grid-trigger) |
| `event_hub_message_trigger` | `event_hub_name`, `connection` | [Event Hub trigger](https://github.com/Azure/azure-functions-agents-runtime/blob/main/docs/triggers.md#event-hub-trigger) |
| `service_bus_queue_trigger` | `queue_name`, `connection` | [Service Bus queue trigger](https://github.com/Azure/azure-functions-agents-runtime/blob/main/docs/triggers.md#service-bus-queue-trigger) |
| `service_bus_topic_trigger` | `topic_name`, `subscription_name`, `connection` | [Service Bus topic trigger](https://github.com/Azure/azure-functions-agents-runtime/blob/main/docs/triggers.md#service-bus-topic-trigger) |
| `cosmos_db_trigger` | `connection`, `database_name`, `container_name` | [Cosmos DB trigger](https://github.com/Azure/azure-functions-agents-runtime/blob/main/docs/triggers.md#cosmos-db-trigger) |
| `cosmos_db_trigger_v3` | `database_name`, `collection_name`, `connection_string_setting` | [Cosmos DB trigger v3](https://github.com/Azure/azure-functions-agents-runtime/blob/main/docs/triggers.md#cosmos-db-trigger-v3) |
| `sql_trigger` | `table_name`, `connection_string_setting` | [SQL trigger](https://github.com/Azure/azure-functions-agents-runtime/blob/main/docs/triggers.md#sql-trigger) |
| `mysql_trigger` | `table_name`, `connection_string_setting` | [MySQL trigger](https://github.com/Azure/azure-functions-agents-runtime/blob/main/docs/triggers.md#mysql-trigger) |
| `kafka_trigger` | `topic`, `broker_list` | [Kafka trigger](https://github.com/Azure/azure-functions-agents-runtime/blob/main/docs/triggers.md#kafka-trigger) |
| `generic_trigger` | `type` (binding type name) | [Generic trigger](https://github.com/Azure/azure-functions-agents-runtime/blob/main/docs/triggers.md#generic-trigger) |
| `connector_trigger` | Configured in the [Connector Namespace](<../../05_Triggers_and_Bindings/functions_connectors_overview/_index.md>). | [Connector trigger](https://github.com/Azure/azure-functions-agents-runtime/blob/main/docs/triggers.md#connector-triggers) |

### Trigger examples

The following examples show common trigger configurations:

- Timer trigger (runs [daily at 3:00 PM UTC](<../../05_Triggers_and_Bindings/functions_bindings_timer/05_Usage.md#ncrontab-expressions>))

```yaml
trigger:
  type: timer_trigger
  args:
    schedule: "0 0 15 * * *"
```

- HTTP trigger

```yaml
trigger:
  type: http_trigger
  args:
    route: summarize
    auth_level: FUNCTION
```

- Queue trigger

```yaml
trigger:
  type: queue_trigger
  args:
    queue_name: work-items
    connection: AzureWebJobsStorage
```

- Blob trigger

```yaml
trigger:
  type: blob_trigger
  args:
    path: uploads/{name}
    connection: AzureWebJobsStorage
```
