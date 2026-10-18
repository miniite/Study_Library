---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_create_ai_enabled_apps/02_Agent_bindings_for_Python"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use AI tools and models in Azure Functions - Agent bindings for Python

[← Azure Functions hosted skills](<01_Azure_Functions_hosted_skills.md>) · [Tools and MCP servers →](<03_Tools_and_MCP_servers.md>) · section 2/7 of [Use AI tools and models in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Compare Azure Functions options for hosted skills, Model Context Protocol (MCP) tools, agentic workflows, Microsoft Foundry agents, and AI frameworks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> Agent bindings for Python function apps are currently in preview. Features, package names, and configuration can change before general availability.

Agent bindings add a configured Microsoft Agent Framework `Agent` object to a standard Python function invocation. The function keeps control of its trigger and deterministic application logic, and its handler decides whether, when, and how to invoke the Agent.

Use Agent bindings when the Python function is the primary execution model and Agent reasoning is one bounded part of its work. Use [Azure Functions hosted skills](#azure-functions-hosted-skills) instead when a declaratively defined hosted skill is the application's primary execution model. Use the Microsoft Agent Framework SDK directly when your code must control the complete Agent lifecycle rather than receive a configured Agent through a binding.

Agent bindings also support replay-safe Agent calls from Durable Functions orchestrations. To learn more and get started, see [Agent bindings for Python in Azure Functions](<../../09_AI_and_MCP/functions_agent_bindings/_index.md>).
