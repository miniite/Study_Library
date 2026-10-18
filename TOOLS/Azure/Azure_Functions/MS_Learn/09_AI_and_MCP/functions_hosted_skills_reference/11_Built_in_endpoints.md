---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills_reference/11_Built_in_endpoints"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions hosted skills reference - Built-in endpoints

[← Managed identity configuration](<10_Managed_identity_configuration.md>) · [overview ↑](<_index.md>) · section 11/11 of [Azure Functions hosted skills reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/11)** - Reference for agent file fields, app configuration, MCP servers, skills, tools, model providers, managed identity, and built-in endpoints in Azure Functions hosted skills.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The runtime exposes optional built-in endpoints when an agent opts in through the `builtin_endpoints` settings in its front matter. These endpoints are useful for development, testing, and diagnostics. They're not designed as the primary production application interface.

Enable built-in endpoints in the agent's front matter:

```yaml
builtin_endpoints:
  debug_chat_ui: true
  chat_api: true
  mcp: true
```

Setting `debug_chat_ui: true` also enables the `chat` and `chatstream` APIs because the UI depends on them. Set `chat_api: true` by itself when you want programmatic chat access without the debug UI.

### Endpoint routes

The `<AGENT_NAME>` route segment comes from the `.agent.md` file name, not the display `name` field. For example, `main.agent.md` uses `/agents/main/`.

| Surface | Route | Key requirement |
| --- | --- | --- |
| Chat UI | `/agents/<AGENT_NAME>/` | Function key (prompted in browser). |
| HTTP chat API | `POST /agents/<AGENT_NAME>/chat` | Function key. |
| Streaming chat API | `POST /agents/<AGENT_NAME>/chatstream` | Function key. |
| MCP endpoint | `/runtime/webhooks/mcp` | `mcp_extension` system key. |

### Retrieving keys

When you host the chat UI in Azure, it prompts for a function key before it sends messages. You can use the key when calling the HTTP chat APIs directly. 

Use the following [`az functionapp keys list`](https://learn.microsoft.com/en-us/cli/azure/functionapp/keys#az-functionapp-keys-list) command to retrieve the default function key for your app: 

```azurecli
az functionapp keys list \
  --resource-group <RESOURCE_GROUP> \
  --name <FUNCTION_APP_NAME> \
  --query "functionKeys.default" \
  --output tsv
```

In this example, replace `<RESOURCE_GROUP>` and `<FUNCTION_APP_NAME>` with your group and app names. You can include the returned key in the `x-functions-key` header or a `code` query string parameter in the HTTP request to the endpoint. 

When connecting to an MCP client, instead request the MCP extension system using the following command:

```azurecli
az functionapp keys list \
  --resource-group <RESOURCE_GROUP> \
  --name <FUNCTION_APP_NAME> \
  --query "systemKeys.mcp_extension" \
  --output tsv
```

The MCP endpoint requires this system key.

### Chat API request flow

Both built-in chat APIs expect a JSON body with a `prompt` field:

```json
{
  "prompt": "Summarize today's failures."
}
```

Use `POST /agents/<AGENT_NAME>/chat` when you want one JSON response. The response body includes `session_id`, `response`, and `tool_calls`. The runtime also echoes the same session ID in the `x-ms-session-id` response header.

Use `POST /agents/<AGENT_NAME>/chatstream` when you want Server-Sent Events (SSE). The stream begins with a `session` event that contains the resolved session ID, followed by zero or more `delta`, `intermediate`, `tool_start`, and `tool_end` events, and ends with either `done` or `error`.

To continue a multiturn conversation, send the session ID from the earlier response in the `x-ms-session-id` request header on later `chat` or `chatstream` calls. If you omit that header, the runtime creates a new session automatically.

```http
POST /agents/main/chatstream HTTP/1.1
Content-Type: application/json
Accept: text/event-stream
x-ms-session-id: <SESSION_ID_FROM_A_PREVIOUS_RESPONSE>

{"prompt":"Continue the last summary and add blockers."}
```

## Sessions and state

Multi-turn agent interactions require session history. The runtime manages session storage automatically based on the environment:

| Environment | Storage | Configuration |
| --- | --- | --- |
| Azure | Blob Storage in the default host storage account (`AzureWebJobsStorage`) | Connection-string or identity-based (preferred). See [Managed identity configuration](#managed-identity-configuration). |
| Local development | File-based under the local agents configuration directory | No configuration needed. |

The runtime doesn't require a separate session database. [Sandboxed execution](#sandboxed-execution) is also session-aware: when no explicit session ID is available, the runtime uses a fresh isolated sandbox session so unrelated invocations don't share state.

## Supported hosting plans

Azure Functions hosted skills support these Azure Functions hosting plans:

| Plan | Serverless scaling | Notes |
| --- | --- | --- |
| [Flex Consumption](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>) | Yes | Scale-to-zero, per-second billing, and automatic scaling. Recommended for most workloads. |
| [Premium](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>) | Yes | Pre-warmed instances, virtual network integration, and unlimited execution duration. Use for workloads that need consistent low latency or private networking. |
| [Dedicated (App Service)](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md>) | No | Always-on instances with manual or rule-based scaling. Use when you already have App Service plan capacity. |

All plans support managed identity, virtual network integration, and Application Insights.

## Related content

+ [Azure Functions hosted skills](<../functions_hosted_skills/_index.md>)
+ [Build an event-driven AI app using Azure Functions hosted skills](<../../02_Quickstarts_and_Samples/scenario_hosted_skills/_index.md>)
+ [Flex Consumption plan hosting](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>)
