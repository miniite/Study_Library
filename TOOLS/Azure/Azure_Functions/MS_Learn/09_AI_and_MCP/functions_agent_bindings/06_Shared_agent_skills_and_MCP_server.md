---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_agent_bindings/06_Shared_agent_skills_and_MCP_server"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent bindings for Python in Azure Functions - Shared agent skills and MCP servers

[← Configure the agent client and tools](<05_Configure_the_agent_client_and_too.md>) · [Use agent bindings with Durable Functions →](<07_Use_agent_bindings_with_Durable_Fu.md>) · section 6/8 of [Agent bindings for Python in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Add agentic behaviors to existing Python functions while keeping deterministic application logic in code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The extension automatically discovers shared agent capabilities from the application root:

| Capability | Location | Behavior |
| --- | --- | --- |
| Agent skills | `skills/<skill-name>/SKILL.md` or `Skills/<skill-name>/SKILL.md` | The provider package loads and validates the file-based agent skill. |
| Remote MCP servers | `mcp.json` | The extension configures supported HTTP or streamable HTTP servers and optional tool allowlists. |
| Provider tools | Application or binding configuration | Microsoft Agent Framework tool objects or Python callables are explicitly supplied instead of discovered. |

Keep these considerations in mind when you use shared agent capabilities:

+ Every agent binding in the function app receives all discovered agent skills and MCP servers.
+ File-based agent skills are capabilities that an agent can load. They aren't [Azure Functions hosted skills](<../functions_hosted_skills/_index.md>), which use a separate execution model.
+ The current preview of the agent extension doesn't support selecting a subset of capabilities for an app or individual binding.
+ Agent skills and MCP tools can perform privileged operations. Place only capabilities that every agent in the app is allowed to use, and use separate function apps when agents require different capability boundaries.

MCP configuration can reference environment variables for URLs, headers, authentication scopes, and client IDs. References are resolved for each invocation, before the extension connects to the server. Don't store secrets directly in a source-controlled `mcp.json` file.

Local-process and standard input/output (stdio) MCP servers aren't supported. MCP support is an optional dependency and normal package imports remain safe when it isn't installed.
