---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_create_ai_enabled_apps/01_Azure_Functions_hosted_skills"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use AI tools and models in Azure Functions - Azure Functions hosted skills

[← overview](<_index.md>) · [Agent bindings for Python →](<02_Agent_bindings_for_Python.md>) · section 1/7 of [Use AI tools and models in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Compare Azure Functions options for hosted skills, Model Context Protocol (MCP) tools, agentic workflows, Microsoft Foundry agents, and AI frameworks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions hosted skills is a programming model for building cloud-hosted, event-driven intelligent capabilities on Azure Functions. You define behavior with Markdown, natural-language instructions, and declarative configuration. The runtime discovers `.agent.md` files, registers triggers and endpoints, and runs hosted skills when events fire.

> **Important**
> Azure Functions hosted skills is currently in preview. Features, configuration names, and supported connectors can change before general availability.

You don't need to write Python code to define a hosted skill. You define its behavior, triggers, and configured tools in Markdown and configuration files. If you need custom app logic beyond these configured capabilities, you can add custom Python tools.

Use Azure Functions hosted skills when you want to add intelligent behavior to an event-driven application in response to an HTTP request, schedule, message, data change, an event from a [managed connector](<../../05_Triggers_and_Bindings/functions_connectors_overview/_index.md>), or other event. You can also enable an optional [built-in MCP endpoint](<../../09_AI_and_MCP/functions_hosted_skills_reference/11_Built_in_endpoints.md#built-in-endpoints>) that exposes each hosted skill as an AI-powered tool for other applications, agents, or agent harnesses.

To get started, see these articles:

+ [Overview: Azure Functions hosted skills](<../../09_AI_and_MCP/functions_hosted_skills/_index.md>)
+ [Get started: Build an event-driven AI app with Azure Functions hosted skills](<../../02_Quickstarts_and_Samples/scenario_hosted_skills/_index.md>)
+ [Reference: Azure Functions hosted skills configuration](<../../09_AI_and_MCP/functions_hosted_skills_reference/_index.md>)
