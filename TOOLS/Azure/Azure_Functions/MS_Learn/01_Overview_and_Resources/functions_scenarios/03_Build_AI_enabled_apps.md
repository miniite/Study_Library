---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_scenarios/03_Build_AI_enabled_apps"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-scenarios"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions scenarios - Build AI-enabled apps

[← Real-time stream and event processing](<02_Real_time_stream_and_event_process.md>) · [Run scheduled tasks →](<04_Run_scheduled_tasks.md>) · section 3/8 of [Azure Functions scenarios](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Identify common scenarios that use Azure Functions to provide serverless compute resources in an Azure cloud-based architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-scenarios](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scenarios); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use Azure Functions to make data and APIs available to AI clients and to add AI reasoning to event-driven applications.

### Make your data and APIs available to AI

AI clients and agents need tools that provide controlled access to business data, APIs, and application logic. You can use Azure Functions to build and host remote Model Context Protocol (MCP) servers that expose these capabilities as tools. Functions provides managed hosting, authentication, networking, monitoring, and scaling for your MCP server.

For example, you might expose product inventory, customer account data, or an existing business API as tools that an AI client can discover and call.

![Diagram showing an AI client calling a remote MCP server hosted by Azure Functions, which provides controlled access to business APIs and data.](<../../_media/ai_tools_mcp_server_b007cc.png>)

+ [Quickstart: Build a custom remote MCP server using Azure Functions](<../../02_Quickstarts_and_Samples/scenario_custom_remote_mcp_server/_index.md>)
+ [Quickstart: Build MCP Apps using Azure Functions](<../../02_Quickstarts_and_Samples/scenario_mcp_apps/_index.md>)
+ [Quickstart: Host servers built with MCP SDKs on Azure Functions](<../../02_Quickstarts_and_Samples/scenario_host_mcp_server_sdks/_index.md>)
+ [Tutorial: Host an MCP server on Azure Functions](<../../03_Tutorials/functions_mcp_tutorial/_index.md>)
+ [Reference: MCP binding for Azure Functions](<../../05_Triggers_and_Bindings/functions_bindings_mcp/_index.md>)
+ [Use AI tools and models in Azure Functions](<../functions_create_ai_enabled_apps/03_Tools_and_MCP_servers.md#tools-and-mcp-servers>)

### Add AI reasoning to business events

Some business events require reasoning before your application can decide what to do next. Azure Functions hosted skills let you define AI-powered work in Markdown and start it from schedules, HTTP requests, queue messages, storage changes, and other events. The hosted skill can call tools and services before returning a result or taking an action.

For example, a hosted skill can classify an incoming complaint and route it to the appropriate queue. For more complex work, a dynamic workflow can create a durable, multistep plan that runs tasks in parallel, waits for external conditions, and resumes after worker restarts.

![Diagram showing events, messages, and schedules starting a hosted skill on Azure Functions, which uses a Foundry model and can call tools, APIs, connectors, and actions.](<../../_media/ai_reasoning_business_events_4c33f3.png>)

+ [Quickstart: Build an event-driven AI app with Azure Functions hosted skills](<../../02_Quickstarts_and_Samples/scenario_hosted_skills/_index.md>)
+ [How-to: Create and run dynamic workflows with Azure Functions hosted skills](<../../09_AI_and_MCP/functions_hosted_skills_dynamic_workflows_how/_index.md>)
+ [Sample: Event-driven hosted skills app](https://github.com/Azure-Samples/functions-quickstart-serverless-agents-azd)
+ [Sample: Workflow incident triage](https://github.com/Azure/azure-functions-agents-runtime/tree/main/samples/workflow-incident-triage)
+ [Overview: Azure Functions hosted skills](<../../09_AI_and_MCP/functions_hosted_skills/_index.md>)
+ [Overview: Dynamic workflows in Azure Functions hosted skills](<../../09_AI_and_MCP/functions_hosted_skills_dynamic_workflows/_index.md>)
