---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deployment_slots/02_Why_use_slots"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions deployment slots - Why use slots?

[← Deploy without slots on Flex Consumption + Deploy with revisions on Azure Container Apps](<01_Deploy_without_slots_on_Flex_Consu.md>) · [Swap operations →](<03_Swap_operations.md>) · section 2/8 of [Azure Functions deployment slots](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Use Azure Functions deployment slots to test changes in staging, swap them into production with minimal downtime, and roll back by using the portal or Azure CLI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are many advantages to using deployment slots, including:

- **Different environments for different purposes**: By using different slots, you can differentiate app instances before swapping to production or a staging slot.
- **Prewarming**: Deploy to a slot instead of directly to production to warm up the app before it goes live. Also, using slots reduces latency for HTTP-triggered workloads. Instances are warmed up before deployment, which reduces the cold start for newly deployed functions.
- **Easy fallbacks**: After a swap with production, the slot with a previously staged app now has the previous production app. If the changes you swapped into the production slot aren't what you expect, you can immediately reverse the swap to get your "last known good instance" back.
- **Minimize restarts**: Changing app settings in a production slot requires a restart of the running app. You can instead change settings in a staging slot and swap the settings change into production with a prewarmed instance. Slots are the recommended way to migrate between Functions runtime versions while maintaining the highest availability. To learn more, see [Minimum downtime update](<../../10_Migration_Guides/migrate_version_3_version_4/13_Update_your_function_app_in_Azure.md#minimum-downtime-update>).
