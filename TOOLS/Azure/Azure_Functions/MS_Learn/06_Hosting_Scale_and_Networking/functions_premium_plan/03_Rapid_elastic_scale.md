---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_premium_plan/03_Rapid_elastic_scale"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Premium plan - Rapid elastic scale

[← Eliminate cold starts](<02_Eliminate_cold_starts.md>) · [Premium plan settings →](<04_Premium_plan_settings.md>) · section 3/5 of [Azure Functions Premium plan](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about details and configuration options (virtual network, no cold start, unlimited execution duration) for the Azure Functions Premium plan.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan](https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The same rapid scaling logic as the Flex Consumption and Consumption plans automatically adds more compute instances for your app. Apps in the same App Service Plan scale independently from one another based on the needs of an individual app. However, function apps in the same App Service Plan share VM resources to help reduce costs, when possible. The number of apps associated with a VM depends on the footprint of each app and the size of the VM.

To learn more about how scaling works, see [Event-driven scaling in Azure Functions](<../../05_Triggers_and_Bindings/event_driven_scaling/_index.md>).

### Maximum function app instances

In addition to the [plan maximum burst count](#plan-and-sku-settings), you can configure a per-app maximum. You configure the app maximum by using the [app scale limit](<../../05_Triggers_and_Bindings/event_driven_scaling/04_Limit_scale_out.md#limit-scale-out>). The maximum app scale-out limit can't exceed the maximum burst instances of the plan.

## Longer run duration

Functions in a Consumption plan are limited to 10 minutes for a single execution. In the Premium plan, the run duration defaults to 30 minutes to prevent runaway executions. However, you can [modify the host.json configuration](<../../11_Reference/functions_host_json/06_functionTimeout.md#functiontimeout>) to make the duration unbounded for Premium plan apps, with the following limitations:

+ Platform upgrades can trigger a managed shutdown and halt the function execution with a grace period of 10 minutes.
+ An idle timer stops the worker after 60 minutes with no new executions.
+ [Scale-in behavior](<../../05_Triggers_and_Bindings/event_driven_scaling/05_Scale_in_behaviors.md#scale-in-behaviors>) can cause worker shutdown after 60 minutes.
+ [Slot swaps](<../../08_Deployment_and_Integration/functions_deployment_slots/_index.md>) can terminate executions on the source and target slots during the swap.

## Migration

If you have an existing function app, you can use Azure CLI commands to migrate your app between a Consumption plan and a Premium plan on Windows. The specific commands depend on the direction of the migration. For more information, see [Plan migration](<../functions_how_to_use_azure_function_app_setti/05_Plan_migration.md#plan-migration>).

This migration isn't supported on Linux.
