---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_how_to/13_Configure_instance_memory"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage function apps in the Flex Consumption plan - Configure instance memory

[← Configure deployment settings](<12_Configure_deployment_settings.md>) · [Set always ready instance counts →](<14_Set_always_ready_instance_counts.md>) · section 13/19 of [Create and manage function apps in the Flex Consumption plan](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/19)** - Learn how to create function apps hosted in the Flex Consumption plan in Azure Functions and how to modify specific settings for an existing function app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Set the instance memory size for your Flex Consumption plan when you create your app. For more information about supported sizes, see [Instance sizes](<../flex_consumption_plan/02_Instance_sizes.md#instance-sizes>).

To set an instance memory size that's different from the default when creating your app:

**Azure CLI**

Specify the `--instance-memory` parameter in your [`az functionapp create`] command. This example creates a C# app with an instance size of `4096`:

```azurecli
az functionapp create --instance-memory 4096 --resource-group <RESOURCE_GROUP> --name <APP_NAME> --storage-account <STORAGE_NAME> --flexconsumption-location <REGION> --runtime dotnet-isolated --runtime-version 8.0
```

**Azure portal**

When you create your app in a Flex Consumption plan in the Azure portal, choose your instance memory size in the **Instance size** field in the **Basics** tab. For more information, see [Create a Flex Consumption app](#create-a-flex-consumption-app).

**Visual Studio Code**

You can't currently control the instance memory size when you use Visual Studio Code to create your app. The default size is used.

---

At any point, you can change the instance memory size setting used by your app.

**Azure CLI**

This example uses the [`az functionapp scale config set`](https://learn.microsoft.com/en-us/cli/azure/functionapp/scale/config#az-functionapp-scale-config-set) command to change the instance memory size setting to 512 MB:

```azurecli
az functionapp scale config set --resource-group <resourceGroup> --name <APP_NAME> --instance-memory 512
```

**Azure portal**

1. In your function app page in the [Azure portal], expand **Settings** in the left menu and select **Scale and concurrency**.

1. Select an **Instance memory** option and select **Save** to update the app.

**Visual Studio Code**

You can't currently change the instance memory size setting for your app by using Visual Studio Code.

---
