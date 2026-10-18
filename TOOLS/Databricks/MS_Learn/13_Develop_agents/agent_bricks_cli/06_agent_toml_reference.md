---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_bricks_cli/06_agent_toml_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent Bricks CLI - `agent.toml` reference

[← Add MCP tools](<05_Add_MCP_tools.md>) · [overview ↑](<_index.md>) · section 6/6 of [Agent Bricks CLI](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Build and deploy custom code agents on Databricks with the Agent Bricks CLI (agentbricks): managed memory, sessions, tools, and tracing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`agent.toml` is the declarative source of truth for the Azure Databricks-managed resources that your agent uses. `agentbricks init` creates it, `agentbricks tools add`, `agentbricks memory bind`, `agentbricks sessions bind`, and `agentbricks tracing bind` update it, and `agentbricks deploy` reads it to provision resources and grant access. You can also edit it directly.

| Section or field | Description |
| --- | --- |
| `schema_version` | The version of the `agent.toml` format. Generated projects use `1`. |
| `[agent]` `framework` | The framework template: `langgraph` or `openai`. |
| `[agent]` `server` | The agent server: `agentbricks` for `DurableAgentServer`, or `custom` for your own server. |
| `[memory_store]` `name` | The managed memory store that the agent uses. |
| `[session_store]` `name` | The managed session store that the agent uses. |
| `[tracing]` `experiment_name` | The MLflow experiment for traces. Remove the section to turn tracing off. |
| `[[tools]]` | A tool binding. Each tool has an `id`, an `auth` value of `user` or `app`, and a `source` that identifies the tool, plus an optional `policy`. |
| `[auth.user]` | Request-user authorization for tools that you write in code: `required` and `additional_api_scopes`. See [Request-user authorization](<../agent_server/_index.md>). |

The following example is the file that `agentbricks init` generates for a LangGraph agent named `my-agent`:

```toml
schema_version = 1

[agent]
framework = "langgraph"
server = "agentbricks"

[memory_store]
name = "my-agent-memory"

[session_store]
name = "my-agent-session"

[tracing]
experiment_name = "/Shared/agentbricks_traces/my-agent"
```

The following example shows tool bindings that `agentbricks tools add` writes: a built-in MCP service, a Genie Agent, and a sandbox scoped to one table:

```toml
[[tools]]
id = "web_search"
auth = "user"
source = { kind = "mcp", service = "system.ai.web_search" }

[[tools]]
id = "genie_agent"
auth = "user"
source = { kind = "genie_agent", space_id = "<space-id>" }

[[tools]]
id = "sandbox"
auth = "user"
source = { kind = "sandbox", service = "system.ai.sandbox" }
policy = { downscope = [{ resource = "table:samples.nyctaxi.trips", permission = "read_only" }] }
```

Tools that call a Unity Catalog function use `source = { kind = "uc_function", function = "<catalog>.<schema>.<function>" }` and support only `auth = "app"`.

## Command reference

For the full, up-to-date command reference including all commands and flags, see the [Agent Bricks CLI README](https://github.com/databricks/databricks-ai-bridge/blob/main/integrations/agentbricks/README.md) on GitHub.

## Additional resources

- Agent tools and MCP services: [MCPs](<../../12_Unity_Gateway/mcp_tools.md>).
- Agent memory concepts and API: [Agent memory](<../managed_memory/_index.md>).
- Agent sessions concepts and API: [Agent sessions](<../managed_sessions/_index.md>).
- Distill session history into long-term memory: [Agent memory pipelines](<../memory_pipelines/_index.md>).
- MLflow Tracing for agents: [Tracing overview](<../overview.md>).
