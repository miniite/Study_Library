---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_agent_bindings/08_Project_files"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent bindings for Python in Azure Functions - Project files

[← Use agent bindings with Durable Functions](<07_Use_agent_bindings_with_Durable_Fu.md>) · [overview ↑](<_index.md>) · section 8/8 of [Agent bindings for Python in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Add agentic behaviors to existing Python functions while keeping deterministic application logic in code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An agent-enabled application is a standard Python v2 function app with agent extension dependencies and one or more instruction files:

| File or folder | Purpose |
| --- | --- |
| `function_app.py` | Defines `AgentFunctionApp`, standard Functions triggers, agent bindings, client factories, and explicitly configured provider tools. |
| `host.json` | Configures the Azure Functions host. |
| `requirements.txt` | Includes a supported agent provider package and any SDK-specific client package. For the current preview, use `azurefunctions-agents-extensions-agent-framework`. Optional extras enable Durable Functions and MCP support. |
| `*.agent.md` or `agents/*.agent.md` | Contains raw UTF-8 instructions for an agent. Each referenced name must resolve to exactly one file. |
| `skills/` or `Skills/` | (Optional) Contains file-based agent skills shared by all agent bindings. |
| `mcp.json` | (Optional) Defines remote HTTP-based MCP servers shared by all agent bindings. |

For the standard Python project structure, see the [Azure Functions Python developer guide](<../../04_Languages_and_Development/functions_reference_python/_index.md>).

## Validation and diagnostics

The extension validates agent definitions before or during binding compilation so configuration problems fail with actionable errors. Validation covers:

+ Missing or ambiguous `.agent.md` files.
+ Invalid handler signatures, including a missing or mismatched injected parameter.
+ Unsupported provider options or capabilities.
+ Invalid skill directories and malformed MCP configuration.
+ Unsupported MCP transports and missing environment values.
+ Invalid Durable payloads or values that aren't JSON serializable.

Where available, the extension preserves the Azure Function name, invocation ID, and Durable instance ID at the provider boundary to support correlation and diagnostics.

## Related articles

+ [AI integration options for Azure Functions](<../../01_Overview_and_Resources/functions_create_ai_enabled_apps/_index.md>)
+ [Use a Microsoft Agent Framework agent in a Python function](<../functions_agent_bindings_agent_framework/_index.md>)
+ [Use a Microsoft Agent Framework agent binding in a Durable orchestration](<../functions_agent_bindings_agent_framework_dura/_index.md>)
+ [Microsoft Agent Framework overview](https://learn.microsoft.com/en-us/agent-framework/overview/agent-framework-overview)
