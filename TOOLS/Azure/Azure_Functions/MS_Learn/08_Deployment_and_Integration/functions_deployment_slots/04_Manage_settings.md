---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deployment_slots/04_Manage_settings"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions deployment slots - Manage settings

[← Swap operations](<03_Swap_operations.md>) · [Add a slot →](<05_Add_a_slot.md>) · section 4/8 of [Azure Functions deployment slots](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Use Azure Functions deployment slots to test changes in staging, swap them into production with minimal downtime, and roll back by using the portal or Azure CLI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Some configuration settings are specific to a slot. The following lists detail which settings change when you swap slots, and which settings remain the same.

**Slot-specific settings**:

- Publishing endpoints
- Custom domain names
- Nonpublic certificates and TLS/SSL settings
- Scale settings
- IP restrictions
- Always On
- Diagnostic settings
- Cross-origin resource sharing (CORS)
- Private endpoints

**Non slot-specific settings**:

- General settings, such as framework version, 32/64-bit, and web sockets
- App settings (can be configured to stick to a slot)
- Connection strings (can be configured to stick to a slot)
- Handler mappings
- Public certificates
- Hybrid connections *
- Virtual network integration *
- Service endpoints *
- Azure Content Delivery Network *

Features marked with an asterisk (*) don't get swapped, by design.

> **Note**
> Certain app settings that apply to unswapped settings aren't swapped. For example, since diagnostic settings aren't swapped, related app settings like `WEBSITE_HTTPLOGGING_RETENTION_DAYS` and `DIAGNOSTICS_AZUREBLOBRETENTIONDAYS` aren't swapped, even if they don't show up as slot settings.
>

### Create a deployment setting

You can mark settings as a deployment setting, which makes it *sticky*. A sticky setting doesn't swap with the app instance.

If you create a deployment setting in one slot, ensure you create the same setting with a unique value in any other slot that is involved in a swap. This way, while a setting's value doesn't change, the setting names remain consistent among slots. This name consistency ensures your code doesn't try to access a setting that is defined in one slot but not another.

Use the following steps to create a deployment setting:

1. Go to **Deployment slots** in the function app, and then select the slot name.

    ![Screenshot shows the deployments slots in the Azure portal.](<../../_media/functions_navigate_slots_61d9e9.png>)

1. Select **Configuration**, and then select the setting name you want to stick with the current slot.

    ![Screenshot shows where to configure the application setting for a slot in the Azure portal.](<../../_media/functions_configure_deployment_slot_93ea8e.png>)

1. Select **Deployment slot setting**, and then select **OK**.

    ![Screenshot shows where to configure the deployment slot setting.](<../../_media/functions_deployment_slot_setting_7a81dd.png>)

1. After the setting section closes, select **Save** to keep the changes.

    ![Screenshot shows how to save the deployment slot setting.](<../../_media/functions_save_deployment_slot_setting_205273.png>)

## Deploy an app to a slot

Slots are empty when you create a slot. You can use any of the [supported deployment technologies](<../functions_deployment_technologies/_index.md>) to deploy your application to a slot.

## How deployment slots scale

All slots scale to the same number of workers as the production slot.

- For Consumption plans, the slot scales as the function app scales.
- For App Service plans, the app scales to a fixed number of workers. Slots run on the same number of workers as the app plan.

## View slots

You can view information about existing slots by using either the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure) or the [Azure portal](https://portal.azure.com).

**Azure portal**

Use these steps to view existing slots in the portal:

1. Go to your function app.

1. Select **Deployment slots** and view the existing slots.

**Azure CLI**

Run this [az functionapp deployment slot list](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/slot#az-functionapp-deployment-slot-list) command to list the existing slots in your function app:

```azurecli
az functionapp deployment slot list --name "<APP_NAME>" --resource-group "<RESOURCE_GROUP>"
```

---
