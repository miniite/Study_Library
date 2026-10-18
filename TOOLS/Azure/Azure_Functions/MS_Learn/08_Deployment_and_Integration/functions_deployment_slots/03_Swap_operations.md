---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deployment_slots/03_Swap_operations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions deployment slots - Swap operations

[← Why use slots?](<02_Why_use_slots.md>) · [Manage settings →](<04_Manage_settings.md>) · section 3/8 of [Azure Functions deployment slots](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Use Azure Functions deployment slots to test changes in staging, swap them into production with minimal downtime, and roll back by using the portal or Azure CLI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

During a swap, one slot is the source and the other is the target. The source slot has the instance of the application that you apply to the target slot. The following steps help reduce the downtime on the target slot during a swap:

1. **Apply settings:** Apply settings from the target slot to all instances of the source slot. For example, apply the production settings to the staging instance. The applied settings include the following categories:

   - [Slot-specific](#manage-settings) app settings and connection strings (if applicable)
   - [Continuous deployment](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/deploy-continuous-deployment) settings (if enabled)
   - [App Service authentication](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-authentication-authorization) settings (if enabled)

1. **Wait for restarts and availability:** The swap waits for every instance in the source slot to complete its restart and to be available for requests. If any instance fails to restart, the swap operation reverts all changes to the source slot and stops the operation.

1. **Update routing:** If all instances on the source slot warm up successfully, the two slots complete the swap by switching routing rules. After this step, the target slot (for example, the production slot) has the app that was previously warmed up in the source slot.

1. **Repeat operation:** Now that the source slot has the preswap app previously in the target slot, complete the same operation by applying all settings and restarting the instances for the source slot.

Keep in mind the following points:

- At any point of the swap operation, initialization of the swapped apps happens on the source slot. The target slot remains online while the source slot is prepared, whether the swap succeeds or fails.

- To swap a staging slot with the production slot, ensure that the production slot is *always* the target slot. This way, the swap operation doesn't affect your production app.

- Configure settings related to event sources and bindings as [deployment slot settings](#manage-settings) *before you start a swap*. Marking them as "sticky" ahead of time ensures events and outputs are directed to the proper instance.

- When you create a new staging slot, the portal creates all existing settings from the production slot in the new slot, regardless of the *stickiness* of the setting.
