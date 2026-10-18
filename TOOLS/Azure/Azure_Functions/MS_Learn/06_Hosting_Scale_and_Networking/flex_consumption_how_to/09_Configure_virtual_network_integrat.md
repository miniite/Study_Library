---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_how_to/09_Configure_virtual_network_integrat"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage function apps in the Flex Consumption plan - Configure virtual network integration - Modify or remove virtual network integration

[← Configure virtual network integration - Enable virtual network integration when you create the app](<08_Configure_virtual_network_integrat.md>) · [Configure virtual network integration - Troubleshoot networking issues with Application Insights →](<10_Configure_virtual_network_integrat.md>) · section 9/19 of [Create and manage function apps in the Flex Consumption plan](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/19)** - Learn how to create function apps hosted in the Flex Consumption plan in Azure Functions and how to modify specific settings for an existing function app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can add, change, or remove virtual network integration for an existing app.

**Azure CLI**

Use the [`az functionapp vnet-integration add`](https://learn.microsoft.com/en-us/cli/azure/functionapp/vnet-integration#az-functionapp-vnet-integration-add) command to enable virtual network integration to an existing function app:

```azurecli
az functionapp vnet-integration add --resource-group <RESOURCE_GROUP> --name <APP_NAME> --vnet <VNET_RESOURCE_ID> --subnet <SUBNET_NAME>
```

Use the [`az functionapp vnet-integration remove`](https://learn.microsoft.com/en-us/cli/azure/functionapp/vnet-integration#az-functionapp-vnet-integration-remove) command to disable virtual network integration in your app:

```azurecli
az functionapp vnet-integration remove --resource-group <RESOURCE_GROUP> --name <APP_NAME>
```

Use the [`az functionapp vnet-integration list`](https://learn.microsoft.com/en-us/cli/azure/functionapp/vnet-integration#az-functionapp-vnet-integration-list) command to list the current virtual network integrations for your app:

```azurecli
az functionapp vnet-integration list --resource-group <RESOURCE_GROUP> --name <APP_NAME>
```

**Azure portal**

You can integrate your existing app with an existing virtual network and subnet in the portal.

1. In your function app page in the [Azure portal], expand **Settings** in the left menu and select **Networking**.

1. Under **Outbound traffic configuration**, select **Not configured**.

1. In the **Virtual Network Integration** page, select **Add virtual network integration**.

1. Select an existing **Virtual network** and **Subnet** and select **Connect**.

**Visual Studio Code**

You can't currently configure virtual networking in Visual Studio Code.

---
