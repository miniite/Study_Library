---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deployment_slots/07_Remove_a_slot"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions deployment slots - Remove a slot

[← Swap slots](<06_Swap_slots.md>) · [Considerations →](<08_Considerations.md>) · section 7/8 of [Azure Functions deployment slots](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Use Azure Functions deployment slots to test changes in staging, swap them into production with minimal downtime, and roll back by using the portal or Azure CLI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can remove a slot by using either the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure) or the [Azure portal](https://portal.azure.com).

**Azure portal**

Use these steps to remove a slot from your app in the portal:

1. Go to **Deployment slots** in the function app, and then select the slot name.

    ![Screenshot show the page where you find slots in the Azure portal.](<../../_media/functions_navigate_slots_61d9e9.png>)

1. Select **Delete**.

    ![Screenshot that shows the Overview page with the Delete action selected.](<../../_media/functions_delete_deployment_slot_941908.png>)

1. Type the name of the deployment slot you want to delete, and then select **Delete**.

    ![Screenshot shows deleting the deployment slot in the Azure portal.](<../../_media/functions_delete_deployment_slot_details_23a763.png>)

1. Close the confirmation pane.

    ![Screenshot shows the deployment slot deletion confirmation.](<../../_media/functions_deployment_slot_deleted_d497bc.png>)

**Azure CLI**

Run the [az functionapp deployment slot delete](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/slot#az-functionapp-deployment-slot-delete) command to remove a slot named `staging` from your function app:

```azurecli
az functionapp deployment slot delete --name "<APP_NAME>" --resource-group "<RESOURCE_GROUP>" --slot staging
```

---

## Change App Service plan

With a function app that runs under an App Service plan, you can change the underlying App Service plan for a slot.

Use the following steps to change a slot's App Service plan:

1. Go to **Deployment slots** in the function app, and then select the slot name.

    ![Screenshot shows the slots in the Azure portal.](<../../_media/functions_navigate_slots_61d9e9.png>)

1. Under **App Service plan**, select **Change App Service plan**.

1. Select the plan you want to upgrade to, or create a new plan.

    ![Screenshot shows where to change the App Service plan in the Azure portal.](<../../_media/azure_functions_deployment_slots_change_3dae13.png>)

1. Select **OK**.
