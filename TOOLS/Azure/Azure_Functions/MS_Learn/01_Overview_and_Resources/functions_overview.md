---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_overview"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-overview"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Azure Functions?

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-overview)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how you can use Azure Functions to build robust serverless apps without writing extra code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-overview](https://learn.microsoft.com/en-us/azure/azure-functions/functions-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions is a serverless solution that allows you to build robust apps while using less code, and with less infrastructure and lower costs. Instead of worrying about deploying and maintaining servers, you can use the cloud infrastructure to provide all the up-to-date resources needed to keep your applications running.

You focus on the code that matters most to you, in the most productive language for you, and Azure Functions handles the rest. For a list of supported languages, see [Supported languages in Azure Functions](<../04_Languages_and_Development/supported_languages/_index.md>).

## Scenarios

Functions provides a comprehensive set of event-driven [triggers and bindings](<../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>) that connect your functions to other services without having to write extra code.

The following list includes common integrated scenarios that use Functions.

| If you want to... | then...|
| --- | --- |
| [Process file uploads](<functions_scenarios/01_Process_file_uploads.md#process-file-uploads>) | Run code when a file is uploaded or changed in blob storage. |
| [Process data in real time](<functions_scenarios/02_Real_time_stream_and_event_process.md#real-time-stream-and-event-processing>)| Capture and transform data from event and IoT source streams on the way to storage.   |
| [Build AI-enabled apps](<functions_scenarios/03_Build_AI_enabled_apps.md#build-ai-enabled-apps>) | Make data and APIs available to AI clients, and add AI reasoning to event-driven applications. |
| [Run scheduled task](<functions_scenarios/04_Run_scheduled_tasks.md#run-scheduled-tasks>)| Execute data clean-up code on predefined timed intervals. |
| [Build a scalable web API](<functions_scenarios/05_Build_a_scalable_web_API.md#build-a-scalable-web-api>)| Implement a set of REST endpoints for your web applications using HTTP triggers. |
| [Build a serverless workflow](<functions_scenarios/06_Build_a_serverless_workflow.md#build-a-serverless-workflow>)| Create an event-driven workflow from a series of functions using Durable Functions. |
| [Respond to database changes](<functions_scenarios/07_Respond_to_database_changes.md#respond-to-database-changes>)| Run custom logic when a document is created or updated in a database. |
| [Create reliable message systems](<functions_scenarios/08_Create_reliable_message_systems.md#create-reliable-message-systems>)| Process message queues using Azure Queue Storage, Service Bus, or Event Hubs. |
| [Integrate with SaaS and business services](<../05_Triggers_and_Bindings/functions_connectors_overview/_index.md>) | Use managed connectors to respond to events and call operations in services such as Microsoft 365, Teams, and SharePoint. |

These scenarios allow you to build event-driven systems using modern architectural patterns. For more information, see [Azure Functions scenarios](<functions_scenarios/_index.md>).

## Development lifecycle

Functions supports you through every stage of app development:

1. **Code** in [C#, Java, JavaScript, PowerShell, Python, or Go](<../04_Languages_and_Development/supported_languages/_index.md>), or use [custom handlers](<../04_Languages_and_Development/functions_custom_handlers/_index.md>) for languages like Rust.
1. **Develop and debug** locally with [Visual Studio, Visual Studio Code, Maven, and other tools](<../04_Languages_and_Development/functions_develop_local/_index.md>).
1. **Deploy** to Azure using [CLI, CI/CD pipelines, or your IDE](<../08_Deployment_and_Integration/functions_deployment_technologies/_index.md>).
1. **Monitor** performance and diagnose issues with built-in [Azure Monitor and Application Insights](<../07_Security_Monitoring_and_Troubleshooting/functions_monitoring/_index.md>) integration.

## Hosting options

Functions provides various [hosting options](<functions_scale/_index.md>) for your business needs and application workload.

| Hosting option | Description |
| --- | --- |
| [Flex Consumption plan](<../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>) | **Recommended.** Fast event-driven scaling, virtual network integration, and pay-as-you-go billing. |
| [Premium plan](<../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>) | Always-warm instances for the fastest response times, unlimited execution duration, and virtual network integration. |
| [Dedicated plan](<../06_Hosting_Scale_and_Networking/dedicated_plan.md>) | Run functions in an existing App Service plan with predictable scaling and costs. |
| [Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-overview) | Deploy fully customized containerized function apps alongside microservices in Azure Container Apps. |
| [Consumption plan](<../06_Hosting_Scale_and_Networking/consumption_plan.md>) | Legacy serverless plan (Windows only). Use the Flex Consumption plan for new apps. |

For a detailed comparison, see [Azure Functions hosting options](<functions_scale/_index.md>).

## Related content

- [Azure Functions scenarios](<functions_scenarios/_index.md>)
- [Get started with Azure Functions](<functions_get_started.md>)
