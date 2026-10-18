---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills/02_Why_use_Functions_for_your_AI_apps"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions hosted skills - Why use Functions for your AI apps?

[← When to use hosted skills](<01_When_to_use_hosted_skills.md>) · [Works with other Microsoft AI platforms →](<03_Works_with_other_Microsoft_AI_plat.md>) · section 2/7 of [Azure Functions hosted skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Add AI reasoning to your function apps with Azure Functions hosted skills. Define behavior in Markdown, respond to events, and connect to tools and services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Production AI workloads need more than a prompt and a model. They need reliable ways to start work, call external systems, persist conversation history, run untrusted code safely, authenticate without secrets, emit telemetry, and scale on demand.

Functions provides an event-driven compute model for these operational concerns. Azure Functions hosted skills apply that same model to your AI code. Benefits include:

+ **Each hosted skill is one `.agent.md` file.** Declarative configuration and natural-language instructions live together. Each file maps to one Azure Function.
+ **Events start hosted skills.** Functions triggers start hosted skills from schedules, HTTP requests, queue messages, blob changes, Event Grid events, Service Bus messages, and other [supported events](<../functions_hosted_skills_reference/01_Agent_file_reference.md#trigger-configuration>).
+ **Capabilities are configured first, with code when you need it.** You can configure hosted skills to use remote MCP servers, MCP servers hosted in connector namespaces, reusable skills, and sandboxed code execution. Write your own Python-based tools for app-specific logic.
+ **Azure Functions hosting is built in.** Azure Functions hosted skills support [Flex Consumption](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>), [Premium](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>), and [Dedicated (App Service)](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md>) plans. Flex Consumption provides scale-to-zero, per-second billing, and automatic scaling. All plans support managed identity, virtual network integration, and Application Insights.
+ **Operational plumbing is handled for you.** The runtime manages hosted skill discovery, trigger registration, tool assembly, session history, and optional built-in endpoints.
