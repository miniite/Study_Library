---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deployment_slots/05_Add_a_slot"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions deployment slots - Add a slot

[← Manage settings](<04_Manage_settings.md>) · [Swap slots →](<06_Swap_slots.md>) · section 5/8 of [Azure Functions deployment slots](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Use Azure Functions deployment slots to test changes in staging, swap them into production with minimal downtime, and roll back by using the portal or Azure CLI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can add a slot by using either the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure) or the [Azure portal](https://portal.azure.com).

**Azure portal**

Use these steps to create a slot in the portal:

1. Go to your function app.

1. Select **Deployment slots**, and then select **+ Add Slot**.

    ![Screenshot shows adding an Azure Functions deployment slot.](<../../_media/functions_deployment_slots_add_b3a879.png>)

1. Type the name of the slot and select **Add**.

    ![Screenshot shows naming the Azure Functions deployment slot.](<../../_media/functions_deployment_slots_add_name_1cedd3.png>)

**Azure CLI**

Run the [az functionapp deployment slot create](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/slot#az-functionapp-deployment-slot-create) command to create a slot named `staging` in your function app:

```azurecli
az functionapp deployment slot create --name "<APP_NAME>" --resource-group "<RESOURCE_GROUP>" --slot staging
```

---

You can also create a slot by using Azure Resource Manager (ARM) templates or Bicep files. For an example of how to create a function app in a Consumption plan with a deployment slot, see this [Azure Resource Manager quickstart](https://github.com/Azure/azure-quickstart-templates/tree/master/quickstarts/microsoft.web/function-app-create-dynamic-slot).

## Access slot resources

You access resources (HTTP triggers and administrator endpoints) in a staging slot in the same way as the production slot. However, instead of the function app host name you use the slot-specific host name in the request URL, along with any slot-specific keys. Because staging slots are live apps, you must [secure your functions](<../../07_Security_Monitoring_and_Troubleshooting/security_concepts/_index.md>) in a staging slot as you would in the production slot.
