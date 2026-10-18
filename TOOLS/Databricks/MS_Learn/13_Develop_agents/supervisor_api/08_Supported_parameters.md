---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/supervisor_api/08_Supported_parameters"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/supervisor-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supervisor API (deprecated) - Supported parameters

[← Supported tools](<07_Supported_tools.md>) · [overview ↑](<_index.md>) · section 8/8 of [Supervisor API (deprecated)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn how to use the Supervisor API to build custom agents with hosted tools, background mode, and model portability.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/supervisor-api](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/supervisor-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each request to the Supervisor API accepts the following parameters.

- `model`: one of the following supported models. Change this field to switch providers without changing the rest of your code.
  - [Claude-Haiku-4.5](<../../12_Unity_Gateway/supported_models/_index.md>) (`databricks-claude-haiku-4-5`)
  - [Claude-Opus-4.1](<../../12_Unity_Gateway/supported_models/_index.md>) (`databricks-claude-opus-4-1`)
  - [Claude-Opus-4.5](<../../12_Unity_Gateway/supported_models/_index.md>) (`databricks-claude-opus-4-5`)
  - [Claude-Opus-4.6](<../../12_Unity_Gateway/supported_models/_index.md>) (`databricks-claude-opus-4-6`)
  - [Claude-Sonnet-4.5](<../../12_Unity_Gateway/supported_models/_index.md>) (`databricks-claude-sonnet-4-5`)
  - [Claude-Sonnet-4.6](<../../12_Unity_Gateway/supported_models/_index.md>) (`databricks-claude-sonnet-4-6`)

- `input`: the conversation messages to send.
- `tools`: hosted tool definitions (`genie_space`, `dashboard`, `uc_function`, `table`, `knowledge_assistant`, `serving_endpoint`, `databricks_web_search`, `vector_search_index`, `volume`, `app`, `uc_connection`, `uc_mcp`) and client-side function tools (`function`). See [Step 4 (Optional): Add a client-side function tool](#step-4-optional-add-a-client-side-function-tool).
- `instructions`: a system prompt to guide the supervisor's behavior.
- `stream`: set to `true` to stream responses.
- `background`: set to `true` to run the request asynchronously. Returns a response ID that you poll with `responses.retrieve()`. See [Background mode](#background-mode).
- `trace_destination`: optional object with `catalog_name`, `schema_name`, and `table_prefix` fields. When set, the Supervisor API writes a trace of the full agent loop to the specified Unity Catalog tables. Pass via `extra_body` in the Python client.

The API doesn't support inference parameters such as `temperature`. The server manages these internally.

## Authorization

The Supervisor API runs the agent loop with the caller's credentials, so the tools it invokes respect the caller's Unity Catalog permissions. When you call the API directly, the `DatabricksOpenAI` client authenticates as you.

When you call the Supervisor API from a Azure Databricks App, you can run tools either as the app's service principal (app authorization) or as the requesting user (user authorization). For app authorization, grant the app's service principal permissions on each tool. For user authorization, forward the user's token to the `DatabricksOpenAI` client and add the required user-authorization scopes. See [Run tools as the requesting user](<../supervisor_api_app.md#run-tools-as-the-requesting-user>).

## Limitations

The Supervisor API has the following limitations:

- **Background mode runtime**: Background mode requests have a maximum execution time of 30 minutes.
- **Streaming in background mode**: `stream` and `background` can't both be `true` in the same request.
- **Durable execution**: Automatic recovery from failures or interruptions with exactly-once execution guarantees for the agent loop is not supported.

- **Web search workspace eligibility**: Native `databricks_web_search` is not supported on Azure. Requests that include `databricks_web_search` are rejected.

## Additional resources

- [Build a custom agent using the Supervisor API (deprecated)](<../supervisor_api_app.md>)
- [Use Supervisor Agent to create a coordinated multi-agent system (legacy)](<../multi_agent_supervisor/_index.md>)
- [Query foundation and embedding models](<../../12_Unity_Gateway/query_model_services.md>)
- [AI governance with Unity Gateway](<../../28_AI_governance/ai_gateway.md>)
