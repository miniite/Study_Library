---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_how_to/14_Set_always_ready_instance_counts"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage function apps in the Flex Consumption plan - Set always ready instance counts

[← Configure instance memory](<13_Configure_instance_memory.md>) · [Set HTTP concurrency limits →](<15_Set_HTTP_concurrency_limits.md>) · section 14/19 of [Create and manage function apps in the Flex Consumption plan](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/19)** - Learn how to create function apps hosted in the Flex Consumption plan in Azure Functions and how to modify specific settings for an existing function app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Set a specific number of always ready instances for the [Per-function scaling](<../flex_consumption_plan/03_Per_function_scaling.md#per-function-scaling>) groups or individual functions, to keep your functions loaded and ready to execute. Three special groups exist, as in per-function scaling:
- `http` - All of the HTTP triggered functions in the app scale together into their own instances.
- `durable` - All of the Durable triggered functions (Orchestration, Activity, Entity) in the app scale together into their own instances.
- `blob` - All of the blob (Event Grid) triggered functions in the app scale together into their own instances.

Use `http`, `durable`, or `blob` as the name for the name value pair setting to configure always ready counts for these groups. For all other functions in the app, configure always ready for each individual function by using the format `function:<FUNCTION_NAME>=n`.

**Azure CLI**

To define one or more always ready instance designations, use the `--always-ready-instances` parameter with the [`az functionapp create`] command. This example sets the always ready instance count for all HTTP triggered functions to `10`:

The `az resource update` command disables HTTP/2 on the function app, which is required during the Go public preview.

This example sets the always ready instance count for all Durable trigger functions to `3` and sets the always ready instance count to `2` for a service bus triggered function named `function5`:

```azurecli
az functionapp create --resource-group <RESOURCE_GROUP> --name <APP_NAME> --storage-account <STORAGE_NAME> --runtime <LANGUAGE_RUNTIME> --runtime-version <RUNTIME_VERSION> --flexconsumption-location <REGION> --always-ready-instances durable=3 function:function5=2
```

This example sets the always ready instance count to `2` for a Service Bus triggered function named `function5`:

```azurecli
az functionapp create --resource-group <RESOURCE_GROUP> --name <APP_NAME> --storage-account <STORAGE_NAME> --runtime go --runtime-version 1.0 --functions-version 4 --flexconsumption-location <REGION> --always-ready-instances function:function5=2
az resource update --resource-group <RESOURCE_GROUP> --resource-type Microsoft.Web/sites --name <APP_NAME> --set properties.siteConfig.http20Enabled=false
```

The `az resource update` command disables HTTP/2 on the function app, which is required during the Go public preview.

**Azure portal**

You can't currently define always ready instances when creating your app in the Azure portal. To define always ready instances during app creation, use the Azure CLI to create your app.

You can use the portal to modify always ready instances on an existing app, as detailed in the next section.

**Visual Studio Code**

You can't currently define always ready instances when creating your app in Azure using Visual Studio Code.

---

You can also modify always ready instances on an existing app by adding or removing instance designations or by changing existing instance designation counts.

**Azure CLI**

This example uses the [`az functionapp scale config always-ready set`](https://learn.microsoft.com/en-us/cli/azure/functionapp/scale/config/always-ready#az-functionapp-scale-config-always-ready-set) command to change the always ready instance count for the HTTP triggers group to `10`:

```azurecli
az functionapp scale config always-ready set --resource-group <RESOURCE_GROUP> --name <APP_NAME> --settings http=10
```

To remove always ready instances, use the [`az functionapp scale config always-ready delete`](https://learn.microsoft.com/en-us/cli/azure/functionapp/scale/config/always-ready#az-functionapp-scale-config-always-ready-delete) command, as in this example that removes all always ready instances from both the HTTP triggers group and also a function named `hello_world`:

```azurecli
az functionapp scale config always-ready delete --resource-group <RESOURCE_GROUP> --name <APP_NAME> --setting-names http function:hello_world
```

**Azure portal**

1. In your function app page in the [Azure portal], expand **Settings** in the left menu and select **Scale and concurrency**.

1. Under **Always-ready instance minimum**, type `http`, `blob`, `durable`, or a specific function name using the format `function:<FUNCTION_NAME>=n` in **Trigger** and type the **Number of always-ready instances**.

1. Select **Save** to update the app.

**Visual Studio Code**

You can't currently modify always ready instances by using Visual Studio Code.

---
