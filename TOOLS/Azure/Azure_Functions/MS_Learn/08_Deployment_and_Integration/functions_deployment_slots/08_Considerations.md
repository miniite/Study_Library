---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deployment_slots/08_Considerations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions deployment slots - Considerations

[← Remove a slot](<07_Remove_a_slot.md>) · [overview ↑](<_index.md>) · section 8/8 of [Azure Functions deployment slots](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Use Azure Functions deployment slots to test changes in staging, swap them into production with minimal downtime, and roll back by using the portal or Azure CLI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions deployment slots have the following considerations:

- The number of slots available to an app depends on the plan. The Consumption plan supports two slots total: the production slot and one staging slot. More slots are available for apps running under other plans. For details, see [Service limits](<../../01_Overview_and_Resources/functions_scale/06_Service_limits.md#service-limits>).
- Swapping a slot resets keys for apps that have an `AzureWebJobsSecretStorageType` app setting equal to `files`.
- When you enable slots, the portal sets your function app to read-only mode.
- Slot swaps might fail when your function app uses a [secured storage account](<../../06_Hosting_Scale_and_Networking/configure_networking_how_to/_index.md>) as its default storage account (set in `AzureWebJobsStorage`). For more information, see the [`WEBSITE_OVERRIDE_STICKY_DIAGNOSTICS_SETTINGS`](<../../11_Reference/functions_app_settings/_index.md>) reference.
- Use function app names shorter than 32 characters. Names longer than 32 characters can cause [host ID collisions](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/06_Host_ID_considerations.md#host-id-considerations>).

## Next steps

- [Deployment technologies in Azure Functions](<../functions_deployment_technologies/_index.md>)
