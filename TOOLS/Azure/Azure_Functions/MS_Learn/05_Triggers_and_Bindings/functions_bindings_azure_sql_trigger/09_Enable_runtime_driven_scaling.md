---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_azure_sql_trigger/09_Enable_runtime_driven_scaling"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure SQL trigger for Functions - Enable runtime-driven scaling

[← Grant permissions for Azure SQL trigger](<08_Grant_permissions_for_Azure_SQL_tr.md>) · [Retry support →](<10_Retry_support.md>) · section 9/11 of [Azure SQL trigger for Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/11)** - Learn to use the Azure SQL trigger in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Optionally, your functions can scale automatically based on the number of changes that are pending to be processed in the user table. To allow your functions to scale properly on the Premium plan when using SQL triggers, you need to enable runtime scale monitoring.

**Azure portal**

1. In the Azure portal, in your function app, select **Configuration**.
1. On the **Function runtime settings** tab, for **Runtime Scale Monitoring**, select **On**.

   ![Screenshot of the Azure portal area for enabling runtime scaling.](<../../_media/11_enable_runtime_scaling_a65785.png>)

**Azure CLI**

Use the following Azure CLI command to enable runtime scale monitoring:

```azurecli-interactive
az resource update -g <RESOURCE_GROUP> -n <FUNCTION_APP_NAME>/config/web --set properties.functionsRuntimeScaleMonitoringEnabled=1 --resource-type Microsoft.Web/sites
```

---
