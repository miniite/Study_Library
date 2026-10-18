---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deployment_slots/06_Swap_slots"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions deployment slots - Swap slots

[← Add a slot](<05_Add_a_slot.md>) · [Remove a slot →](<07_Remove_a_slot.md>) · section 6/8 of [Azure Functions deployment slots](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Use Azure Functions deployment slots to test changes in staging, swap them into production with minimal downtime, and roll back by using the portal or Azure CLI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can swap slots in and out of production by using either the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure) or the [Azure portal](https://portal.azure.com).

**Azure portal**

Use these steps to swap a staging slot into production:

1. Go to the function app.

1. Select **Deployment slots**, and then select **Swap**.

    ![Screenshot that shows the Deployment slot page with the Add Slot action selected.](<../../_media/functions_swap_deployment_slot_33678c.png>)

1. Verify the configuration settings for your swap and select **Swap**.

    ![Screenshot showing swapping the deployment slot.](<../../_media/azure_functions_deployment_slots_swap_co_437881.png>)

The swap operation can take a few seconds.

**Azure CLI**

Run this [az functionapp deployment slot swap](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/slot#az-functionapp-deployment-slot-swap) command to swap between a slot named `staging` and the production slot in your function app:

```azurecli
az functionapp deployment slot swap --name "<APP_NAME>" --resource-group "<RESOURCE_GROUP>" --slot staging --target-slot production
```
---

## Roll back a swap

If a swap results in an error or you want to undo a swap, you can roll back to the initial state. To return to the preswapped state, do another swap to reverse the swap.
