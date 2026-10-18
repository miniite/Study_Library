---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills_dynamic_workflows_how/05_Run_locally"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and run dynamic workflows with Azure Functions hosted skills - Run locally

[← Understand the workflow plan](<04_Understand_the_workflow_plan.md>) · [overview ↑](<_index.md>) · section 5/5 of [Create and run dynamic workflows with Azure Functions hosted skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Enable dynamic workflows for Azure Functions hosted skills, create workflow-safe tools, run a workflow locally, and use the Durable Task Scheduler emulator.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Start the Functions host and run a workflow by using the storage backend you chose in the prerequisites.

**Azure Storage (default)**

Azure Storage is the default backend. The default Functions extension bundle includes the Durable Task extension, so you don't need extra settings in `host.json`.

1. Start Azurite.

1. From the function app project root, start the Functions host.

    ```console
    func start
    ```

1. Open the built-in chat UI shown in the Core Tools output.

1. Ask the hosted skill to perform work that uses multiple evidence sources. For example:

    ```text
    Investigate latency spikes and intermittent 502 responses on orders-api.
    Gather recent logs and metrics in parallel, wait 30 seconds, and summarize
    the likely cause and recommended action.
    ```

The hosted skill starts a workflow and returns its workflow ID. The chat UI displays live progress and notifies the hosted skill when the workflow completes. The hosted skill then retrieves and summarizes the final result.

**Durable Task Scheduler**

DTS is the recommended backend for production-style validation and operator-facing demos. The following steps use the local [DTS emulator](https://learn.microsoft.com/en-us/azure/durable-task/scheduler/develop-with-durable-task-scheduler). If you provisioned an Azure DTS instance instead, skip the `docker run` step and use the connection string from the Azure portal in place of the emulator endpoint.

1. Start the DTS emulator with fixed ports for the scheduler endpoint and dashboard:

    ```bash
    docker run --name dts-emulator -d \
      -p 8080:8080 \
      -p 8082:8082 \
      -e DTS_TASK_HUB_NAMES=default \
      mcr.microsoft.com/dts/dts-emulator:latest
    ```

    The scheduler endpoint is `http://localhost:8080`. Open `http://localhost:8082` to use the dashboard.

1. Add these settings to the `Values` object in `local.settings.json`:

    ```json
    {
      "DURABLE_TASK_SCHEDULER_CONNECTION_STRING": "Endpoint=http://localhost:8080;Authentication=None",
      "TASKHUB_NAME": "default"
    }
    ```

    Keep `AzureWebJobsStorage` configured and keep Azurite running. The Functions host still requires its storage connection even when orchestration state is stored in DTS.

1. Configure the Durable Functions storage provider in `host.json`:

    ```json
    {
      "version": "2.0",
      "extensions": {
        "http": {
          "routePrefix": ""
        },
        "durableTask": {
          "hubName": "%TASKHUB_NAME%",
          "storageProvider": {
            "type": "azureManaged",
            "connectionStringName": "DURABLE_TASK_SCHEDULER_CONNECTION_STRING"
          }
        }
      },
      "extensionBundle": {
        "id": "Microsoft.Azure.Functions.ExtensionBundle",
        "version": "[4.32.0, 5.0.0)"
      }
    }
    ```

    The `azureManaged` provider requires extension bundle version 4.32.0 or later.

1. Start the Functions host:

    ```console
    func start
    ```

1. Open the built-in chat UI and start a workflow.

The workflow uses the local DTS emulator. Use the dashboard at `http://localhost:8082` to inspect workflow instances and task progress.

---

## Related content

+ [Dynamic workflows overview](<../functions_hosted_skills_dynamic_workflows/_index.md>)
+ [Workflow incident triage sample](https://github.com/Azure/azure-functions-agents-runtime/tree/main/samples/workflow-incident-triage)
+ [Workflow subagents sample](https://github.com/Azure/azure-functions-agents-runtime/tree/main/samples/workflow-subagents-preview)
+ [Develop with Durable Task Scheduler](https://learn.microsoft.com/en-us/azure/durable-task/scheduler/develop-with-durable-task-scheduler)
+ [Durable Functions overview](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview)
