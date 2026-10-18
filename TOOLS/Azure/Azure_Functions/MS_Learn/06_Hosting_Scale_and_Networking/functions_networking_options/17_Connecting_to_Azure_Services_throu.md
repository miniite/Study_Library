---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_networking_options/17_Connecting_to_Azure_Services_throu"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions networking options - Connecting to Azure Services through a virtual network

[← Hybrid Connections](<16_Hybrid_Connections.md>) · [Testing private endpoints →](<18_Testing_private_endpoints.md>) · section 17/20 of [Azure Functions networking options](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 17/20)** - Explore all supported Azure Functions networking features, including IP restrictions, private and service endpoints, and virtual network integration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options](https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Virtual network integration enables your function app to access resources in a virtual network. This section overviews things you should consider when attempting to connect your app to certain services.

### Restrict your storage account to a virtual network

> **Note**
> To quickly deploy a function app with private endpoints enabled on the storage account, refer to the following template: [Function app with Azure Storage private endpoints](https://github.com/Azure/azure-quickstart-templates/tree/master/quickstarts/microsoft.web/function-app-storage-private-endpoints).

When you create a function app, you must create or link to a general-purpose Azure Storage account that supports Blob, Queue, and Table storage. You can replace this storage account with one that is secured with service endpoints or private endpoints.

To learn how to configure your function app with a storage account secured with a virtual network, see [Restrict your storage account to a virtual network](<../configure_networking_how_to/01_Restrict_your_storage_account_to_a.md#restrict-your-storage-account-to-a-virtual-network>).

You must ensure that private [content share routing](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-vnet-integration-routing#content-share) is configured. To learn how to configure your function app with a storage account secured with a virtual network, see [Restrict your storage account to a virtual network](<../configure_networking_how_to/01_Restrict_your_storage_account_to_a.md#restrict-your-storage-account-to-a-virtual-network>).

For the [legacy Container Apps integration](<../functions_container_apps_hosting/_index.md>), use the Container Apps environment networking configuration to reach a network-restricted storage account. For more information, see [Networking in Azure Container Apps environment](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/networking). For storage and networking considerations in the recommended hosting model, see the [Azure Functions on Azure Container Apps overview](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-overview#considerations).

### Use Key Vault references

You can use Azure Key Vault references to use secrets from Azure Key Vault in your Azure Functions application without requiring any code changes. Azure Key Vault is a service that provides centralized secrets management, with full control over access policies and audit history.

If virtual network integration is configured for the app, [Key Vault references](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-key-vault-references) can be used to retrieve secrets from a network-restricted vault.

### Virtual network triggers (non-HTTP)

Your workload might require your app to be triggered from an event source protected by a virtual network.

> **Note**
> For the [legacy Container Apps integration](<../functions_container_apps_hosting/_index.md>), you manage connectivity to virtual network-protected trigger sources through the Container Apps environment networking configuration. For more information, see [Networking in Azure Container Apps environment](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/networking). For trigger and scaling behavior in the recommended hosting model, see [Event-driven scaling in Azure Functions on Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-overview#event-driven-scaling).

The Flex Consumption plan natively supports virtual network triggers. Your function app can be triggered from event sources protected by a virtual network without requiring extra configuration for runtime scale monitoring.

The [Elastic Premium plan](<../functions_premium_plan/_index.md>) lets you create functions that trigger services secured by a virtual network. These non-HTTP triggers are known as _virtual network triggers_.

The Elastic Premium plan lets you create functions that trigger services secured by a virtual network.

By default, virtual network triggers don't cause your function app to scale beyond their prewarmed instance count. However, certain extensions support virtual network triggers that cause your function app to scale dynamically. You can enable this _dynamic scale monitoring_ in your function app for supported extensions in one of these ways:

**Azure portal**

1. In the [Azure portal](https://portal.azure.com), navigate to your function app.

1. Under **Settings** select **Configuration**, then in the **Function runtime settings** tab set **Runtime Scale Monitoring** to **On**.

1. Select **Save** to update the function app configuration and restart the app.

![VNETToggle](<../../_media/virtual_network_trigger_toggle_8cca8e.png>)

**Azure CLI**

```azurecli-interactive
az resource update -g <resource_group> -n <function_app_name>/config/web --set properties.functionsRuntimeScaleMonitoringEnabled=1 --resource-type Microsoft.Web/sites
```

**Azure PowerShell**

```azurepowershell-interactive
$Resource = Get-AzResource -ResourceGroupName <resource_group> -ResourceName <function_app_name>/config/web -ResourceType Microsoft.Web/sites
$Resource.Properties.functionsRuntimeScaleMonitoringEnabled = $true
$Resource | Set-AzResource -Force
```

---

> **Tip**
> Enabling the monitoring of virtual network triggers can affect the performance of your application, though the impact is likely to be small.

The extensions in this table support dynamic scale monitoring of virtual network triggers. To get the best scaling performance, you should upgrade to versions that also support [target-based scaling](<../../05_Triggers_and_Bindings/functions_target_based_scaling/02_Customizing_target_based_scaling.md#premium-plan-with-runtime-scale-monitoring-enabled>).

| Extension (minimum version) | Runtime scale monitoring only | With [target-based scaling](<../../05_Triggers_and_Bindings/functions_target_based_scaling/02_Customizing_target_based_scaling.md#premium-plan-with-runtime-scale-monitoring-enabled>) |
|-----------|---------|--- |
|[Microsoft.Azure.WebJobs.Extensions.CosmosDB](https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Extensions.CosmosDB)| > 3.0.5 | > 4.1.0 |
|[Microsoft.Azure.WebJobs.Extensions.DurableTask](https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Extensions.DurableTask)| > 2.0.0 | n/a |
|[Microsoft.Azure.WebJobs.Extensions.EventHubs](https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Extensions.EventHubs)| > 4.1.0 | > 5.2.0 |
|[Microsoft.Azure.WebJobs.Extensions.ServiceBus](https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Extensions.ServiceBus)| > 3.2.0 | > 5.9.0 |
|[Microsoft.Azure.WebJobs.Extensions.Storage](https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Extensions.Storage/) | > 3.0.10 | > 5.1.0<sup>*</sup>  |

<sup>*</sup> Queue storage only.

> **Important**
> When you enable virtual network trigger monitoring, only triggers for these extensions can cause your app to scale dynamically. You can still use triggers from extensions that aren't in this table, but they won't cause scaling beyond their prewarmed instance count. For a complete list of all trigger and binding extensions, see [Triggers and bindings](<../../05_Triggers_and_Bindings/functions_triggers_bindings/02_Supported_bindings.md#supported-bindings>).

When your function app runs in either an App Service plan or an App Service Environment, you can write functions that resources secured by a virtual network trigger. For your functions to get triggered correctly, your app must be connected to a virtual network with access to the resource defined in the trigger connection.

For example, assume you want to configure Azure Cosmos DB to accept traffic only from a virtual network. In this case, you must deploy your function app in an App Service plan that provides virtual network integration with that virtual network. Integration enables that Azure Cosmos DB resource to trigger a function.
