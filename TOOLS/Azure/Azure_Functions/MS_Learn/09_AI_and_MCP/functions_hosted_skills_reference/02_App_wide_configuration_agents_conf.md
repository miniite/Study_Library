---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills_reference/02_App_wide_configuration_agents_conf"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions hosted skills reference - App-wide configuration (agents.config.yaml)

[← Agent file reference](<01_Agent_file_reference.md>) · [Variable substitution →](<03_Variable_substitution.md>) · section 2/11 of [Azure Functions hosted skills reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/11)** - Reference for agent file fields, app configuration, MCP servers, skills, tools, model providers, managed identity, and built-in endpoints in Azure Functions hosted skills.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use `agents.config.yaml` for app-wide runtime defaults that every agent can inherit. The runtime can load an app without this file. Add it when you need shared settings such as a model deployment, timeout, or sandbox execution endpoint.

This file is one app-level input. The runtime also discovers MCP servers from [`mcp.json`](#mcp-server-configuration-mcpjson), skills from [`skills/`](#skills), and custom Python tools from [`tools/`](#custom-python-tools). Those capabilities are enabled on agents by default. Agent front matter can override runtime defaults or filter inherited MCP servers, skills, and tools.

```yaml
system_tools:
  dynamic_sessions_code_interpreter:
    endpoint: $ACA_SESSION_POOL_ENDPOINT

model: $FOUNDRY_MODEL
timeout: 900
```

Individual agents can override supported runtime settings in their own front matter.

### Configuration fields

Use these top-level fields in `agents.config.yaml`:

| Field | Required | Description |
| --- | --- | --- |
| `model` | No | Default model or model deployment used by agents that don't set `model` in their own front matter. |
| `timeout` | No | Default execution timeout, in seconds. The runtime default is 900 seconds. |
| `system_tools.dynamic_sessions_code_interpreter.endpoint` | When using sandboxed execution | Management endpoint for the Azure Container Apps dynamic session pool used by sandbox tools. |
| `system_tools.dynamic_sessions_code_interpreter.client_id` | No | Client ID of the managed identity used to call the session pool. |
| `tools.exclude` | No | Global exclude list for custom Python tools discovered from the `tools/` folder. |

### Resolution order

The runtime resolves values from agent front matter first, then `agents.config.yaml`, then app settings and runtime defaults. String values in `agents.config.yaml` can reference app settings, such as `$AZURE_OPENAI_DEPLOYMENT` or `$ACA_SESSION_POOL_ENDPOINT`.

Keep model, timeout, and system tool defaults in `agents.config.yaml`. Keep remote MCP server definitions, including MCP server endpoints from connector namespaces, in `mcp.json`.
