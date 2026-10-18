---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_agent_bindings/03_How_an_agent_binding_works"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent bindings for Python in Azure Functions - How an agent binding works

[← Why use agent bindings?](<02_Why_use_agent_bindings.md>) · [Define an agent binding →](<04_Define_an_agent_binding.md>) · section 3/8 of [Agent bindings for Python in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Add agentic behaviors to existing Python functions while keeping deterministic application logic in code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`AgentFunctionApp` extends `azure.functions.FunctionApp`, so it has the same capabilities as `FunctionApp`. The `markdown_agent` decorator adds an agent input to a function.

For each agent binding, the extension performs the following operations:

1. Resolves the requested `.agent.md` file from the function app root or its `agents/` directory.
1. Loads the complete file as raw UTF-8 instructions.
1. Combines the instructions with the configured client factory, explicitly configured provider tools, and discovered agent skills and MCP servers.
1. Creates a fresh `Agent` and opens invocation-owned resources.
1. Injects the `Agent` into the handler parameter.
1. Closes invocation-owned resources when execution ends.

The extension can cache provider discovery and compiled binding definitions. It doesn't cache or reuse live invocation resources across function invocations.
