---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_agent_bindings"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent bindings for Python in Azure Functions

**Learn page, split into 8 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings)

<!-- explainer:start -->
> **From Microsoft Learn** - Add agentic behaviors to existing Python functions while keeping deterministic application logic in code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Agent bindings for Python function apps let you add agentic behaviors to existing functions. When the function runs, the extension constructs an `Agent` from Markdown instructions and injects it into your handler as a typed parameter. Your code decides when and how to invoke the agent alongside your deterministic application logic.

> **Important**
> Agent bindings for Python function apps are currently in preview. Features, package names, and configuration can change before general availability.

To compare agent bindings with other AI-related features, such as Azure Functions hosted skills and Model Context Protocol (MCP) tools, see [AI integration options for Azure Functions](<../../01_Overview_and_Resources/functions_create_ai_enabled_apps/_index.md>).

An *agent binding* is an extension-owned input binding that provides a fully constructed `Agent` object to a Python function. The extension reads agent instructions as raw text from an `.agent.md` file. Your application code retains client and provider-specific tool configuration, while the function app project can discover file-based agent skills and remote MCP servers.

The agent binding architecture supports agent objects from different SDKs through provider-specific extension packages. Microsoft Agent Framework is the only agent SDK supported in the current preview. To use it, install the `azurefunctions-agents-extensions-agent-framework` package.

## Sections (read in order)

1. [When to use agent bindings](<01_When_to_use_agent_bindings.md>)
2. [Why use agent bindings?](<02_Why_use_agent_bindings.md>)
3. [How an agent binding works](<03_How_an_agent_binding_works.md>)
4. [Define an agent binding](<04_Define_an_agent_binding.md>)
5. [Configure the agent client and tools](<05_Configure_the_agent_client_and_too.md>)
6. [Shared agent skills and MCP servers](<06_Shared_agent_skills_and_MCP_server.md>)
7. [Use agent bindings with Durable Functions](<07_Use_agent_bindings_with_Durable_Fu.md>)
8. [Project files](<08_Project_files.md>)
