---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_plan/10_Considerations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Flex Consumption plan hosting - Considerations

[← Regional subscription memory quotas](<09_Regional_subscription_memory_quota.md>) · [overview ↑](<_index.md>) · section 10/10 of [Azure Functions Flex Consumption plan hosting](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/10)** - Running your function code in the Azure Functions Flex Consumption plan provides virtual network integration, dynamic scale (to zero), and reduced cold starts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Keep these considerations in mind when using the Flex Consumption plan:

+ **Apps per plan**: You can only have one app per Flex Consumption plan.  
+ **Host**: The app initialization times out after 30 seconds. When your function app takes longer than 30 seconds to start, you might see gRPC-related `System.TimeoutException` entries logged. You can't currently configure this timeout. For more information, see [this host work item](https://github.com/Azure/azure-functions-host/issues/10482).
+ **Durable Functions**: Azure Storage and Durable Task Scheduler are the only supported [storage providers](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/durable-task-storage-providers) for Durable Functions when hosted in the Flex Consumption plan. See [recommendations](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/durable-functions/durable-functions-azure-storage-provider#flex-consumption-plan) when hosting Durable Functions in the Flex Consumption plan.
+ **Virtual network integration and resource provider registration**: You must have the `Microsoft.App` Azure resource provider registered in your subscription to integrate to a virtual network, which is needed for subnet delegation. The Azure portal and Azure CLI enforce registration at app creation time since you can enable virtual network integration at any point after your app is created. To register this provider, [follow these instructions](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/resource-providers-and-types#register-resource-provider). The subnet delegation required by Flex Consumption apps is `Microsoft.App/environments`.
+ **Triggers**: While all triggers are fully supported in a Flex Consumption plan, the Blob storage trigger only supports the [Event Grid source](<../../03_Tutorials/functions_event_grid_blob_trigger/_index.md>). Non-C# function apps must use version `[4.0.0, 5.0.0)` of the [extension bundle](<../../05_Triggers_and_Bindings/extension_bundles/_index.md>), or a later version.
+ **Regions**: While the Flex Consumption plan is available in many Azure regions, it doesn't currently support all regions. To learn more, see [View currently supported regions](<../flex_consumption_how_to/18_View_currently_supported_regions.md#view-currently-supported-regions>).
+ **Deployments**: Deployment slots aren't currently supported. For zero downtime deployments by using Flex Consumption, see [Site update strategies in Flex Consumption](<../../08_Deployment_and_Integration/flex_consumption_site_updates/_index.md>). To recover from a bad deployment, see [Recover from a bad Flex Consumption plan deployment](<../../08_Deployment_and_Integration/functions_rollback_deployments/_index.md>).
+ **Azure Storage as a local share**: Network File System (NFS) file shares aren't available for Flex Consumption. Only Server Message Block (SMB) and Azure Blobs (read-only) are supported. For more information, see [Mount file shares](#mount-file-shares).
+ **Scale**: The lowest maximum scale is currently `1`. The highest currently supported value is `1000`.
+ **PowerShell managed dependencies**: Flex Consumption doesn't support [managed dependencies in PowerShell](<../../04_Languages_and_Development/functions_reference_powershell/08_Dependency_management.md#managed-dependencies-feature>). You must instead [upload modules with app content](<../../04_Languages_and_Development/functions_reference_powershell/08_Dependency_management.md#including-modules-in-app-content>).
+ **Certificates**: Flex Consumption uses site-scoped certificates, a model where certificates are scoped to your individual app rather than shared across a webspace. Managed certificates and App Service certificates are supported. For more information, see [Configure site-scoped certificates](<../flex_consumption_how_to/17_Configure_site_scoped_certificates.md#configure-site-scoped-certificates>).
+ **Time zones**: `WEBSITE_TIME_ZONE` and `TZ` app settings aren't currently supported when running on Flex Consumption plan.
+ **Plan migration**: In-place migration of an existing function app from another hosting plan to the Flex Consumption plan isn't supported. You also can't migrate your app from Flex Consumption to another plan. To move to Flex Consumption, you must create a new function app in a Flex Consumption plan and redeploy your code.

## Related articles

[Azure Functions hosting options](<../../01_Overview_and_Resources/functions_scale/_index.md>)
[Create and manage function apps in the Flex Consumption plan](<../flex_consumption_how_to/_index.md>)
