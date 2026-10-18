---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills_dynamic_workflows_how/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and run dynamic workflows with Azure Functions hosted skills - Prerequisites

[← overview](<_index.md>) · [Enable workflows on the hosted skill →](<02_Enable_workflows_on_the_hosted_ski.md>) · section 1/5 of [Create and run dynamic workflows with Azure Functions hosted skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Enable dynamic workflows for Azure Functions hosted skills, create workflow-safe tools, run a workflow locally, and use the Durable Task Scheduler emulator.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you begin, you need:

+ An existing [Azure Functions hosted skills](<../functions_hosted_skills/_index.md>) project that uses Python and has `main.agent.md`. If you don't have one, see [Build an event-driven AI app with Azure Functions hosted skills](<../../02_Quickstarts_and_Samples/scenario_hosted_skills/_index.md>).
+ The `azurefunctions-agents-runtime` package in `requirements.txt`.
+ [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/_index.md>).
+ A model provider configured for the hosted skills runtime.

You also need a storage backend for the workflow runtime. Choose the backend that fits your environment:

**Azure Storage (default)**

+ [Azurite](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azurite) running locally, with `AzureWebJobsStorage` set to `UseDevelopmentStorage=true` in `local.settings.json`. You can instead use a connection string to an Azure Storage account.

No extra configuration is needed. The default Functions extension bundle includes the Durable Task extension.

**Durable Task Scheduler**

+ [Azurite](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azurite) or an Azure Storage account for `AzureWebJobsStorage`, which the Functions host always requires.
+ [Docker Desktop](https://www.docker.com/products/docker-desktop/) for the local [DTS emulator](https://learn.microsoft.com/en-us/azure/durable-task/scheduler/develop-with-durable-task-scheduler). To avoid Docker, you can provision an Azure DTS instance instead. For a quickstart that creates a DTS instance with `azd`, see [Build a serverless workflow using Durable Functions](<../../02_Quickstarts_and_Samples/scenario_build_serverless_workflow/_index.md>). 

DTS provides a dashboard with per-instance task state, retry history, and controls for in-flight work.

---

For a complete project that demonstrates this workflow, see the [workflow incident triage sample](https://github.com/Azure/azure-functions-agents-runtime/tree/main/samples/workflow-incident-triage).
