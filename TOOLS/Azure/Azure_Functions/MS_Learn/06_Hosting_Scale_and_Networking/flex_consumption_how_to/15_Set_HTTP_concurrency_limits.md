---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_how_to/15_Set_HTTP_concurrency_limits"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage function apps in the Flex Consumption plan - Set HTTP concurrency limits

[← Set always ready instance counts](<14_Set_always_ready_instance_counts.md>) · [Set site update strategy →](<16_Set_site_update_strategy.md>) · section 15/19 of [Create and manage function apps in the Flex Consumption plan](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/19)** - Learn how to create function apps hosted in the Flex Consumption plan in Azure Functions and how to modify specific settings for an existing function app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you don't set specific limits, the system determines HTTP concurrency defaults for Flex Consumption plan apps based on your instance size setting. For more information, see [HTTP trigger concurrency](<../../05_Triggers_and_Bindings/functions_concurrency/03_HTTP_trigger_concurrency.md#http-trigger-concurrency>).

Here's how you set HTTP concurrency limits for an existing app:

**Azure CLI**

Use the [`az functionapp scale config set`](https://learn.microsoft.com/en-us/cli/azure/functionapp/scale/config#az-functionapp-scale-config-set) command to set specific HTTP concurrency limits for your app, regardless of instance size.

```azurecli
az functionapp scale config set --resource-group <RESOURCE_GROUP> --name <APP_NAME> --trigger-type http --trigger-settings perInstanceConcurrency=10
```

This example sets the HTTP trigger concurrency level to `10`. After you set an HTTP concurrency value, the app maintains that value despite any changes in your app's instance size setting.

**Azure portal**

1. In your function app page in the [Azure portal], expand **Settings** in the left menu and select **Scale and concurrency**.

1. Under **Concurrency per instance**, select **Assign manually** and type a specific limit.

1. Select **Save** to update the app.

**Visual Studio Code**

You can't currently set HTTP concurrency limits by using Visual Studio Code.

---
